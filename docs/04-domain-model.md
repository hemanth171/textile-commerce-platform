# 04 - Domain Model

Version: 1.0

Status: Draft

Author: Architecture Team

---

# Purpose

This document defines the business domain model for the Textile Commerce Automation Platform (TCAP).

The purpose of the domain model is to establish a common business language shared by developers, architects, QA engineers, product owners, and future AI assistants.

This document is independent of any database technology or programming language.

---

# Domain Overview

The platform automates the selling of textile products through messaging platforms.

The business domain revolves around six primary concepts:

- Merchant
- Product
- Customer
- Order
- Inventory
- Payment

Supporting concepts include messaging, notifications, invoices, AI metadata, and audit history.

---

# Bounded Contexts

The system is divided into the following business domains.

```text
Merchant Management

Product Catalog

Inventory

Order Management

Payment

Notification

Messaging

AI Processing

Administration
```

Each bounded context owns its business rules.

---

# Ubiquitous Language

The following terminology shall be used consistently throughout the project.

| Business Term | Description |
|---------------|-------------|
| Merchant | Textile seller |
| Customer | Buyer |
| Product | Saree, Churidhar, Dress Material etc. |
| SKU | Merchant product identifier |
| Catalog | Collection of merchant products |
| Inventory | Available stock |
| Order | Customer purchase request |
| Invoice | Billing document |
| Payment | Money received |
| Conversation | Collection of messages |
| Message | Single communication |
| Channel | Telegram, WhatsApp etc. |
| AI Metadata | AI extracted product information |

---

# Core Domain

The core business value lies in

Product Selling

↓

Customer Ordering

↓

Merchant Approval

↓

Commerce Automation

Everything else supports this workflow.

---

# Domain Aggregates

The following aggregates define business consistency boundaries.

Merchant

Product

Order

Inventory

Payment

Conversation

Notification

Each aggregate manages its own consistency.

---

# Merchant Aggregate

## Purpose

Represents a textile merchant.

A merchant owns products, inventory, and customer relationships.

---

### Attributes

Merchant ID

Business Name

Owner Name

Phone

Email

Status

Created Date

---

### Responsibilities

Publish products.

Approve orders.

Reject orders.

Manage inventory.

Receive notifications.

Configure business settings.

---

### Relationships

Merchant owns Products.

Merchant owns Inventory.

Merchant receives Orders.

Merchant receives Payments.

Merchant owns Telegram Groups.

---

# Product Aggregate

## Purpose

Represents a textile product.

---

### Attributes

Product ID

SKU

Merchant

Price

Status

Primary Image

Metadata

Inventory

Created Date

---

### AI Metadata

The product may contain

Fabric

Colour

Pattern

Category

Border

Sleeve

Neck

Occasion

Brand

Collection

Tags

Confidence Score

---

### Responsibilities

Maintain product details.

Maintain images.

Support searching.

Track availability.

Support AI enrichment.

---

### Relationships

Belongs to one Merchant.

Referenced by Orders.

References Inventory.

Contains Images.

Contains Metadata.

---

# Product Image

Represents one product image.

Attributes

Image ID

URL

Display Order

Thumbnail

Created Date

A product may contain multiple images.

---

# Customer Aggregate

## Purpose

Represents a buyer.

---

### Attributes

Customer ID

Name

Phone

Preferred Channel

Status

Created Date

---

### Responsibilities

Place orders.

Receive notifications.

Maintain purchase history.

Maintain payment history.

---

### Relationships

Customer places Orders.

Customer receives Notifications.

Customer participates in Conversations.

---

# Order Aggregate

## Purpose

Represents a customer purchase.

---

### Attributes

Order Number

Customer

Merchant

Status

Total Amount

Created Date

Approved Date

Completed Date

---

### Order Items

Each order contains one or more Order Items.

Each Order Item references exactly one Product.

---

### Responsibilities

Track order lifecycle.

Track approvals.

Track payments.

Track invoice.

Maintain audit history.

---

### Order Status

Pending

↓

Approved

↓

Payment Pending

↓

Paid

↓

Completed

Possible alternative states

Rejected

Cancelled

Unavailable

---

### Relationships

Belongs to Customer.

Belongs to Merchant.

Contains Order Items.

References Invoice.

References Payment.

---

# Inventory Aggregate

