# 12 - API Specification

**Version:** 1.0

**Status:** Draft

**Author:** Architecture Team

---

# Purpose

This document defines the REST API specification for the Textile Commerce Automation Platform (TCAP).

The APIs expose business capabilities to external clients while maintaining clear module boundaries.

The API design follows REST principles and remains independent of any communication channel such as Telegram.

---

# API Design Principles

The API follows these principles:

- RESTful
- Resource Oriented
- Stateless
- Versioned
- JSON Based
- Idempotent where applicable
- Secure by Default
- Business Capability Driven

---

# Base URL

```
https://api.example.com/api/v1
```

---

# Authentication

The MVP supports JWT authentication.

Authorization Header

```
Authorization: Bearer <JWT_TOKEN>
```

Future

- OAuth2
- OpenID Connect
- API Keys

---

# Standard Headers

Request

```
Content-Type: application/json

Accept: application/json

Authorization: Bearer xxx

X-Correlation-Id: UUID
```

Response

```
Content-Type: application/json
```

---

# Standard Response Format

Successful Response

```json
{
  "success": true,
  "data": {},
  "timestamp": "2026-01-01T10:00:00Z",
  "correlationId": "UUID"
}
```

Error Response

```json
{
  "success": false,
  "error": {
    "code": "ORDER_NOT_FOUND",
    "message": "Order does not exist"
  },
  "timestamp": "2026-01-01T10:00:00Z",
  "correlationId": "UUID"
}
```

---

# HTTP Status Codes

| Status | Meaning |
|---------|----------|
| 200 | Success |
| 201 | Created |
| 202 | Accepted |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Validation Error |
| 500 | Internal Server Error |

---

# Product APIs

## Create Product

```
POST /products
```

Request

```json
{
  "merchantId":"UUID",
  "title":"Blue Silk Saree",
  "price":2499
}
```

Response

```json
{
  "id":"UUID",
  "sku":"SAR-000123"
}
```

---

## Get Product

```
GET /products/{productId}
```

---

## Search Products

```
GET /products
```

Query Parameters

```
category

fabric

colour

priceMin

priceMax

keyword
```

---

## Update Product

```
PUT /products/{productId}
```

---

## Archive Product

```
DELETE /products/{productId}
```

Soft delete only.

---

# Merchant APIs

## Create Merchant

```
POST /merchants
```

---

## Get Merchant

```
GET /merchants/{merchantId}
```

---

## Update Merchant

```
PUT /merchants/{merchantId}
```

---

# Customer APIs

## Get Customer

```
GET /customers/{customerId}
```

---

## Search Customers

```
GET /customers
```

---

# Order APIs

## Create Order

```
POST /orders
```

Request

```json
{
  "customerId":"UUID",
  "productId":"UUID",
  "quantity":2
}
```

---

## Get Order

```
GET /orders/{orderId}
```

---

## List Orders

```
GET /orders
```

Query Parameters

```
status

merchantId

customerId
```

---

## Approve Order

```
PATCH /orders/{orderId}/approve
```

Response

```json
{
  "status":"APPROVED"
}
```

---

## Reject Order

```
PATCH /orders/{orderId}/reject
```

---

## Cancel Order

```
PATCH /orders/{orderId}/cancel
```

---

# Inventory APIs

## Update Inventory

```
PATCH /inventory/{productId}
```

Request

```json
{
  "availableQuantity":25
}
```

---

## Get Inventory

```
GET /inventory/{productId}
```

---

# Payment APIs

## Create Payment

```
POST /payments
```

---

## Get Payment

```
GET /payments/{paymentId}
```

---

## Payment Callback

```
POST /payments/webhook
```

Used by payment providers.

---

# Invoice APIs

## Get Invoice

```
GET /invoices/{invoiceId}
```

---

## Download Invoice

```
GET /invoices/{invoiceId}/download
```

Returns PDF.

---

# Notification APIs

## Send Notification

```
POST /notifications
```

---

## Get Notification

```
GET /notifications/{notificationId}
```

---

# Telegram APIs

Internal only.

## Telegram Webhook

```
POST /channel/telegram/webhook
```

Consumes Telegram updates.

---

## Telegram Health

```
GET /channel/telegram/health
```

---

# AI APIs

Internal.

## Analyze Image

```
POST /ai/analyze
```

Multipart image upload.

---

## Generate Description

```
POST /ai/description
```

---

# OCR APIs

Internal.

## Extract Text

```
POST /ocr/extract
```

---

# Search APIs

```
GET /search/products
```

Supports

Keyword

Semantic Search

Metadata Search

Future Image Search

---

# Health APIs

```
GET /health
```

```
GET /health/readiness
```

```
GET /health/liveness
```

---

# Metrics APIs

```
GET /metrics
```

Prometheus compatible.

---

# API Versioning

Current

```
/api/v1
```

Future

```
/api/v2
```

Breaking changes require a new version.

---

# Pagination

Example

```
GET /orders?page=0&size=20
```

Response

```json
{
  "content": [],
  "page":0,
  "size":20,
  "totalElements":145
}
```

---

# Sorting

```
sort=createdAt,desc
```

---

# Filtering

Example

```
GET /orders?status=APPROVED
```

```
GET /products?colour=Blue
```

---

# Validation

Examples

Price > 0

Quantity > 0

Merchant Required

Product Exists

Customer Exists

---

# Error Codes

| Code | Description |
|--------|-------------|
| PRODUCT_NOT_FOUND | Product missing |
| ORDER_NOT_FOUND | Order missing |
| CUSTOMER_NOT_FOUND | Customer missing |
| INVENTORY_SHORTAGE | Not enough stock |
| PAYMENT_FAILED | Payment error |
| INVALID_REQUEST | Validation failure |
| UNAUTHORIZED | Authentication failed |

---

# Rate Limiting

Default

```
100 requests/minute
```

Webhook endpoints excluded.

---

# Security

JWT

HTTPS

Input Validation

Output Encoding

Audit Logging

Correlation ID

---

# Idempotency

Supported Endpoints

Payment

Order Creation

Notification

Header

```
Idempotency-Key
```

Duplicate requests return the previous response.

---

# OpenAPI

The project shall expose

```
/v3/api-docs
```

Swagger UI

```
/swagger-ui.html
```

---

# API Module Ownership

| Module | APIs |
|----------|------|
| Merchant | /merchants |
| Product | /products |
| Customer | /customers |
| Order | /orders |
| Inventory | /inventory |
| Payment | /payments |
| Notification | /notifications |
| AI | /ai |
| OCR | /ocr |
| Search | /search |
| Channel | /channel |

---

# Future APIs

Returns

Exchange

Wishlist

Shopping Cart

Recommendations

Analytics

Reports

Marketplace

Bulk Upload

Voice Ordering

---

# Design Principles

The API must:

- Be stable.
- Be versioned.
- Be resource-oriented.
- Hide internal implementation.
- Return consistent responses.
- Support future channels.
- Support future mobile applications.
- Remain backward compatible.

---

# Summary

The Textile Commerce Automation Platform exposes a RESTful API organized around business capabilities rather than user interfaces or communication channels.

The APIs provide a consistent, secure, and extensible contract that supports the modular monolith architecture today while enabling future integrations with mobile applications, web frontends, partner systems, and additional messaging platforms.