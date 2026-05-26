# 🟢 GCP Cloud Run Microservices

## Overview
Event-driven microservices architecture on Google Cloud Run with Pub/Sub messaging, Cloud SQL, and Cloud Armor WAF. Fully containerized, serverless, and auto-scaling to zero when idle.

## Architecture
```
Client
  │
  ▼
[Cloud Armor WAF] ── DDoS + OWASP protection
  │
  ▼
[Cloud Load Balancer] ── HTTPS + SSL
  │
  ├──▶ [Cloud Run: API Gateway Service]
  │           │
  │    [Pub/Sub Topics]
  │           │
  │    ┌──────┴──────────────────┐
  │    ▼                         ▼
  │  [Cloud Run: Order Service]  [Cloud Run: Notification Service]
  │           │                            │
  │    [Cloud SQL: PostgreSQL]     [SendGrid / Twilio]
  │           │
  │    [Cloud Storage: Assets]
  │
  └──▶ [Cloud Run: Auth Service]
              │
        [Firebase Auth]
```

## Services

| Service | Language | Purpose |
|---------|----------|---------|
| api-gateway | Python (FastAPI) | Routes requests, auth validation |
| order-service | Python | Handles order CRUD operations |
| notification-service | Python | Sends email/SMS notifications |
| auth-service | Python | JWT token validation |

## Cloud Run Service — Order Service

```python
# order-service/main.py
from fastapi import FastAPI, HTTPException, Depends
from google.cloud import pubsub_v1
import sqlalchemy
import os
import json

app = FastAPI(title="Order Service", version="1.0.0")
publisher = pubsub_v1.PublisherClient()
PROJECT_ID = os.environ.get("GOOGLE_CLOUD_PROJECT")
TOPIC_NAME = f"projects/{PROJECT_ID}/topics/order-events"

# Database connection
engine = sqlalchemy.create_engine(
    sqlalchemy.engine.url.URL.create(
        drivername="postgresql+pg8000",
        username=os.environ.get("DB_USER"),
        password=os.environ.get("DB_PASS"),
        database=os.environ.get("DB_NAME"),
        query={"unix_sock": f"/cloudsql/{os.environ.get('CLOUD_SQL_CONNECTION_NAME')}/.s.PGSQL.5432"}
    )
)

@app.post("/orders", status_code=201)
async def create_order(order: dict):
    """Create a new order and publish event to Pub/Sub."""
    try:
        # Save to Cloud SQL
        with engine.connect() as conn:
            result = conn.execute(
                sqlalchemy.text(
                    "INSERT INTO orders (user_id, items, total, status) "
                    "VALUES (:user_id, :items, :total, 'pending') RETURNING id"
                ),
                {"user_id": order["user_id"], "items": json.dumps(order["items"]), "total": order["total"]}
            )
            order_id = result.fetchone()[0]
            conn.commit()

        # Publish event to Pub/Sub
        event = {"order_id": str(order_id), "event": "ORDER_CREATED", "data": order}
        publisher.publish(TOPIC_NAME, json.dumps(event).encode("utf-8"))

        return {"id": order_id, "status": "pending", "message": "Order created successfully"}

    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@app.get("/orders/{order_id}")
async def get_order(order_id: int):
    """Retrieve an order by ID."""
    with engine.connect() as conn:
        result = conn.execute(
            sqlalchemy.text("SELECT * FROM orders WHERE id = :id"),
            {"id": order_id}
        )
        row = result.fetchone()
        if not row:
            raise HTTPException(status_code=404, detail="Order not found")
        return dict(row._mapping)

@app.get("/health")
async def health_check():
    return {"status": "healthy", "service": "order-service"}
```

## Dockerfile

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY . .

# Run as non-root user
RUN adduser --disabled-password --gecos '' appuser
USER appuser

# Cloud Run listens on PORT env var
CMD exec uvicorn main:app --host 0.0.0.0 --port ${PORT:-8080} --workers 1
```

## Terraform Deployment

```hcl
# cloud_run.tf
resource "google_cloud_run_v2_service" "order_service" {
  name     = "order-service"
  location = var.region
  project  = var.project_id

  template {
    scaling {
      min_instance_count = 0   # Scale to zero when idle
      max_instance_count = 10
    }

    containers {
      image = "${var.region}-docker.pkg.dev/${var.project_id}/services/order-service:latest"

      ports {
        container_port = 8080
      }

      resources {
        limits = {
          cpu    = "1"
          memory = "512Mi"
        }
        cpu_idle = true  # Only allocate CPU during request processing
      }

      env {
        name  = "GOOGLE_CLOUD_PROJECT"
        value = var.project_id
      }

      env {
        name = "DB_PASS"
        value_source {
          secret_key_ref {
            secret  = google_secret_manager_secret.db_password.secret_id
            version = "latest"
          }
        }
      }

      volume_mounts {
        name       = "cloudsql"
        mount_path = "/cloudsql"
      }
    }

    volumes {
      name = "cloudsql"
      cloud_sql_instance {
        instances = [google_sql_database_instance.main.connection_name]
      }
    }

    service_account = google_service_account.order_service.email
  }

  traffic {
    type    = "TRAFFIC_TARGET_ALLOCATION_TYPE_LATEST"
    percent = 100
  }
}

# Pub/Sub Topic for order events
resource "google_pubsub_topic" "order_events" {
  name    = "order-events"
  project = var.project_id

  message_retention_duration = "604800s"  # 7 days
}

# Pub/Sub subscription for notification service
resource "google_pubsub_subscription" "notification_service" {
  name    = "notification-service-sub"
  topic   = google_pubsub_topic.order_events.name
  project = var.project_id

  push_config {
    push_endpoint = google_cloud_run_v2_service.notification_service.uri
    oidc_token {
      service_account_email = google_service_account.pubsub_invoker.email
    }
  }

  retry_policy {
    minimum_backoff = "10s"
    maximum_backoff = "600s"
  }
}
```

## Deploy & Test

```bash
# Build and push container
gcloud builds submit --tag gcr.io/PROJECT_ID/order-service

# Deploy with Terraform
terraform apply

# Test the API
SERVICE_URL=$(gcloud run services describe order-service --region us-central1 --format 'value(status.url)')

# Create order
curl -X POST $SERVICE_URL/orders \
  -H "Authorization: Bearer $(gcloud auth print-identity-token)" \
  -H "Content-Type: application/json" \
  -d '{"user_id": "user123", "items": [{"id": "item1", "qty": 2}], "total": 29.99}'

# Health check
curl $SERVICE_URL/health
```

## Cost Estimate (Low Traffic)
| Service | Monthly Cost |
|---------|-------------|
| Cloud Run (1M requests) | ~$0.40 |
| Cloud SQL (db-f1-micro) | ~$7.00 |
| Pub/Sub (1M messages) | ~$0.04 |
| Cloud Armor | ~$5.00 |
| **Total** | **~$12.50/month** |

## Author
**Odis Huff III** | Cloud Engineer | Oakland, CA
