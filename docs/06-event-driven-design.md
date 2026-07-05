# 06 - Event Driven Design

Version: 1.0

Status: Draft

Author: Architecture Team

---

# Purpose

This document defines the Event-Driven Architecture (EDA) used by the Textile Commerce Automation Platform (TCAP).

The system follows an event-driven communication model where business modules communicate through domain events rather than direct dependencies.

This architecture minimizes coupling, improves maintainability, and prepares the application for future migration from a Modular Monolith to Microservices.

---

# Why Event Driven?

Traditional applications often invoke one service directly from another.

Example

```
OrderService

↓

InventoryService

↓

PaymentService

↓

NotificationService
```

This creates tight coupling.

Instead, TCAP uses business events.

```
Order Approved

↓

Inventory Module

↓

Payment Module

↓

Notification Module
```

Each module reacts independently.

---

# Event Driven Principles

The architecture follows these principles.

1. Business events are immutable.

2. Events describe something that already happened.

3. Events are published once.

4. Events may have multiple consumers.

5. Publishers never know who consumes events.

6. Events represent business language.

7. Events are independent of Telegram.

8. Events should be idempotent.

---

# Event Categories

The platform defines the following event groups.

- Channel Events
- Product Events
- AI Events
- OCR Events
- Order Events
- Inventory Events
- Payment Events
- Invoice Events
- Notification Events
- System Events

---

# High-Level Event Flow

```mermaid
flowchart LR

Telegram --> ChannelAdapter

ChannelAdapter --> ProductEvents

ChannelAdapter --> OrderEvents

ProductEvents --> ProductModule

ProductModule --> AI

ProductModule --> Inventory

OrderEvents --> OrderModule

OrderModule --> Automation

Automation --> Invoice

Automation --> Payment

Automation --> Notification
```

---

# Event Structure

Every event follows a common structure.

```json
{
  "eventId": "UUID",
  "eventType": "OrderApproved",
  "aggregateId": "UUID",
  "aggregateType": "Order",
  "occurredAt": "timestamp",
  "version": 1,
  "payload": {}
}
```

---

# Event Naming Convention

Events use past tense.

Correct

ProductCreated

OrderApproved

PaymentReceived

InventoryReserved

Incorrect

CreateProduct

ApproveOrder

ReserveInventory

Events describe completed actions.

---

# Channel Events

These events originate from communication channels.

---

## ProductPostedEvent

Publisher

Channel Adapter

Consumers

Product Module

Payload

- Merchant
- Message
- Image
- Caption

---

## CustomerMessageReceivedEvent

Publisher

Channel Adapter

Consumers

AI Module

Order Module

---

## OrderRequestedEvent

Publisher

Channel Adapter

Consumers

Order Module

Payload

- Customer
- Product
- Quantity
- Original Message

---

# Product Events

---

## ProductCreatedEvent

Published when a product has been successfully created.

Publisher

Product Module

Consumers

Inventory Module

Search Module

Notification Module

---

## ProductUpdatedEvent

Publisher

Product Module

Consumers

Search Module

Inventory Module

---

## ProductArchivedEvent

Publisher

Product Module

Consumers

Search Module

---

# OCR Events

---

## OCRStartedEvent

Publisher

Product Module

Consumers

OCR Module

---

## OCRCompletedEvent

Publisher

OCR Module

Consumers

Product Module

Payload

- Extracted Text
- Price
- Confidence

---

## OCRFailedEvent

Publisher

OCR Module

Consumers

Notification Module

Audit Module

---

# AI Events

---

## AIAnalysisRequestedEvent

Publisher

Product Module

Consumers

AI Module

---

## AIAnalysisCompletedEvent

Publisher

AI Module

Consumers

Product Module

Payload

- Fabric

- Colour

- Pattern

- Category

- Tags

- Confidence

---

## AIAnalysisFailedEvent

Publisher

AI Module

Consumers

Notification Module

Audit Module

---

# Order Events

---

## OrderCreatedEvent

Publisher

Order Module

Consumers

Merchant Notification

Audit

---

## OrderApprovedEvent

Publisher

Order Module

Consumers

Automation Module

Inventory Module

Payment Module

Notification Module

---

## OrderRejectedEvent

Publisher

Order Module

Consumers

Notification Module

Audit Module

---

## OrderCancelledEvent

Publisher

Order Module

Consumers

Inventory Module

Payment Module

Notification Module

---

## OrderCompletedEvent

Publisher

Order Module

Consumers

Analytics

Notification

Audit

---

# Inventory Events

---

## InventoryReservedEvent

Publisher

Inventory Module