## Purpose

Represents available stock.

---

### Attributes

Inventory ID

Product

Available Quantity

Reserved Quantity

Status

Updated Date

---

### Responsibilities

Reserve stock.

Release stock.

Track availability.

Prevent negative inventory.

---

### Business Rules

Inventory cannot become negative.

Reserved inventory cannot exceed available inventory.

Inventory changes must be auditable.

---

# Invoice Aggregate

## Purpose

Represents customer billing.

---

### Attributes

Invoice Number

Merchant

Customer

Order

Amount

Tax

Created Date

Status

---

### Responsibilities

Generate invoice.

Track invoice lifecycle.

Support PDF generation.

---

# Payment Aggregate

## Purpose

Represents customer payment.

---

### Attributes

Payment ID

Order

Invoice

Provider

Amount

Status

Reference Number

Created Date

---

### Responsibilities

Track payment.

Generate payment link.

Support refunds.

Maintain audit history.

---

### Payment Status

Pending

↓

Paid

↓

Failed

↓

Refunded

---

# Conversation Aggregate

## Purpose

Represents a business conversation.

---

### Attributes

Conversation ID

Merchant

Customer

Channel

Started Date

Status

---

### Responsibilities

Track messages.

Support customer history.

Support AI.

Support audit.

---

# Message Entity

Represents one message.

---

### Attributes

Message ID

Channel Message ID

Reply To Message

Sender

Message Type

Timestamp

Content

Media

---

### Message Types

Text

Image

Voice

Video

Document

Sticker

System

---

### Relationships

Belongs to Conversation.

May reference another Message.

May reference a Product.

May reference an Order.

---

# Notification Aggregate

Represents outgoing communication.

---

### Attributes

Notification ID

Recipient

Channel

Template

Status

Created Date

---

### Responsibilities

Notify merchants.

Notify customers.

Retry failed notifications.

Track delivery.

---

# AI Metadata Value Object

AI metadata is immutable.

Contains

Fabric

Colour

Pattern

Category

Border

Sleeve

Occasion

Confidence Score

Keywords

Embedding Reference

---

# OCR Result Value Object

Represents extracted text.

Contains

Detected Text

Price

Confidence

Language

Bounding Boxes

Processing Time

---

# Product Lifecycle

Draft

↓

Published

↓

Available

↓

Reserved

↓

Sold

↓

Archived

---

# Order Lifecycle

Pending

↓

Approved

↓

Invoice Generated

↓

Payment Pending

↓

Paid

↓

Completed

---

# Inventory Lifecycle

Available

↓

Reserved

↓

Released

↓

Available

or

↓

Sold

---

# Payment Lifecycle

Created

↓

Pending

↓

Paid

↓

Completed

or

↓

Failed

---

# Aggregate Relationships

```text
Merchant

│

├── Products

│       │

│       ├── Images

│       ├── Metadata

│       └── Inventory

│

├── Customers

│

├── Orders

│       │

│       ├── Order Items

│       ├── Invoice

│       └── Payment

│

└── Conversations

        │

        ├── Messages

        └── Notifications
```

---

# Domain Events

Major domain events include

ProductPosted

ProductCreated

InventoryUpdated

OrderRequested

OrderApproved

OrderRejected

InvoiceGenerated

PaymentCreated

PaymentReceived

NotificationSent

OrderCompleted

These events are described in the Event Driven Design document.

---

# Domain Rules

A Product belongs to one Merchant.

A Customer may place multiple Orders.

An Order contains one or more Order Items.

Each Order Item references one Product.

Inventory belongs to one Product.

Each Invoice belongs to one Order.

Each Payment belongs to one Invoice.

A Conversation contains many Messages.

Messages may reference Products.

Messages may reference Orders.

Merchant approval is mandatory before order confirmation.

---

# Future Domain Extensions

The following domains are intentionally excluded from the MVP but supported by the architecture.

Warehouse

Courier

Returns

Exchanges

GST

Accounting

CRM

Marketplace

Recommendation Engine

Loyalty Program

Analytics

---

# Summary

The Domain Model defines the business language and relationships that drive the Textile Commerce Automation Platform.

It separates business concepts from technical implementation and provides the foundation for database design, event-driven communication, API contracts, and future microservice extraction.

All subsequent architecture documents shall reference the domain concepts defined in this document.