# 14 - Deployment Architecture

**Version:** 1.0

**Status:** Draft

**Author:** Architecture Team

---

# Purpose

This document defines the deployment architecture for the Textile Commerce Automation Platform (TCAP).

The deployment strategy is designed to support:

- Local Development
- Testing
- Staging
- Production

The MVP uses a Modular Monolith deployed as a single Spring Boot application with supporting infrastructure services.

The architecture is intentionally simple while remaining scalable for future growth.

---

# Deployment Goals

The deployment architecture shall:

- Support local development
- Support Docker-based deployments
- Minimize operational complexity
- Support automated deployments
- Enable horizontal scaling in the future
- Isolate infrastructure components
- Keep configuration externalized

---

# Deployment Evolution

## Phase 1 – Local Development

Developer Laptop

↓

Docker Compose

↓

Spring Boot

PostgreSQL

Redis

MinIO

OCR

AI Provider

Telegram

---

## Phase 2 – Single Server

Ubuntu VPS

↓

Docker Compose

↓

Spring Boot

PostgreSQL

Redis

MinIO

Nginx

Telegram

AI Provider

---

## Phase 3 – Cloud Deployment

Load Balancer

↓

Kubernetes

↓

Spring Boot Pods

↓

Managed PostgreSQL

Managed Redis

Object Storage

AI Provider

Payment Provider

---

# Deployment Architecture

```mermaid
flowchart TD

USER[Merchant / Customer]

USER --> TG[Telegram]

TG --> NGINX[Nginx Reverse Proxy]

NGINX --> APP[Spring Boot Application]

APP --> POSTGRES[(PostgreSQL)]

APP --> REDIS[(Redis)]

APP --> MINIO[(MinIO)]

APP --> AI[AI Provider]

APP --> OCR[OCR Engine]

APP --> PAYMENT[Payment Provider]
```

---

# Infrastructure Components

## Spring Boot Application

Responsibilities:

- Business Logic
- REST APIs
- Telegram Adapter
- Event Processing
- AI Integration
- Payment Integration

Deployment:

Single Docker Container

---

## PostgreSQL

Responsibilities:

- Business Data
- Orders
- Products
- Inventory
- Payments
- Customers

Deployment:

Dedicated Docker Container

Persistent Storage Required.

---

## Redis

Responsibilities:

- Caching
- Distributed Locks (Future)
- Session Storage (Future)
- Event Retry Queue
- Rate Limiting

Deployment:

Dedicated Docker Container

---

## MinIO

Responsibilities:

- Product Images
- Invoice PDFs
- AI Images
- Attachments

Deployment:

Dedicated Docker Container

Future:

AWS S3

Azure Blob Storage

Google Cloud Storage

---

## OCR Engine

Responsibilities:

Extract text from images.

Can run:

- Inside Spring Boot
- Separate Container
- External API

---

## AI Provider

Initially:

External AI API

Examples:

- OpenAI
- Google Gemini
- Claude

Future:

Local LLM

Ollama

---

## Payment Provider

Responsibilities:

Generate UPI Links

Receive Payment Webhooks

Confirm Payments

Examples:

- Razorpay
- PhonePe
- Cashfree

---

# Docker Architecture

```text
docker-compose

├── app

├── postgres

├── redis

├── minio

└── nginx
```

---

# Container Responsibilities

## App Container

Runs

Spring Boot Application

Exposes

```
8080
```

---

## PostgreSQL Container

Exposes

```
5432
```

Persistent Volume Required.

---

## Redis Container

Exposes

```
6379
```

---

## MinIO Container

Exposes

```
9000

9001
```

---

## Nginx Container

Responsibilities

Reverse Proxy

HTTPS

Compression

Security Headers

Static Assets

Exposes

```
80

443
```

---

# Environment Configuration

Configuration is externalized.

Examples

