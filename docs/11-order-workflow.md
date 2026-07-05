# 11 - Order Workflow

**Version:** 1.0

**Status:** Draft

**Author:** Architecture Team

---

# Purpose

This document defines the complete order processing workflow for the Textile Commerce Automation Platform (TCAP).

The workflow describes how customer orders are created, validated, approved, fulfilled, paid, and completed.

It also defines alternative paths, exception handling, state transitions, business rules, and automation points.

This document serves as the functional specification for the Order Module and Automation Module.

---

# Workflow Goals

The order workflow must:

- Minimize merchant effort
- Automate repetitive tasks
- Prevent inventory conflicts
- Support manual merchant approval
- Generate invoices automatically
- Generate payment requests automatically
- Keep customers informed
- Maintain complete audit history

---

# Actors

The following actors participate in the workflow.

Merchant

Customer

Telegram Bot

Channel Adapter

Order Module

Product Module

Inventory Module

Automation Module

Payment Module

Notification Module

AI Module

OCR Module

---

# Happy Path Overview

```text
Merchant posts product

↓

Product Created

↓

Customer replies to product

↓

Order Request Created

↓

Merchant Approves

↓

Inventory Reserved

↓

Invoice Generated

↓

Payment Link Generated

↓

Customer Pays

↓

Payment Confirmed

↓

Order Completed

↓

Customer Notified
```

---

# Workflow Stages

The order workflow consists of the following stages.

1. Product Publishing

2. Customer Order Request

3. Merchant Approval

4. Inventory Reservation

5. Invoice Generation

6. Payment Generation

7. Payment Confirmation

8. Order Completion

9. Customer Notification

---

# Stage 1 - Product Publishing

Merchant uploads:

- Product Image
- Caption
- Price

Telegram Bot receives the message.

Channel Adapter publishes:

```
ProductPostedEvent
```

Product Module:

- Downloads image
- Calls OCR
- Calls AI
- Creates Product
- Generates SKU
- Stores metadata

Publishes:

```
ProductCreatedEvent
```

---

# Stage 2 - Customer Order Request

Customer replies to the product message.

Example

```
Need 2 pieces
```

Telegram Adapter:

- Detects reply
- Resolves Product
- Identifies Customer

Publishes:

```
OrderRequestedEvent
```

Order Module creates:

Order

Status

```
PENDING_APPROVAL
```

Merchant receives notification.

---

# Stage 3 - Merchant Approval

Merchant receives:

```
Customer

Priya

Product

Blue Silk Saree

Qty

2

[Approve]

[Reject]

[Unavailable]
```

Merchant selects:

Approve

Order Module updates:

```
APPROVED
```

Publishes

```
OrderApprovedEvent
```

---

# Stage 4 - Inventory Reservation

Inventory Module receives:

```
OrderApprovedEvent
```

Inventory validation:

- Product exists
- Stock available
- Quantity sufficient

Inventory updates:

Available Quantity

↓

Reserved Quantity

Publishes:

```
InventoryReservedEvent
```

---

# Stage 5 - Invoice Generation

Automation Module receives:

```
InventoryReservedEvent
```

Creates:

Invoice Number

Invoice PDF

Tax Calculation

Publishes

```
InvoiceGeneratedEvent
```

---

# Stage 6 - Payment Generation

Payment Module receives:

```
InvoiceGeneratedEvent
```

Creates

Payment Record

UPI Link

Payment QR Code

Publishes

```
PaymentLinkCreatedEvent
```

---

# Stage 7 - Customer Payment

Customer pays.

Payment Provider confirms.

Payment Module updates

```
PAID
```

Publishes

```
PaymentReceivedEvent
```

---

# Stage 8 - Order Completion

Order Module receives

```
PaymentReceivedEvent
```

Updates

```
COMPLETED
```

Publishes

```
OrderCompletedEvent
```

---

# Stage 9 - Customer Notification

Notification Module sends

```
Order Confirmed

Invoice Attached

Payment Received

Thank You
```

Workflow completed.

---

# Complete Sequence Diagram

```mermaid
sequenceDiagram

Merchant->>Telegram: Post Product

Telegram->>Channel Adapter: Webhook

Channel Adapter->>Product Module: ProductPostedEvent

Product Module->>OCR Module: Extract Text

OCR Module-->>Product Module: OCR Result

Product Module->>AI Module: Analyze Image

AI Module-->>Product Module: Metadata

Product Module->>Database: Save Product

Customer->>Telegram: Reply to Product

Telegram->>Channel Adapter: Webhook

Channel Adapter->>Order Module: OrderRequestedEvent

Order Module->>Merchant: Approval Request

Merchant-->>Order Module: Approve

Order Module->>Inventory Module: Reserve Stock

Inventory Module-->>Automation Module: InventoryReservedEvent

Automation Module->>Payment Module: Generate Payment

Payment Module->>Customer: Payment Link

Customer->>Payment Provider: Pay

Payment Provider->>Payment Module: Payment Received

Payment Module->>Order Module: Complete Order

Order Module->>Notification Module: Notify Customer
```

