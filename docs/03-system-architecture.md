# 03 - System Architecture

Version: 1.0

Status: Draft

Author: Architecture Team

---

# Purpose

This document defines the high-level architecture of the Textile Commerce Automation Platform (TCAP).

It describes the major architectural components, their responsibilities, communication patterns, deployment boundaries, and architectural principles.

This document serves as the primary architectural reference for the project.

All detailed module specifications reference this document.

---

# Architecture Goals

The architecture has been designed with the following goals:

- Modular
- Maintainable
- Testable
- Event Driven
- AI Ready
- Channel Agnostic
- Cloud Ready
- Easily Extendable
- Production Ready

---

# Architectural Principles

## 1. Modular Monolith

The MVP shall be implemented as a Modular Monolith.

Each business capability is implemented as an independent module with clearly defined boundaries.

Modules communicate through domain events rather than direct coupling.

Future migration to microservices should require minimal changes.

---

## 2. Channel Agnostic

The business layer must never depend on Telegram.

Telegram is simply the first communication channel.

Future channels include

- WhatsApp
- Instagram
- Facebook Messenger
- Mobile Application
- Website
- Marketplace Integrations

All communication channels must implement a common Channel Adapter interface.

---

## 3. Event Driven

Business modules communicate through business events.

Example

Product Posted

↓

Product Created

↓

Order Requested

↓

Order Approved

↓

Invoice Generated

↓

Payment Received

↓

Order Completed

Modules should not directly invoke unrelated business modules whenever an event can be used instead.

---

## 4. AI Assisted

Artificial Intelligence enhances the merchant workflow.

AI is responsible for:

- OCR
- Product Metadata Extraction
- Product Classification
- Image Understanding
- Customer Intent Detection
- Search Assistance

AI never makes business decisions.

Merchant approval is mandatory.

---

## 5. Clean Architecture

Business rules remain independent of:

- Telegram
- Databases
- AI Providers
- Payment Providers
- Frameworks

External integrations are replaceable.

---

# High Level Architecture

```mermaid
flowchart TD

TG[Telegram Group]

TG --> CA[Channel Adapter]

CA --> APP[Application Core]

APP --> PRODUCT[Product Module]

APP --> ORDER[Order Module]

APP --> INVENTORY[Inventory Module]

APP --> PAYMENT[Payment Module]

APP --> NOTIFICATION[Notification Module]

APP --> AI[AI Module]

APP --> OCR[OCR Module]

APP --> AUTOMATION[Automation Engine]

PRODUCT --> DB[(PostgreSQL)]

ORDER --> DB

INVENTORY --> DB

PAYMENT --> DB

NOTIFICATION --> DB

AUTOMATION --> DB
```

---

# Layered Architecture

The system consists of five logical layers.

## Layer 1

Communication Layer

Responsibilities

Receive external requests.

Examples

Telegram

Future

WhatsApp

Instagram

Website

---

## Layer 2

Channel Adapter Layer

Responsibilities

Normalize communication.

Convert platform-specific messages into standard business events.

Example

Telegram Message

↓

OrderRequestedEvent

---

## Layer 3

Application Layer

Contains all business modules.

Examples

Product

Order

Inventory

Automation

Notification

Payment

Merchant

Customer

Admin

---

## Layer 4

Infrastructure Layer

Provides

Database

Object Storage

Cache

Message Queue

Logging

Monitoring

AI Providers

OCR Providers

---

## Layer 5

External Systems

Examples

Telegram

Payment Gateway

AI Services

Email

SMS

Cloud Storage

---

# Major Components

## Channel Adapter

Responsibilities

Receive platform messages.

Normalize incoming data.

Publish business events.

Send outgoing messages.

Future implementations

Telegram Adapter

WhatsApp Adapter

Instagram Adapter

---

## Product Module

Responsibilities

Create products.

Store catalog.

Generate SKU.

Maintain metadata.

Search products.

Inventory lookup.

Publishes

ProductCreatedEvent

Consumes

ProductPostedEvent

---

## Order Module

Responsibilities

Create orders.

Track status.

Merchant approval.

Customer history.

Publishes

OrderCreatedEvent

OrderApprovedEvent

OrderRejectedEvent

Consumes

OrderRequestedEvent

---

## Inventory Module

Responsibilities

