# 🔷 Azure AKS Production Cluster

## Overview
Production-grade Azure Kubernetes Service (AKS) cluster with Application Gateway Ingress Controller (AGIC), Azure Monitor, Workload Identity, and full RBAC. Deployed with Terraform and managed with Helm.

## Architecture
```
Internet
    │
    ▼
[Azure Application Gateway] ── WAF + TLS termination
    │
    ▼
[AKS Cluster]
├── System Node Pool   (Standard_D2s_v3 x2) ── system pods
└── App Node Pool      (Standard_D4s_v3, autoscale 2-10)
        │
        ├── [Namespace: production]
        │     ├── app-deployment (3 replicas, HPA)
        │     ├── ClusterIP Service
        │     └── Ingress → Application Gateway
        │
        ├── [Namespace: monitoring]
        │     ├── Prometheus
        │     ├── Grafana
        │     └── Alert Manager
        │
        └── [Namespace: ingress]
              └── AGIC Controller
                        │
    ┌─────────────────────────────────────┐
    │         Azure Services              │
    ├── Azure Container Registry (ACR)    │
    ├── Azure Key Vault (secrets)         │
    ├── Azure Monitor + Log Analytics     │
    └── Azure AD Workload Identity        │
    └─────────────────────────────────────┘
```

## Terraform Code

```hcl
# main.tf
resource "azurerm_kubernetes_cluster" "main" {
  name                = "${var.project}-aks"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  dns_prefix          = var.project
  kubernetes_version  = var.kubernetes_version

  # System node pool
  default_node_pool {
    name                = "system"
    node_count          = 2
    vm_size             = "Standard_D2s_v3"
    vnet_subnet_id      = azurerm_subnet.aks.id
    os_disk_size_gb     = 50
    os_disk_type        = "Managed"
    type                = "VirtualMachineScaleSets"
    only_critical_addons_enabled = true

    upgrade_settings {
      max_surge = "33%"
    }
  }

  # Workload Identity
  identity {
    type = "UserAssigned"
    identity_ids = [azurerm_user_assigned_identity.aks.id]
  }

  workload_identity_enabled         = true
  oidc_issuer_enabled               = true

  # Networking
  network_profile {
    network_plugin    = "azure"
    network_policy    = "calico"
    load_balancer_sku = "standard"
    service_cidr      = "10.100.0.0/16"
    dns_service_ip    = "10.100.0.10"
  }

  # Add-ons
  ingress_application_gateway {
    gateway_id = azurerm_application_gateway.main.id
  }

  oms_agent {
    log_analytics_workspace_id = azurerm_log_analytics_workspace.main.id
  }

  azure_policy_enabled             = true
  http_application_routing_enabled = false

  auto_scaler_profile {
    balance_similar_node_groups  = true
    scale_down_delay_after_add   = "10m"
    scale_down_unneeded          = "10m"
  }

  tags = var.common_tags
}

# App node pool with autoscaling
resource "azurerm_kubernetes_cluster_node_pool" "app" {
  name                  = "app"
  kubernetes_cluster_id = azurerm_kubernetes_cluster.main.id
  vm_size               = "Standard_D4s_v3"
  vnet_subnet_id        = azurerm_subnet.aks.id
  enable_auto_scaling   = true
  min_count             = 2
  max_count             = 10
  node_count            = 2
  os_disk_size_gb       = 100
  mode                  = "User"

  node_labels = {
    "nodepool-type" = "app"
    "environment"   = var.environment
  }

  tags = var.common_tags
}
```

## Helm Deployment

```yaml
# helm/app/values.yaml
replicaCount: 3

image:
  repository: myacr.azurecr.io/myapp
  tag: "1.0.0"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80
  targetPort: 8080

ingress:
  enabled: true
  className: azure-application-gateway
  annotations:
    kubernetes.io/ingress.class: azure/application-gateway
    appgw.ingress.kubernetes.io/ssl-redirect: "true"
  hosts:
    - host: myapp.example.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: myapp-tls
      hosts:
        - myapp.example.com

resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 512Mi

autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 20
  targetCPUUtilizationPercentage: 70
  targetMemoryUtilizationPercentage: 80

# Pod disruption budget
podDisruptionBudget:
  enabled: true
  minAvailable: 2

# Liveness and readiness probes
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
```

## Deployment Commands

```bash
# Connect to AKS cluster
az aks get-credentials \
  --resource-group myRG \
  --name odis-aks \
  --overwrite-existing

# Verify connection
kubectl get nodes

# Deploy with Helm
helm upgrade --install myapp ./helm/app \
  --namespace production \
  --create-namespace \
  --values helm/app/values.yaml \
  --set image.tag=$(git rev-parse --short HEAD)

# Check rollout
kubectl rollout status deployment/myapp -n production

# View HPA
kubectl get hpa -n production

# Check logs
kubectl logs -l app=myapp -n production --tail=100 -f
```

## Monitoring — Prometheus + Grafana

```bash
# Install kube-prometheus-stack
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set grafana.adminPassword=SecurePass123!

# Port-forward Grafana
kubectl port-forward svc/monitoring-grafana 3000:80 -n monitoring
# Open: http://localhost:3000
```

## Author
**Odis Huff III** | Cloud Engineer | Oakland, CA
