# 🏗️ AWS Three-Tier Web Architecture

## Overview
Production-ready three-tier web application infrastructure on AWS built entirely with Terraform. Includes an Application Load Balancer, Auto Scaling EC2 instances, RDS Multi-AZ database, ElastiCache, and a hardened VPC — all following AWS Well-Architected Framework principles.

## Architecture Diagram
```
Internet
    │
    ▼
[Route 53] ──── DNS
    │
    ▼
[CloudFront] ── CDN + WAF
    │
    ▼
[ALB] ─────────────────── Public Subnets (2 AZs)
    │
    ▼
[EC2 Auto Scaling Group] ─ Private App Subnets (2 AZs)
    │              │
    ▼              ▼
[RDS Multi-AZ] [ElastiCache] ─ Private Data Subnets (2 AZs)
    │
    ▼
[S3] ── Static assets + backups
```

## Features
- **High Availability** — Multi-AZ deployment across 2 availability zones
- **Auto Scaling** — EC2 scales based on CPU and request count
- **Security** — Private subnets, security groups, WAF, encrypted storage
- **Monitoring** — CloudWatch dashboards, alarms, and SNS alerts
- **Cost Optimized** — Spot instances for non-prod, reserved for prod

## Terraform Structure
```
three-tier-web-app/
├── main.tf           # Root module
├── variables.tf      # Input variables
├── outputs.tf        # Output values
├── terraform.tfvars  # Variable values
└── modules/
    ├── vpc/          # VPC, subnets, route tables, NAT
    ├── alb/          # Application Load Balancer
    ├── ec2/          # Launch template, Auto Scaling Group
    ├── rds/          # RDS Multi-AZ, parameter groups
    ├── elasticache/  # Redis cluster
    └── monitoring/   # CloudWatch, alarms, SNS
```

## Terraform Code

### VPC Module
```hcl
# modules/vpc/main.tf
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = merge(var.common_tags, {
    Name = "${var.project}-vpc"
  })
}

# Public subnets — ALB lives here
resource "aws_subnet" "public" {
  count             = length(var.availability_zones)
  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet(var.vpc_cidr, 8, count.index)
  availability_zone = var.availability_zones[count.index]
  map_public_ip_on_launch = false

  tags = merge(var.common_tags, {
    Name = "${var.project}-public-${var.availability_zones[count.index]}"
    Tier = "public"
  })
}

# Private app subnets — EC2 lives here
resource "aws_subnet" "private_app" {
  count             = length(var.availability_zones)
  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet(var.vpc_cidr, 8, count.index + 10)
  availability_zone = var.availability_zones[count.index]

  tags = merge(var.common_tags, {
    Name = "${var.project}-private-app-${var.availability_zones[count.index]}"
    Tier = "app"
  })
}

# Private data subnets — RDS and ElastiCache live here
resource "aws_subnet" "private_data" {
  count             = length(var.availability_zones)
  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet(var.vpc_cidr, 8, count.index + 20)
  availability_zone = var.availability_zones[count.index]

  tags = merge(var.common_tags, {
    Name = "${var.project}-private-data-${var.availability_zones[count.index]}"
    Tier = "data"
  })
}

# NAT Gateway — allows private subnets to reach internet
resource "aws_eip" "nat" {
  count  = length(var.availability_zones)
  domain = "vpc"
  tags   = merge(var.common_tags, { Name = "${var.project}-nat-eip-${count.index}" })
}

resource "aws_nat_gateway" "main" {
  count         = length(var.availability_zones)
  allocation_id = aws_eip.nat[count.index].id
  subnet_id     = aws_subnet.public[count.index].id
  tags          = merge(var.common_tags, { Name = "${var.project}-nat-${count.index}" })
}
```