```
SPRING_PROFILES_ACTIVE

DB_HOST

DB_PORT

DB_USERNAME

DB_PASSWORD

REDIS_HOST

MINIO_ENDPOINT

MINIO_ACCESS_KEY

MINIO_SECRET_KEY

JWT_SECRET

TELEGRAM_BOT_TOKEN

OPENAI_API_KEY

PAYMENT_API_KEY
```

Never hardcode secrets.

---

# Profiles

Supported Spring Profiles

Development

```
dev
```

Testing

```
test
```

Staging

```
staging
```

Production

```
prod
```

---

# Persistent Storage

Persistent volumes required for

Database

Product Images

Invoices

Logs

Temporary Uploads

---

# Logging

Application logs

Audit logs

Security logs

Access logs

Container logs

Future

Centralized Logging

ELK

Grafana Loki

---

# Monitoring

Health Endpoint

```
/actuator/health
```

Metrics

```
/actuator/prometheus
```

Future

Prometheus

Grafana

AlertManager

---

# Health Checks

Application

Readiness

```
/actuator/health/readiness
```

Liveness

```
/actuator/health/liveness
```

Database

Connection Check

Redis

Ping

MinIO

Health API

---

# Backup Strategy

Daily PostgreSQL Backup

Daily MinIO Backup

Configuration Backup

Retention

30 Days

Production

Off-site backup recommended.

---

# CI/CD Pipeline

```mermaid
flowchart LR

CODE[Git Repository]

↓

BUILD[Build]

↓

TEST[Unit Tests]

↓

DOCKER[Docker Image]

↓

DEPLOY[Deploy]

↓

HEALTH[Health Check]
```

Pipeline Steps

1. Checkout Code

2. Compile

3. Run Unit Tests

4. Run Integration Tests

5. Build Docker Image

6. Push Image

7. Deploy

8. Verify Health

---

# Scaling Strategy

Current

Single Spring Boot Instance

Future

Multiple Application Instances

Load Balancer

Shared PostgreSQL

Shared Redis

Shared Object Storage

---

# Disaster Recovery

Recover:

Database

Images

Invoices

Configuration

Secrets

Recovery Priority

Database

↓

Images

↓

Configuration

↓

Application

---

# Deployment Checklist

Before Deployment

- Configuration Verified
- Secrets Configured
- Database Migrated
- Telegram Webhook Configured
- AI Keys Configured
- Payment Keys Configured

After Deployment

- Health Check
- Telegram Test
- Product Upload Test
- Order Test
- Payment Test
- Notification Test

---

# Production Recommendations

Use HTTPS.

Enable automatic backups.

Monitor disk usage.

Monitor memory usage.

Monitor database connections.

Rotate secrets regularly.

Keep Docker images updated.

Limit container privileges.

---

# Future Deployment

The architecture supports migration to:

Docker Swarm

Kubernetes

AWS ECS

Azure Container Apps

Google Cloud Run

Amazon EKS

Azure AKS

Google GKE

No application code changes required.

---

# Technology Stack

| Component | Technology |
|-----------|------------|
| Application | Spring Boot 3.x |
| Language | Java 21 |
| Database | PostgreSQL 16 |
| Cache | Redis |
| Object Storage | MinIO |
| Reverse Proxy | Nginx |
| Container | Docker |
| Orchestration | Docker Compose (MVP) |
| Monitoring | Spring Boot Actuator |
| Metrics | Prometheus (Future) |

---

# Deployment Principles

The deployment architecture follows these principles:

- Containerized
- Immutable Infrastructure
- External Configuration
- Secure by Default
- Environment Independent
- Horizontally Scalable
- Cloud Ready

---

# Summary

The Textile Commerce Automation Platform is deployed as a Docker-based Modular Monolith supported by PostgreSQL, Redis, MinIO, and Nginx.

The deployment architecture prioritizes simplicity for the MVP while providing a clear evolution path toward cloud-native deployments using Kubernetes or managed container platforms.

By externalizing configuration, containerizing infrastructure, and separating stateful services from the application, the platform remains portable, maintainable, and production-ready.