# 05 - Database Design

Version: 1.0

Status: Draft

Author: Architecture Team

---

# Purpose

This document defines the logical and physical database design for the Textile Commerce Automation Platform (TCAP).

The database is designed to support a Modular Monolith architecture while remaining suitable for future migration to distributed services.

The design is channel-independent and business-centric.

---

# Design Principles

The database follows the following principles.

- Normalize transactional data.
- Denormalize only when necessary.
- Use UUIDs as primary keys.
- Store AI metadata as JSON.
- Soft delete instead of hard delete.
- Maintain complete audit history.
- Avoid channel-specific tables.
- Support future multi-channel commerce.

---

# Database Technology

Relational Database

PostgreSQL 16+

Reasons

- ACID transactions
- JSONB support
- Full Text Search
- pgvector support
- Mature ecosystem
- Excellent Spring Boot integration

---

# Naming Convention

Tables

snake_case

Columns

snake_case

Primary Keys

id UUID

Foreign Keys

<entity>_id

Timestamps

created_at

updated_at

deleted_at

Status

status

---

# Common Columns

Every table contains

id

created_at

updated_at

status

created_by

updated_by

deleted_at

version

Version supports optimistic locking.

---

# Database Modules

The database is divided into logical modules.

Merchant

Customer

Channel

Product

Inventory

Order

Payment

Notification

Conversation

Audit

---

# Entity Relationship Overview

```text
Merchant

│

├── Products

│      │

│      ├── Images

│      ├── Inventory

│      └── Metadata(JSON)

│

├── Customers

│

├── Orders

│      │

│      ├── Order Items

│      ├── Invoice

│      └── Payment

│

└── Conversations

       │

       └── Messages
```

---

# Merchant

Purpose

Stores merchant information.

Columns

id

business_name

owner_name

phone

email

status

settings_json

created_at

updated_at

Indexes

phone

email

---

# Customer

Purpose

Stores buyers.

Columns

id

name

phone

email

preferred_channel

status

created_at

updated_at

Indexes

phone

---

# Channel

Purpose

Represents communication platforms.

Example

Telegram

WhatsApp

Instagram

Website

Columns

id

name

type

status

---

# Conversation

Purpose

Represents a customer conversation.

Columns

id

merchant_id

customer_id

channel_id

external_conversation_id

status

created_at

Indexes

merchant_id

customer_id

---

# Message

Purpose

Stores channel messages.

Columns

id

conversation_id

external_message_id

reply_to_message_id

message_type

content

media_url

received_at

status

Indexes

external_message_id

reply_to_message_id

conversation_id

---

# Product

Purpose

Represents merchant products.

Columns

id

merchant_id

sku

title

description

price

currency

inventory_quantity

metadata_json

primary_image

status

created_at

Indexes

merchant_id

sku

price

GIN(metadata_json)

---

# Product Image

Columns

id

product_id

image_url

display_order

thumbnail_url

created_at

---

# Inventory

Columns

id

product_id

available_quantity

reserved_quantity

sold_quantity

status

updated_at

Business Rule

Available Quantity >= Reserved Quantity

---

# Order

Columns

id

merchant_id

customer_id

order_number

total_amount

status

payment_status

created_at

approved_at

completed_at

Indexes

merchant_id

customer_id

order_number

status

---

# Order Item

Columns

id

order_id

product_id

quantity

unit_price

discount

subtotal

Indexes

order_id

product_id

---

# Invoice

Columns

id

order_id

invoice_number

subtotal

tax

total

pdf_url

status

created_at

Indexes

invoice_number

---

# Payment

Columns

id

order_id

invoice_id

provider

provider_reference

amount

payment_status

paid_at

created_at

Indexes

provider_reference

payment_status

---

# Notification

Columns

id

recipient_id

recipient_type

channel

template

payload_json

status

sent_at

Indexes

recipient_id

status

---

# Audit Log

Purpose

Stores immutable business history.

Columns

id

entity_name

entity_id

action

performed_by

old_value_json

new_value_json

created_at

Indexes

entity_name

entity_id

---

# Metadata JSON

Products contain AI generated metadata.

Example

{
  "fabric":"Soft Silk",
  "colour":"Blue",
  "pattern":"Temple Border",
  "border":"Golden",
  "occasion":"Wedding",
  "confidence":0.97,
  "keywords":[
      "silk",
      "blue",
      "festival"
  ]
}

Advantages

No schema migration required.

Supports future AI improvements.

Supports flexible search.

---

# Soft Delete

Records are never physically deleted.

deleted_at

NULL = Active

Timestamp = Deleted

Benefits

Audit

Recovery

Compliance

---

# Optimistic Locking

Every table contains

version

Used by JPA @Version.

Prevents concurrent updates.

---

# Index Strategy

Primary Keys

UUID

Unique

SKU

Invoice Number

Order Number

Foreign Keys

merchant_id

customer_id

product_id

Search

metadata_json

Full Text

title

description

---

# Transaction Boundaries

Single Transaction

Create Product

Approve Order

Reserve Inventory

Create Invoice

Create Payment

Asynchronous

Notifications

AI Processing

Image Processing

Analytics

---

# Future Tables

Warehouse

Shipment

Courier

Return

Exchange

GST

Recommendation

Wishlist

Shopping Cart

Loyalty

Analytics

No schema changes required for current MVP.

---

# Database Growth

Estimated

Products

100,000+

Orders

1,000,000+

Messages

10,000,000+

Images

1,000,000+

Audit Records

Unlimited

The schema should support partitioning in future.

---

# Backup Strategy

Daily Full Backup

Hourly WAL Archive

Point-in-Time Recovery

Retention

30 Days

---

# Summary

The database is designed around business concepts rather than messaging platforms.

It supports modular architecture, AI enrichment, future channel expansion, and migration toward distributed services while maintaining transactional consistency for commerce operations.