Reserve stock.

Release stock.

Maintain availability.

Track inventory.

---

## Automation Module

Responsibilities

Coordinate automated workflows.

Invoice generation.

Payment generation.

Notifications.

Workflow orchestration.

---

## Notification Module

Responsibilities

Notify merchants.

Notify customers.

Support multiple communication channels.

---

## Payment Module

Responsibilities

Generate payment requests.

Track payment status.

Maintain payment history.

Abstract payment providers.

---

## AI Module

Responsibilities

Image understanding.

Metadata extraction.

Customer intent.

Recommendations.

Image search.

AI provider abstraction.

---

## OCR Module

Responsibilities

Extract text.

Price recognition.

Caption enrichment.

Confidence scoring.

---

# Event Driven Communication

The architecture uses domain events.

Example

```text
Merchant posts image

↓

ProductPostedEvent

↓

Product Module

↓

ProductCreatedEvent

↓

Customer replies

↓

OrderRequestedEvent

↓

Merchant approves

↓

OrderApprovedEvent

↓

Automation Module

↓

InvoiceGeneratedEvent

↓

PaymentCreatedEvent

↓

PaymentReceivedEvent

↓

OrderCompletedEvent
```

No module should directly perform another module's responsibilities.

---

# Product Upload Flow

```mermaid
sequenceDiagram

Merchant->>Telegram: Upload Image

Telegram->>Channel Adapter: Webhook

Channel Adapter->>Product Module: ProductPostedEvent

Product Module->>OCR Module: Extract Text

OCR Module-->>Product Module: OCR Result

Product Module->>AI Module: Analyze Image

AI Module-->>Product Module: Metadata

Product Module->>Database: Save Product

Product Module-->>Automation: ProductCreatedEvent
```

---

# Customer Order Flow

```mermaid
sequenceDiagram

Customer->>Telegram: Reply to Product

Telegram->>Channel Adapter: Webhook

Channel Adapter->>Order Module: OrderRequestedEvent

Order Module->>Merchant: Approval Request

Merchant-->>Order Module: Approve

Order Module->>Automation: OrderApprovedEvent

Automation->>Inventory: Reserve Stock

Automation->>Payment: Create Payment

Automation->>Notification: Notify Customer
```

---

# Deployment View

```text
Internet

↓

Telegram

↓

Reverse Proxy

↓

Spring Boot Application

↓

Redis

↓

RabbitMQ

↓

PostgreSQL

↓

MinIO

↓

AI Providers
```

Initially all modules execute inside a single Spring Boot application.

---

# Extension Points

The architecture supports future extensions without modifying the business core.

Examples

New Messaging Channel

New AI Provider

New OCR Provider

New Payment Gateway

New Notification Provider

New Search Engine

Each extension is introduced through an abstraction layer.

---

# Architectural Decisions

| Decision | Reason |
|-----------|--------|
| Modular Monolith | Faster MVP development with clear boundaries |
| Event Driven | Loose coupling between modules |
| Channel Adapter | Future support for Telegram, WhatsApp, Instagram |
| AI Provider Abstraction | Avoid vendor lock-in |
| Payment Adapter | Support multiple payment gateways |
| OCR Abstraction | Replace OCR engine without changing business logic |
| UUID Keys | Globally unique identifiers |
| PostgreSQL | Mature relational database with JSON support |
| Redis | Caching and temporary workflow state |
| RabbitMQ | Reliable asynchronous event processing |

---

# Future Evolution

The architecture is intentionally designed so modules can be extracted into independent services.

Possible future services

- Product Service
- Order Service
- Inventory Service
- Payment Service
- Notification Service
- AI Service

No business logic changes should be required.

Only deployment changes.

---

# Risks

Potential risks include

- AI provider latency
- Telegram API changes
- OCR inaccuracies
- Large image uploads
- Inventory synchronization
- Payment gateway failures

Mitigation strategies will be documented in later architecture documents.

---

# Summary

The Textile Commerce Automation Platform adopts a Modular Monolith architecture with Event-Driven communication and a Channel Adapter abstraction.

The architecture prioritizes maintainability, extensibility, and rapid MVP delivery while establishing a foundation that can evolve into a distributed SaaS platform.

This document serves as the architectural blueprint for all subsequent module, database, API, AI, and deployment designs.