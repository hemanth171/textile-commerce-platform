# 07 - Module Design

Version: 1.0

Status: Draft

Author: Architecture Team

---

# Purpose

This document defines the module architecture for the Textile Commerce Automation Platform (TCAP).

The platform follows a Modular Monolith architecture where each module encapsulates a single business capability.

Each module owns its business logic, data, events, and APIs.

Modules communicate through Domain Events.

No module directly modifies another module's data.

---

# Module Overview

The platform consists of the following modules.

```

Channel Adapter

Merchant

Customer

Product

Inventory

Order

Automation

Payment

Notification

AI

OCR

Search

Administration

Security

Shared

```

---

# High-Level Module Diagram

```mermaid
flowchart TD

CHANNEL[Channel Adapter]

CHANNEL --> PRODUCT

CHANNEL --> ORDER

PRODUCT --> AI

PRODUCT --> OCR

ORDER --> AUTOMATION

AUTOMATION --> INVENTORY

AUTOMATION --> PAYMENT

AUTOMATION --> NOTIFICATION

PRODUCT --> SEARCH

MERCHANT --> PRODUCT

MERCHANT --> ORDER
```

---

# Shared Module

Purpose

Provides reusable infrastructure.

Responsibilities

- Base Entities
- Common DTOs
- Utility Classes
- Exceptions
- Event Infrastructure
- Constants
- Validation
- Configuration

Owns

Nothing

Used By

Every Module

---

# Channel Adapter Module

Purpose

Abstracts communication platforms.

Responsibilities

Receive incoming messages.

Normalize channel payloads.

Publish business events.

Send outgoing messages.

Supported Channels

Telegram

Future

WhatsApp

Instagram

Facebook

Website

Events Published

ProductPostedEvent

OrderRequestedEvent

CustomerMessageReceivedEvent

Depends On

Shared Module

---

# Merchant Module

Purpose

Manage merchant accounts.

Responsibilities

Merchant registration.

Merchant settings.

Business profile.

Merchant preferences.

Business configuration.

Owns

Merchant

Business Settings

Publishes

MerchantCreatedEvent

MerchantUpdatedEvent

Consumes

None

---

# Customer Module

Purpose

Manage customer information.

Responsibilities

Customer profile.

Purchase history.

Customer preferences.

Customer lookup.

Owns

Customer

Consumes

OrderCompletedEvent

Publishes

CustomerCreatedEvent

---

# Product Module

Purpose

Manage products.

Responsibilities

Create products.

Update products.

Archive products.

Search metadata.

Generate SKU.

Manage images.

Manage catalog.

Owns

Product

ProductImage

ProductMetadata

Publishes

ProductCreatedEvent

ProductUpdatedEvent

ProductArchivedEvent

Consumes

ProductPostedEvent

OCRCompletedEvent

AIAnalysisCompletedEvent

---

# Inventory Module

Purpose

Manage stock.

Responsibilities

Reserve stock.

Release stock.

Update stock.

Track availability.

Prevent overselling.

Owns

Inventory

InventoryHistory

Publishes

InventoryReservedEvent

InventoryReleasedEvent

InventoryUpdatedEvent

InventoryOutOfStockEvent

Consumes

OrderApprovedEvent

OrderCancelledEvent

---

# Order Module

Purpose

Manage customer orders.

Responsibilities

Create order.

Approve order.

Reject order.

Cancel order.

Track order status.

Manage order lifecycle.

Owns

Order

OrderItem

Publishes

OrderCreatedEvent

OrderApprovedEvent

OrderRejectedEvent

OrderCompletedEvent

Consumes

OrderRequestedEvent

PaymentReceivedEvent

---

# Automation Module

Purpose

Coordinate business workflows.

Responsibilities

Invoice generation.

Workflow orchestration.

Business automation.

Trigger downstream actions.

Owns

Workflow State

Publishes

InvoiceGeneratedEvent

NotificationRequestedEvent

Consumes

OrderApprovedEvent

