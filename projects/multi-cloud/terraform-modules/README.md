# 🧱 Terraform Multi-Cloud Reusable Modules

## Overview
Production-ready, reusable Terraform modules for provisioning consistent infrastructure across AWS, Azure, and GCP. Each module follows the same interface pattern so you can swap cloud providers with minimal code changes.

## Module Structure
```
terraform-modules/
├── aws/
│   ├── vpc/          # VPC, subnets, IGW, NAT, route tables
│   ├── compute/      # EC2, Auto Scaling, Launch Template
│   └── storage/      # S3, lifecycle policies, replication
├── azure/
│   ├── vnet/         # VNet, subnets, NSGs, route tables
│   ├── compute/      # VM Scale Sets, proximity groups
│   └── storage/      # Storage Account, containers, lifecycle
└── gcp/
    ├── vpc/          # VPC, subnets, firewall rules, Cloud NAT
    ├── compute/      # MIG, instance templates, health checks
    └── storage/      # GCS bucket, lifecycle, versioning
```

---

## AWS VPC Module

```hcl
# aws/vpc/main.tf
module "vpc" {
  source = "./aws/vpc"

  project            = "myproject"
  environment        = "production"
  vpc_cidr           = "10.0.0.0/16"
  availability_zones = ["us-east-1a", "us-east-1b", "us-east-1c"]
  private_subnets    = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  public_subnets     = ["10.0.101.0/24", "10.0.102.0/24", "10.0.103.0/24"]
  single_nat_gateway = false  # One NAT per AZ for HA

  common_tags = {
    Project     = "myproject"
    Environment = "production"
    ManagedBy   = "terraform"
    Owner       = "odis.huff"
  }
}

# Outputs
output "vpc_id"                 { value = module.vpc.vpc_id }
output "private_subnet_ids"     { value = module.vpc.private_subnet_ids }
output "public_subnet_ids"      { value = module.vpc.public_subnet_ids }
```

```hcl
# aws/vpc/variables.tf
variable "project"            { type = string }
variable "environment"        { type = string }
variable "vpc_cidr"           { type = string }
variable "availability_zones" { type = list(string) }
variable "private_subnets"    { type = list(string) }
variable "public_subnets"     { type = list(string) }
variable "single_nat_gateway" { type = bool    default = false }
variable "common_tags"        { type = map(string) default = {} }
```

---

## Azure VNet Module

```hcl
# azure/vnet/main.tf
module "vnet" {
  source = "./azure/vnet"

  project         = "myproject"
  environment     = "production"
  location        = "East US 2"
  resource_group  = azurerm_resource_group.main.name
  address_space   = ["10.1.0.0/16"]

  subnets = {
    app = {
      prefix            = "10.1.1.0/24"
      service_endpoints = ["Microsoft.Sql", "Microsoft.Storage"]
    }
    data = {
      prefix            = "10.1.2.0/24"
      service_endpoints = ["Microsoft.Sql"]
    }
    gateway = {
      prefix            = "10.1.3.0/24"
      service_endpoints = []
    }
  }

  common_tags = {
    Project     = "myproject"
    Environment = "production"
    ManagedBy   = "terraform"
  }
}

# azure/vnet/main.tf — implementation
resource "azurerm_virtual_network" "main" {
  name                = "${var.project}-${var.environment}-vnet"
  address_space       = var.address_space
  location            = var.location
  resource_group_name = var.resource_group
  tags                = var.common_tags
}

resource "azurerm_subnet" "main" {
  for_each             = var.subnets
  name                 = "${var.project}-${each.key}-subnet"
  resource_group_name  = var.resource_group
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = [each.value.prefix]
  service_endpoints    = each.value.service_endpoints
}

resource "azurerm_network_security_group" "main" {
  for_each            = var.subnets
  name                = "${var.project}-${each.key}-nsg"
  location            = var.location
  resource_group_name = var.resource_group
  tags                = var.common_tags
}
```

---

## GCP VPC Module

```hcl
# gcp/vpc/main.tf
module "vpc" {
  source = "./gcp/vpc"

  project     = "my-gcp-project"
  environment = "production"
  region      = "us-central1"

  subnets = [
    {
      name          = "app-subnet"
      ip_cidr_range = "10.2.1.0/24"
      region        = "us-central1"
    },
    {
      name          = "data-subnet"
      ip_cidr_range = "10.2.2.0/24"
      region        = "us-central1"
    }
  ]

  firewall_rules = [
    {
      name          = "allow-internal"
      direction     = "INGRESS"
      source_ranges = ["10.2.0.0/16"]
      allow = [{ protocol = "tcp"; ports = ["0-65535"] }]
    },
    {
      name          = "allow-health-check"
      direction     = "INGRESS"
      source_ranges = ["130.211.0.0/22", "35.191.0.0/16"]
      allow = [{ protocol = "tcp"; ports = ["8080"] }]
    }
  ]
}

# gcp/vpc/main.tf — implementation
resource "google_compute_network" "main" {
  name                    = "${var.project}-${var.environment}-vpc"
  project                 = var.project
  auto_create_subnetworks = false
  routing_mode            = "GLOBAL"
}

resource "google_compute_subnetwork" "main" {
  for_each      = { for s in var.subnets : s.name => s }
  name          = each.value.name
  project       = var.project
  region        = each.value.region
  network       = google_compute_network.main.id
  ip_cidr_range = each.value.ip_cidr_range

  log_config {
    aggregation_interval = "INTERVAL_10_MIN"
    flow_sampling        = 0.5
    metadata             = "INCLUDE_ALL_METADATA"
  }
}

resource "google_compute_router" "main" {
  name    = "${var.project}-router"
  project = var.project
  region  = var.region
  network = google_compute_network.main.id
}

resource "google_compute_router_nat" "main" {
  name                               = "${var.project}-nat"
  project                            = var.project
  router                             = google_compute_router.main.name
  region                             = var.region
  nat_ip_allocate_option             = "AUTO_ONLY"
  source_subnetwork_ip_ranges_to_nat = "ALL_SUBNETWORKS_ALL_IP_RANGES"
}
```

---

## Using All Three Together

```hcl
# main.tf — deploy to all 3 clouds in one apply
provider "aws"   { region = "us-east-1" }
provider "azurerm" { features {} }
provider "google" { project = var.gcp_project; region = "us-central1" }

module "aws_vpc" {
  source             = "./aws/vpc"
  project            = "multicloud-app"
  environment        = "production"
  vpc_cidr           = "10.0.0.0/16"
  availability_zones = ["us-east-1a", "us-east-1b"]
  private_subnets    = ["10.0.1.0/24", "10.0.2.0/24"]
  public_subnets     = ["10.0.101.0/24", "10.0.102.0/24"]
}

module "azure_vnet" {
  source          = "./azure/vnet"
  project         = "multicloud-app"
  environment     = "production"
  location        = "East US 2"
  resource_group  = azurerm_resource_group.main.name
  address_space   = ["10.1.0.0/16"]
  subnets         = { app = { prefix = "10.1.1.0/24"; service_endpoints = [] } }
}

module "gcp_vpc" {
  source      = "./gcp/vpc"
  project     = var.gcp_project
  environment = "production"
  region      = "us-central1"
  subnets     = [{ name = "app-subnet"; ip_cidr_range = "10.2.1.0/24"; region = "us-central1" }]
}
```

## Deployment

```bash
terraform init
terraform workspace new production
terraform plan -out=tfplan
terraform apply tfplan

# Show all resources created
terraform state list
```

## Author
**Odis Huff III** | Cloud Engineer | Oakland, CA
