# Phase 2 – Domain Model & Database Foundation

## Objective

You are a Senior Staff Software Engineer continuing the implementation of the Textile Commerce Automation Platform (TCAP).

Phase 1 established the technical foundation.

This phase builds the complete business domain model and database layer.

No Telegram integration.

No AI integration.

No OCR.

No payment integration.

No external APIs.

Focus only on the domain model and persistence.

---

# Read These Documents First

Before implementing anything, read:

docs/

04-domain-model.md

05-database-design.md

06-event-driven-design.md

07-module-design.md

11-order-workflow.md

12-api-specification.md

---

# Phase Goal

Build a production-quality domain model.

Every business entity should exist.

Database schema should be complete.

Repositories should be implemented.

Relationships should be correctly mapped.

No REST APIs yet.

---

# Modules To Implement

Merchant

Customer

Product

Inventory

Order

OrderItem

Payment

Invoice

Notification

AI Metadata

Product Image

Audit Log

---

# Domain Model

Implement all entities using JPA.

Every entity should extend:

```java
AuditableEntity
```

Every entity should contain

- UUID Primary Key
- createdAt
- updatedAt
- createdBy
- updatedBy
- version (Optimistic Locking)

---

# Merchant Module

Create

Merchant Entity

Merchant Repository

Merchant Service

Merchant Mapper

Merchant DTOs

Merchant Events (empty placeholders)

Fields

- id
- businessName
- ownerName
- phoneNumber
- email
- telegramChatId
- status

---

# Customer Module

Create

Customer Entity

Customer Repository

Customer Service

Fields

- id
- telegramUserId
- name
- phone
- address
- status

---

# Product Module

Create

Product Entity

ProductImage Entity

AIMetadata Entity

Repositories

DTOs

Mapper

Fields

- sku
- title
- description
- category
- fabric
- colour
- size
- price
- status

Relationship

Merchant

1 → Many Products

---

# Inventory Module

Create

Inventory Entity

Repository

Service

Fields

- availableQuantity
- reservedQuantity
- soldQuantity

One inventory record per product.

---

# Order Module

Create

Order Entity

OrderItem Entity

Repository

Service

Mapper

Fields

Order Number

Status

Total

Approval Timestamp

Completion Timestamp

Relationships

Customer

Merchant

Order Items

Payment

Invoice

---

# Payment Module

Create

Payment Entity

Repository

Fields

Reference Number

Amount

Status

Provider

Transaction ID

Payment Time

---

# Invoice Module

Create

Invoice Entity

Repository

Fields

Invoice Number

PDF Path

Status

Generated Time

---

# Notification Module

Create

Notification Entity

Repository

Fields

Channel

Recipient

Message

Status

Sent Time

---

# AI Module

Create

AIMetadata Entity

Repository

Fields

Fabric

Colour

Confidence Score

Extracted Text

Model Version

---

# Audit Module

Create

AuditLog Entity

Repository

Fields

Entity Type

Entity ID

Action

User

Timestamp

Correlation ID

---

# Enumerations

Create enums for

MerchantStatus

CustomerStatus

ProductStatus

InventoryStatus

OrderStatus

PaymentStatus

InvoiceStatus

NotificationStatus

UserRole

EventType

---

# Repository Layer

Create Spring Data repositories for every entity.

Repositories should expose only business-relevant queries.

Avoid unnecessary custom SQL.

---

# Database

Create Flyway migrations.

Generate complete database schema.

Include

Primary Keys

Foreign Keys

Indexes

Unique Constraints

Optimistic Locking

Audit Columns

---

# Relationships

Implement

Merchant → Products

Product → Inventory

Product → Images

Product → AI Metadata

Customer → Orders

Order → Order Items

Order → Payment

Order → Invoice

---

# Validation

Implement Bean Validation.

Examples

Price > 0

Quantity > 0

Merchant Name Required

SKU Required

Phone Number Format

Email Validation

---

# Domain Services

Create service interfaces and implementations.

Business methods may contain TODOs where logic belongs to later phases.

Example

createProduct()

createOrder()

approveOrder()

reserveInventory()

generateInvoice()

---

# Mapping

Use MapStruct.

Create mappers for

Merchant

Customer

Product

Order

Payment

Invoice

Notification

---

# Events

Create placeholder domain events.

Do not publish them yet.

Examples

ProductCreatedEvent

OrderCreatedEvent

OrderApprovedEvent

InventoryReservedEvent

PaymentReceivedEvent

InvoiceGeneratedEvent

NotificationSentEvent

---

# Testing

Write

Repository Tests

Entity Mapping Tests

Flyway Migration Test

Optimistic Locking Test

Validation Tests

Use Testcontainers for PostgreSQL.

---

# Documentation

Update README with

Database schema

Module descriptions

ER diagram reference

---

# Deliverables

By the end of this phase the project shall include

✔ Complete domain model

✔ Database schema

✔ Flyway migrations

✔ JPA mappings

✔ Repositories

✔ DTOs

✔ MapStruct mappers

✔ Domain services

✔ Validation

✔ Unit tests

✔ Integration tests

---

# Acceptance Criteria

The following should succeed

```bash
mvn clean test
```

```bash
docker compose up
```

Application starts.

Flyway creates all tables.

Repositories function correctly.

Relationships load correctly.

Validation works.

Tests pass.

No compilation warnings.

---

# Do NOT Build

Do NOT implement

Telegram Adapter

Webhook Processing

AI Integration

OCR

REST Controllers

Payment Gateway

Notification Delivery

Business Automation

Those belong to later phases.

---

# Coding Standards

Follow Domain-Driven Design.

Keep entities focused on business concepts.

Avoid anemic domain models where practical.

Use constructor injection.

Prefer immutable DTOs.

Use package-private visibility where possible.

Keep modules independent.

Do not access another module's repositories directly.

Communicate through service interfaces.

---

# Expected Outcome

At the end of Phase 2, the Textile Commerce Automation Platform should have a complete, production-ready business domain model and relational database schema that serves as the foundation for all future business features and integrations.