InventoryReservedEvent

---

# Payment Module

Purpose

Manage payments.

Responsibilities

Generate payment links.

Track payment status.

Support payment providers.

Refund support.

Owns

Payment

Transaction

Publishes

PaymentLinkCreatedEvent

PaymentReceivedEvent

PaymentFailedEvent

Consumes

InvoiceGeneratedEvent

---

# Notification Module

Purpose

Manage notifications.

Responsibilities

Merchant notifications.

Customer notifications.

Retry failed messages.

Template management.

Owns

Notification

NotificationHistory

Publishes

NotificationSentEvent

NotificationFailedEvent

Consumes

NotificationRequestedEvent

PaymentReceivedEvent

OrderRejectedEvent

---

# AI Module

Purpose

Provide AI capabilities.

Responsibilities

Image understanding.

Fabric detection.

Colour detection.

Pattern recognition.

Metadata generation.

Embeddings.

Owns

AIResult

Consumes

AIAnalysisRequestedEvent

Publishes

AIAnalysisCompletedEvent

AIAnalysisFailedEvent

---

# OCR Module

Purpose

Extract text from images.

Responsibilities

Price extraction.

Caption extraction.

Text recognition.

Confidence scoring.

Owns

OCRResult

Consumes

OCRStartedEvent

Publishes

OCRCompletedEvent

OCRFailedEvent

---

# Search Module

Purpose

Search products.

Responsibilities

Text search.

Metadata search.

Similarity search.

Future vector search.

Owns

Search Index

Consumes

ProductCreatedEvent

ProductUpdatedEvent

---

# Administration Module

Purpose

Platform administration.

Responsibilities

Merchant management.

Platform settings.

Monitoring.

Audit.

Reports.

Owns

Admin Settings

Audit Dashboard

---

# Security Module

Purpose

Authentication and Authorization.

Responsibilities

JWT

RBAC

Permissions

Session Management

API Security

Owns

User Sessions

Roles

Permissions

---

# Module Dependencies

```text
Shared

↑

Channel

↑

Merchant

↑

Product

↑

Order

↑

Automation

↑

Inventory

↑

Payment

↑

Notification
```

Rules

Dependencies move downward only.

Circular dependencies are prohibited.

---

# Module Ownership Matrix

| Module | Owns |
|----------|---------------------------|
| Merchant | Merchant |
| Customer | Customer |
| Product | Product, ProductImage |
| Inventory | Inventory |
| Order | Order, OrderItem |
| Payment | Payment |
| Notification | Notification |
| AI | AIResult |
| OCR | OCRResult |
| Search | Search Index |
| Channel | Message Mapping |
| Security | Authentication |

---

# Communication Rules

Modules communicate using:

Domain Events

Never using:

Repository access

Database sharing

Direct entity modification

Example

Correct

```

Order Module

↓

OrderApprovedEvent

↓

Inventory Module

```

Incorrect

```

OrderService

↓

InventoryRepository.save()

```

---

# Package Structure

Example

```

product/

controller/

service/

domain/

repository/

event/

dto/

mapper/

config/

exception/

```

Every module follows the same structure.

---

# Public Interfaces

Only Controllers and Events are public.

Everything else remains internal.

This ensures loose coupling.

---

# Testing Strategy

Each module shall have

Unit Tests

Integration Tests

Repository Tests

Event Tests

Controller Tests

---

# Future Microservice Extraction

Each module is designed so it can become an independent microservice.

Example

Current

```

Spring Boot

├── Product Module

├── Order Module

├── Payment Module

```

Future

```

Product Service

Order Service

Payment Service

```

Business logic remains unchanged.

---

# Summary

The Modular Monolith architecture organizes the application into independent business modules with clear ownership boundaries.

Each module encapsulates its own data, business logic, APIs, and events while interacting with other modules only through domain events.

This design minimizes coupling, maximizes maintainability, and provides a smooth migration path toward a distributed microservice architecture if future business growth requires it.