---

# Order State Machine

```mermaid
stateDiagram-v2

[*] --> PENDING_APPROVAL

PENDING_APPROVAL --> APPROVED

PENDING_APPROVAL --> REJECTED

PENDING_APPROVAL --> UNAVAILABLE

APPROVED --> INVENTORY_RESERVED

INVENTORY_RESERVED --> INVOICE_GENERATED

INVOICE_GENERATED --> PAYMENT_PENDING

PAYMENT_PENDING --> PAID

PAID --> COMPLETED

REJECTED --> [*]

UNAVAILABLE --> [*]

COMPLETED --> [*]
```

---

# Order Status Definitions

| Status | Description |
|---------|-------------|
| PENDING_APPROVAL | Waiting for merchant decision |
| APPROVED | Merchant approved order |
| REJECTED | Merchant rejected order |
| UNAVAILABLE | Product unavailable |
| INVENTORY_RESERVED | Stock reserved |
| INVOICE_GENERATED | Invoice created |
| PAYMENT_PENDING | Waiting for payment |
| PAID | Customer payment received |
| COMPLETED | Order completed |
| CANCELLED | Order cancelled |

---

# Business Rules

## Product Reference

Customer must reply to an existing product message.

---

## Merchant Approval

Every order requires merchant approval.

No automatic approvals.

---

## Inventory

Inventory cannot become negative.

---

## Payment

Payment link is generated only after inventory reservation.

---

## Completion

Order is completed only after successful payment.

---

## Duplicate Orders

Duplicate reply messages shall be ignored.

---

# Alternative Flows

## Product Unavailable

Merchant selects:

Unavailable

Customer receives:

```
Sorry.

This product is currently unavailable.
```

Workflow ends.

---

## Merchant Rejects

Merchant selects:

Reject

Customer receives:

```
Sorry.

Your order has been rejected.
```

Workflow ends.

---

## Payment Failure

Payment fails.

Order remains:

```
PAYMENT_PENDING
```

Customer receives new payment link.

---

## Inventory Shortage

Inventory validation fails.

Merchant notified.

Customer informed.

Workflow ends.

---

# Exception Handling

| Exception | Action |
|------------|--------|
| Invalid Product | Reject order |
| Unknown Customer | Create customer |
| Duplicate Reply | Ignore |
| AI Failure | Continue without metadata |
| OCR Failure | Merchant enters details manually |
| Payment Failure | Retry payment |
| Telegram Failure | Retry notification |

---

# Event Flow

```text
ProductPostedEvent

↓

ProductCreatedEvent

↓

OrderRequestedEvent

↓

OrderApprovedEvent

↓

InventoryReservedEvent

↓

InvoiceGeneratedEvent

↓

PaymentLinkCreatedEvent

↓

PaymentReceivedEvent

↓

OrderCompletedEvent
```

---

# Audit Trail

The system records:

- Customer
- Merchant
- Product
- Quantity
- Approval Time
- Invoice Number
- Payment Reference
- Status Changes
- Notifications Sent

Every transition is auditable.

---

# SLA Targets

| Operation | Target |
|------------|---------|
| Order Creation | < 1 second |
| Merchant Approval Notification | < 2 seconds |
| Inventory Reservation | < 1 second |
| Invoice Generation | < 3 seconds |
| Payment Link Generation | < 2 seconds |
| Customer Notification | < 2 seconds |

---

# Retry Strategy

Automatic retries for:

- Telegram API
- Payment Provider
- Notification Delivery

No retries for:

- Merchant Approval
- Customer Decisions

---

# Future Enhancements

The workflow supports future additions:

- Multi-product orders
- Shopping cart
- Partial payments
- Cash on Delivery
- Returns
- Exchanges
- Shipment tracking
- Courier integration
- GST invoices
- Loyalty rewards

---

# Design Principles

The order workflow follows these principles.

- Merchant remains in control.
- Automation handles repetitive work.
- Every transition is event-driven.
- Every action is auditable.
- Business rules are independent of Telegram.
- Failures are isolated and recoverable.

---

# Summary

The Order Workflow defines the complete lifecycle of an order from product publication to successful payment and completion.

It combines merchant approval, inventory validation, invoice generation, payment processing, and customer notifications into a consistent event-driven business process.

This workflow serves as the implementation blueprint for the Order Module, Automation Module, Payment Module, Inventory Module, and Notification Module while ensuring that the platform remains scalable, maintainable, and extensible.