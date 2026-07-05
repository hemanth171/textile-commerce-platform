# Phase 3 – REST API Layer

## Objective

You are continuing the implementation of the Textile Commerce Automation Platform (TCAP).

The technical foundation and domain model are already complete.

This phase focuses on exposing the domain through REST APIs.

Do NOT implement Telegram integration.

Do NOT implement AI.

Do NOT implement OCR.

Do NOT implement payment provider integrations.

Do NOT implement automation workflows.

Build only the REST API layer for internal business capabilities.

---

# Read These Documents

Read before implementation:

docs/04-domain-model.md

docs/05-database-design.md

docs/07-module-design.md

docs/11-order-workflow.md

docs/12-api-specification.md

docs/13-security.md

---

# Phase Goal

Create a production-ready REST API.

The APIs should expose all business capabilities defined in the API specification.

Every endpoint should be fully documented in Swagger/OpenAPI.

---

# Modules

Implement controllers for:

Merchant

Customer

Product

Inventory

Order

Payment

Invoice

Notification

Administration

Health

---

# Controller Structure

Each module should contain:

```text
controller/

service/

repository/

mapper/

dto/

validator/
```

Follow REST principles.

---

# Merchant APIs

Implement

POST /api/v1/merchants

GET /api/v1/merchants/{id}

PUT /api/v1/merchants/{id}

DELETE /api/v1/merchants/{id}

GET /api/v1/merchants

Support pagination and sorting.

---

# Customer APIs

Implement

POST /customers

GET /customers/{id}

PUT /customers/{id}

DELETE /customers/{id}

GET /customers

---

# Product APIs

Implement

POST /products

GET /products/{id}

PUT /products/{id}

DELETE /products/{id}

GET /products

Support filters:

Category

Colour

Fabric

Price Range

Keyword

Pagination

Sorting

---

# Inventory APIs

Implement

GET /inventory/{productId}

PATCH /inventory/{productId}

---

# Order APIs

Implement

POST /orders

GET /orders/{id}

GET /orders

PATCH /orders/{id}/approve

PATCH /orders/{id}/reject

PATCH /orders/{id}/cancel

Order creation should persist data only.

Business automation belongs to later phases.

---

# Payment APIs

Implement

POST /payments

GET /payments/{id}

GET /payments

No gateway integration yet.

Store payment records only.

---

# Invoice APIs

Implement

GET /invoices/{id}

GET /invoices

---

# Notification APIs

Implement

GET /notifications

GET /notifications/{id}

No notification sending.

Persistence only.

---

# Search APIs

Implement

GET /search/products

Support

Keyword

Category

Colour

Fabric

---

# Health APIs

Implement

GET /actuator/health

GET /actuator/info

GET /actuator/prometheus

---

# DTO Design

Use immutable DTOs.

Prefer Java Records.

Separate

Request DTO

Response DTO

Never expose entities directly.

---

# Validation

Use Bean Validation.

Examples

@NotBlank

@NotNull

@Positive

@Email

@Pattern

Return standardized validation errors.

---

# Exception Handling

Use GlobalExceptionHandler.

Handle

ValidationException

ResourceNotFoundException

DuplicateResourceException

BusinessException

UnauthorizedException

Return consistent API responses.

---

# API Response Format

Every response should follow

```json
{
  "success": true,
  "data": {},
  "timestamp": "...",
  "correlationId": "..."
}
```

Errors

```json
{
  "success": false,
  "error": {
    "code": "...",
    "message": "..."
  }
}
```

---

# Swagger

Integrate SpringDoc OpenAPI.

Expose

```
/swagger-ui.html

/v3/api-docs
```

Document every endpoint.

Include

Descriptions

Examples

Response codes

Validation rules

---

# Pagination

Support

page

size

sort

Return

```json
{
  "content": [],
  "page": 0,
  "size": 20,
  "totalElements": 100
}
```

---

# Filtering

Support query parameters.

Examples

```
GET /products?colour=Blue

GET /products?fabric=Cotton

GET /orders?status=APPROVED
```

---

# Security

Secure all endpoints except

Health

Swagger

Future login endpoint

JWT validation can use placeholder implementation.

---

# Logging

Log

Incoming requests

Response status

Execution time

Correlation ID

Do not log sensitive data.

---

# Service Layer

Controllers must never access repositories directly.

Controller

↓

Service

↓

Repository

No business logic inside controllers.

---

# Mapping

Use MapStruct.

No manual mapping unless necessary.

---

# Testing

Create

Controller Tests

Service Tests

Validation Tests

MockMvc Tests

Integration Tests

Use Testcontainers where appropriate.

---

# Documentation

Update README.

Include

Swagger URL

Example API requests

How to run locally

---

# Deliverables

At the end of this phase the project shall include

✔ REST Controllers

✔ DTOs

✔ Validation

✔ Swagger Documentation

✔ Global Exception Handling

✔ Pagination

✔ Filtering

✔ Logging

✔ Unit Tests

✔ Integration Tests

---

# Acceptance Criteria

The following commands should succeed

```bash
mvn clean verify
```

```bash
docker compose up
```

Swagger UI is accessible.

All REST endpoints respond correctly.

Validation works.

Standard API responses are returned.

Tests pass.

No compilation warnings.

---

# Do NOT Build

Do NOT implement

Telegram Bot

Telegram Webhooks

OCR

AI Provider

Payment Gateway

Inventory Reservation Logic

Workflow Automation

Notifications

External APIs

Those belong to future phases.

---

# Coding Standards

Follow Clean Architecture.

Use constructor injection.

Keep controllers thin.

Business rules belong in services.

Never expose JPA entities.

Use package-private visibility where possible.

Write JavaDoc for public APIs.

Keep code modular.

---

# Expected Outcome

At the end of Phase 3, TCAP exposes a complete, documented, and testable REST API that represents all core business capabilities.

The backend should be fully usable through Swagger UI or Postman, allowing future Telegram adapters and external integrations to consume the same APIs without modifying the business layer.