### Auto Scaling Group
```hcl
# modules/ec2/main.tf
resource "aws_launch_template" "app" {
  name_prefix   = "${var.project}-app-"
  image_id      = data.aws_ami.amazon_linux_2023.id
  instance_type = var.instance_type

  network_interfaces {
    associate_public_ip_address = false
    security_groups             = [aws_security_group.app.id]
  }

  iam_instance_profile {
    name = aws_iam_instance_profile.app.name
  }

  block_device_mappings {
    device_name = "/dev/xvda"
    ebs {
      volume_size           = 20
      volume_type           = "gp3"
      encrypted             = true
      delete_on_termination = true
    }
  }

  user_data = base64encode(templatefile("${path.module}/user_data.sh", {
    db_endpoint   = var.db_endpoint
    cache_endpoint = var.cache_endpoint
    app_env       = var.environment
  }))

  metadata_options {
    http_tokens = "required"  # IMDSv2 required
    http_endpoint = "enabled"
  }

  tag_specifications {
    resource_type = "instance"
    tags = merge(var.common_tags, { Name = "${var.project}-app" })
  }
}

resource "aws_autoscaling_group" "app" {
  name                = "${var.project}-app-asg"
  vpc_zone_identifier = var.private_app_subnet_ids
  target_group_arns   = [var.target_group_arn]
  health_check_type   = "ELB"
  min_size            = var.min_size
  max_size            = var.max_size
  desired_capacity    = var.desired_capacity

  launch_template {
    id      = aws_launch_template.app.id
    version = "$Latest"
  }

  instance_refresh {
    strategy = "Rolling"
    preferences {
      min_healthy_percentage = 50
    }
  }

  tag {
    key                 = "Name"
    value               = "${var.project}-app"
    propagate_at_launch = true
  }
}

# Scale out when CPU > 70%
resource "aws_autoscaling_policy" "scale_out" {
  name                   = "${var.project}-scale-out"
  autoscaling_group_name = aws_autoscaling_group.app.name
  adjustment_type        = "ChangeInCapacity"
  scaling_adjustment     = 1
  cooldown               = 300
}

resource "aws_cloudwatch_metric_alarm" "high_cpu" {
  alarm_name          = "${var.project}-high-cpu"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 2
  metric_name         = "CPUUtilization"
  namespace           = "AWS/EC2"
  period              = 120
  statistic           = "Average"
  threshold           = 70
  alarm_actions       = [aws_autoscaling_policy.scale_out.arn]

  dimensions = {
    AutoScalingGroupName = aws_autoscaling_group.app.name
  }
}
```

### RDS Multi-AZ
```hcl
# modules/rds/main.tf
resource "aws_db_instance" "main" {
  identifier        = "${var.project}-db"
  engine            = "postgres"
  engine_version    = "15.4"
  instance_class    = var.db_instance_class
  allocated_storage = 100
  storage_type      = "gp3"
  storage_encrypted = true
  kms_key_id        = aws_kms_key.rds.arn

  db_name  = var.db_name
  username = var.db_username
  password = random_password.db.result

  multi_az               = true
  db_subnet_group_name   = aws_db_subnet_group.main.name
  vpc_security_group_ids = [aws_security_group.rds.id]

  backup_retention_period = 7
  backup_window           = "03:00-04:00"
  maintenance_window      = "Mon:04:00-Mon:05:00"

  deletion_protection      = true
  skip_final_snapshot      = false
  final_snapshot_identifier = "${var.project}-final-snapshot"

  performance_insights_enabled = true
  monitoring_interval          = 60
  monitoring_role_arn          = aws_iam_role.rds_monitoring.arn

  tags = var.common_tags
}
```

## Deployment

```bash
# Initialize Terraform
terraform init

# Preview changes
terraform plan -var-file="terraform.tfvars"

# Deploy
terraform apply -var-file="terraform.tfvars" -auto-approve

# Get outputs
terraform output alb_dns_name
terraform output rds_endpoint

# Destroy when done
terraform destroy -var-file="terraform.tfvars"
```

## Variables

```hcl
# terraform.tfvars
project             = "odis-three-tier"
environment         = "production"
aws_region          = "us-west-2"
vpc_cidr            = "10.0.0.0/16"
availability_zones  = ["us-west-2a", "us-west-2b"]
instance_type       = "t3.medium"
min_size            = 2
max_size            = 6
desired_capacity    = 2
db_instance_class   = "db.t3.medium"
db_name             = "appdb"
db_username         = "appuser"
```

## Well-Architected Alignment
- **Reliability**: Multi-AZ, Auto Scaling, health checks
- **Security**: Private subnets, encrypted storage, IMDSv2, WAF
- **Performance**: ElastiCache, gp3 storage, CloudFront CDN
- **Cost Optimization**: Auto Scaling, Spot instances for dev
- **Operational Excellence**: IaC, CloudWatch monitoring, SNS alerts

## Author
**Odis Huff III** | Cloud Engineer | Oakland, CA
