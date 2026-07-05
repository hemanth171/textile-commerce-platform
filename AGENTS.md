# AGENTS.md

## Purpose

This document helps AI coding agents understand how to work inside this repository.

The project follows strict architectural rules.

Do not violate module boundaries.

---

# High-Level Goal

Build an AI-powered commerce automation platform for textile merchants.

Workflow

Merchant

↓

Telegram

↓

Product Creation

↓

Customer Orders

↓

Merchant Approval

↓

Inventory

↓

Invoice

↓

Payment

↓

Notification

---

# Project Layout

```text
src/main/java/com/tcap/

shared/

channel/

merchant/

customer/

product/

inventory/

order/

payment/

notification/

automation/

ai/

ocr/

search/

security/

admin/
```

Each module owns its code.

Do not move classes between modules.

---

# Development Rules

## DO

Write modular code.

Write tests.

Use constructor injection.

Follow SOLID.

Follow DDD.

Publish domain events.

Keep controllers thin.

Update documentation.

Use interfaces.

Use MapStruct.

Use immutable DTOs.

---

## DON'T

Don't put business logic in controllers.

Don't put business logic in repositories.

Don't access another module's repositories.

Don't create cyclic dependencies.

Don't hardcode provider implementations.

Don't expose entities.

Don't skip tests.

Don't ignore validation.

---

# Layering

Controller

↓

Service

↓

Repository

↓

Database

Never bypass the service layer.

---

# External Integrations

External systems must always be behind interfaces.

Telegram

OCR

AI

Payments

Notifications

Storage

Future providers should be replaceable.

---

# Events

Use Spring Application Events.

Good Event

OrderCreatedEvent

Bad Event

ProcessOrderNowEvent

Events describe facts.

Commands request work.

---

# Database Rules

Use Flyway.

Never edit old migrations.

Always create new migrations.

Use UUIDs.

Use optimistic locking.

Use indexes where appropriate.

---

# API Rules

REST only.

JSON only.

Consistent response format.

Validation everywhere.

Swagger documentation required.

---

# Testing

Minimum expectations

Unit Tests

Integration Tests

Validation Tests

Repository Tests

Mock external providers.

Never depend on real Telegram or AI services during tests.

---

# Performance

Avoid N+1 queries.

Use pagination.

Use indexes.

Cache only where appropriate.

Measure before optimizing.

---

# Security

JWT Authentication.

Input validation.

Output encoding where applicable.

No secrets in Git.

Audit sensitive actions.

---

# Logging

Use structured logging.

Include correlation IDs.

Never log secrets.

---

# AI Providers

The AI module should expose:

Analyze Product Image

Generate Description

Detect Fabric

Detect Colour

Estimate Confidence

Provider implementations must be interchangeable.

---

# OCR Providers

OCR module should expose:

Extract Text

Extract Price

Extract Product Code

Support future provider replacement.

---

# Telegram Adapter

Telegram only converts messages into business events.

Business logic belongs elsewhere.

---

# Payments

Payment providers should implement a common interface.

Future providers:

Razorpay

PhonePe

Cashfree

Stripe

Mock Provider

---

# Long-Term Vision

Current

Telegram Commerce

Future

WhatsApp

Instagram

Facebook Messenger

Web

Mobile

The business layer must remain unchanged when adding new channels.

---

# Code Quality Checklist

Before completing a task verify:

- Builds successfully
- Tests pass
- No warnings
- Documentation updated
- Architecture preserved
- No duplicated logic
- Module boundaries maintained
- External providers abstracted

---

# Guiding Principle

Write code that a senior engineer would be happy to maintain five years from now.

If there is a conflict between speed and architecture,

always choose architecture.