Consumers

Payment Module

---

## InventoryReleasedEvent

Publisher

Inventory Module

Consumers

Notification Module

---

## InventoryUpdatedEvent

Publisher

Inventory Module

Consumers

Analytics

---

## InventoryOutOfStockEvent

Publisher

Inventory Module

Consumers

Merchant Notification

---

# Invoice Events

---

## InvoiceGeneratedEvent

Publisher

Automation Module

Consumers

Payment Module

Notification Module

---

## InvoiceDownloadedEvent

Publisher

Invoice Module

Consumers

Audit Module

---

# Payment Events

---

## PaymentLinkCreatedEvent

Publisher

Payment Module

Consumers

Notification Module

---

## PaymentReceivedEvent

Publisher

Payment Module

Consumers

Order Module

Inventory Module

Notification Module

Analytics

---

## PaymentFailedEvent

Publisher

Payment Module

Consumers

Notification Module

Merchant Notification

---

# Notification Events

---

## NotificationRequestedEvent

Publisher

Business Modules

Consumers

Notification Module

---

## NotificationSentEvent

Publisher

Notification Module

Consumers

Audit Module

---

## NotificationFailedEvent

Publisher

Notification Module

Consumers

Retry Scheduler

Audit Module

---

# Automation Flow

```mermaid
sequenceDiagram

Merchant->>Order Module: Approve Order

Order Module-->>Event Bus: OrderApprovedEvent

Event Bus->>Inventory Module: Reserve Inventory

Inventory Module-->>Event Bus: InventoryReservedEvent

Event Bus->>Automation Module: Continue Workflow

Automation Module-->>Event Bus: InvoiceGeneratedEvent

Event Bus->>Payment Module: Create Payment

Payment Module-->>Event Bus: PaymentLinkCreatedEvent

Event Bus->>Notification Module: Notify Customer
```

---

# Product Upload Flow

```mermaid
sequenceDiagram

Merchant->>Channel Adapter: Upload Product

Channel Adapter-->>Event Bus: ProductPostedEvent

Event Bus->>Product Module: Create Product

Product Module-->>Event Bus: OCRStartedEvent

OCR Module-->>Event Bus: OCRCompletedEvent

Product Module-->>Event Bus: AIAnalysisRequestedEvent

AI Module-->>Event Bus: AIAnalysisCompletedEvent

Product Module-->>Event Bus: ProductCreatedEvent
```

---

# Event Processing Rules

Events must never contain business logic.

Events are immutable.

Handlers must be idempotent.

Events should be lightweight.

Events should contain only required data.

Events should never expose database entities.

---

# Event Delivery

MVP

Spring Application Events

Future

RabbitMQ

Kafka

AWS SNS

Google Pub/Sub

The business event classes remain unchanged.

---

# Error Handling

If an event consumer fails

- Log failure
- Retry where applicable
- Continue unrelated event processing
- Record audit entry

A failure in one consumer should not stop other consumers.

---

# Event Versioning

Each event contains

Version

Future schema changes increment the version.

Older consumers continue to work.

---

# Event Idempotency

Consumers must safely process duplicate events.

Strategies

- Event ID tracking
- Unique constraints
- Optimistic locking
- Status checks

---

# Future Event Store

Future releases may persist all business events.

Benefits

- Audit
- Replay
- Analytics
- Debugging
- Event Sourcing

The MVP does not require Event Sourcing.

---

# Event Catalog

| Event | Publisher | Consumers |
|--------|-----------|-----------|
| ProductPosted | Channel Adapter | Product |
| ProductCreated | Product | Inventory, Search |
| OCRCompleted | OCR | Product |
| AIAnalysisCompleted | AI | Product |
| OrderRequested | Channel Adapter | Order |
| OrderCreated | Order | Notification |
| OrderApproved | Order | Automation |
| InventoryReserved | Inventory | Payment |
| InvoiceGenerated | Automation | Payment |
| PaymentLinkCreated | Payment | Notification |
| PaymentReceived | Payment | Order, Notification |
| OrderCompleted | Order | Analytics |

---

# Architectural Benefits

The event-driven model provides

- Loose coupling
- Easier testing
- Better maintainability
- Clear module ownership
- Easy feature addition
- Future microservice migration
- Independent event consumers
- Better scalability

---

# Summary

The Textile Commerce Automation Platform uses an Event-Driven Architecture where business modules communicate exclusively through domain events.

This approach enables a clean Modular Monolith for the MVP while establishing a migration path toward distributed services without changing business logic.

All future modules should integrate with the system by publishing or consuming business events rather than introducing direct dependencies.