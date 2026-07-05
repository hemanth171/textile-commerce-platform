# Phase 4 – Telegram Integration & MVP Completion

## Objective

You are continuing the implementation of the Textile Commerce Automation Platform (TCAP).

The technical foundation, domain model, and REST APIs are already implemented.

This phase integrates the platform with Telegram and implements the complete end-to-end MVP workflow.

The goal is that a merchant can post a product in Telegram, a customer can place an order by replying, the merchant can approve it, and the system automatically completes the remaining business process.

---

# Read These Documents

Before implementation, read:

docs/03-system-architecture.md

docs/06-event-driven-design.md

docs/07-module-design.md

docs/08-channel-adapter.md

docs/09-ai-design.md

docs/10-telegram-bot-design.md

docs/11-order-workflow.md

docs/13-security.md

docs/14-deployment.md

docs/15-roadmap.md

---

# MVP Business Flow

Implement the following workflow.

Merchant posts a product image in a Telegram group.

↓

Telegram sends webhook.

↓

Channel Adapter receives update.

↓

Download image.

↓

Extract caption.

↓

Run OCR.

↓

Run AI metadata extraction.

↓

Create Product.

↓

Generate SKU.

↓

Store product and image.

↓

Customer replies to the product message.

↓

Resolve referenced product.

↓

Create Order.

↓

Notify Merchant.

↓

Merchant approves.

↓

Reserve inventory.

↓

Generate invoice.

↓

Generate payment request.

↓

Customer pays.

↓

Payment confirmed.

↓

Complete order.

↓

Notify customer.

---

# Telegram Integration

Implement:

Telegram Bot

Webhook endpoint

Webhook verification

Message parsing

Photo download

Caption extraction

Reply detection

Callback query handling

Inline keyboard support

Merchant approval buttons

Customer notifications

Bot configuration

---

# Channel Adapter

The Telegram Adapter must only translate Telegram messages into business events.

It must never contain business logic.

Responsibilities:

- Receive webhook updates
- Parse Telegram payloads
- Convert Telegram updates into internal commands/events
- Send outbound messages

All business decisions belong to services.

---

# OCR Integration

Implement an OCR abstraction.

Create:

```text
OCRProvider
```

Provide an initial implementation using Tesseract or another open-source OCR library.

Extract:

- Price
- Product code (if present)
- Text printed on the image

If OCR fails, continue processing and allow manual correction.

---

# AI Integration

Create an AI provider abstraction.

Responsibilities:

- Detect fabric
- Detect colour
- Generate product title
- Generate product description
- Estimate confidence score

Support provider switching through configuration.

The AI layer must be independent of the rest of the application.

---

# Product Processing

Implement:

Automatic SKU generation

Image storage (MinIO)

AI metadata persistence

OCR result persistence

Duplicate image detection (basic hash comparison)

---

# Event Framework

Publish and consume domain events.

Implement at minimum:

ProductCreatedEvent

OrderCreatedEvent

OrderApprovedEvent

InventoryReservedEvent

InvoiceGeneratedEvent

PaymentRequestedEvent

PaymentReceivedEvent

OrderCompletedEvent

NotificationRequestedEvent

NotificationSentEvent

Use Spring Application Events.

Ensure handlers are idempotent.

---

# Order Workflow

Implement the complete state machine.

States:

PENDING_APPROVAL

APPROVED

REJECTED

UNAVAILABLE

INVENTORY_RESERVED

INVOICE_GENERATED

PAYMENT_PENDING

PAID

COMPLETED

CANCELLED

Validate all transitions.

---

# Inventory

Implement:

Inventory reservation

Inventory release

Inventory adjustment

Prevent negative stock.

---

# Invoice

Generate invoice numbers.

Generate PDF invoices.

Store PDFs in MinIO.

Associate invoices with orders.

---

# Payments

Implement a payment provider abstraction.

Initial implementation may generate a mock UPI payment link.

Handle:

Payment request

Payment callback

Payment confirmation

Payment failure

Do not hardcode provider-specific logic.

---

# Notifications

Send notifications through Telegram.

Templates:

Order received

Order approved

Order rejected

Payment request

Payment received

Order completed

---

# Error Handling

Implement retries for:

Telegram API failures

AI provider failures

OCR failures

Payment callback processing

Do not retry business validation failures.

---

# Security

Validate Telegram webhook requests.

Protect bot token.

Validate uploaded media.

Use correlation IDs throughout the workflow.

Never expose secrets in logs.

---

# Logging

Log:

Incoming Telegram updates

Event publication

Event handling

AI requests

OCR requests

Payment requests

Errors

Performance metrics

All logs must include correlation IDs.

---

# Testing

Implement:

Unit tests

Integration tests

End-to-end workflow tests

Webhook tests

Telegram payload tests

AI provider mock tests

OCR mock tests

Payment mock tests

---

# Docker

Update Docker Compose to include:

Application

PostgreSQL

Redis

MinIO

OCR service (if external)

---

# README

Update with:

Telegram bot setup

Webhook configuration

Running locally

Environment variables

End-to-end workflow example

Architecture overview

---

# Deliverables

By the end of this phase, the project shall include:

✔ Telegram Bot integration

✔ Channel Adapter

✔ OCR abstraction

✔ AI abstraction

✔ Product processing pipeline

✔ Event-driven workflow

✔ Order lifecycle

✔ Inventory reservation

✔ Invoice generation

✔ Payment abstraction

✔ Notification service

✔ End-to-end tests

✔ Updated Docker environment

✔ Updated documentation

---

# Acceptance Criteria

A complete demo scenario must work:

1. Merchant posts a product image.
2. Product is created automatically.
3. Customer replies to the product.
4. Order is created.
5. Merchant approves.
6. Inventory is reserved.
7. Invoice is generated.
8. Payment request is generated.
9. Payment is confirmed (mock or provider).
10. Order is completed.
11. Customer receives confirmation.

The following commands succeed:

```bash
mvn clean verify
```

```bash
docker compose up
```

All automated tests pass.

Health endpoints report healthy status.

Swagger documentation remains functional.

---

# Coding Standards

- Keep the Channel Adapter free of business logic.
- Use event-driven communication between modules.
- Prefer constructor injection.
- Use interfaces for external providers.
- Ensure handlers are idempotent.
- Keep modules loosely coupled.
- Follow SOLID principles.
- Write meaningful JavaDoc for public APIs.
- Avoid premature optimization.

---

# Expected Outcome

At the end of Phase 4, the Textile Commerce Automation Platform should function as a complete MVP.

A merchant should be able to manage products and orders entirely through Telegram while the platform automates product creation, order processing, inventory reservation, invoice generation, payment requests, and customer notifications.

The architecture should remain modular, testable, and ready for future expansion to additional messaging channels such as WhatsApp, Instagram, or web applications.