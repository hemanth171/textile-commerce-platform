# 10 - Telegram Bot Design

**Version:** 1.0

**Status:** Draft

**Author:** Architecture Team

---

# Purpose

This document defines the Telegram Bot implementation for the Textile Commerce Automation Platform (TCAP).

Telegram is the first supported communication channel for the MVP.

The Telegram Bot acts purely as a communication adapter between Telegram and the Commerce Engine.

It receives updates from Telegram, converts them into normalized business events, and sends responses back to Telegram.

The bot does **not** contain business logic.

---

# Objectives

The Telegram Bot shall:

- Receive merchant product posts
- Receive customer replies
- Detect product references
- Detect merchant approval actions
- Send customer notifications
- Send invoices
- Send payment links
- Download product images
- Upload generated documents
- Remain independent of business logic

---

# Architectural Principles

The Telegram Bot follows these principles.

- Thin Adapter
- Stateless
- Event Driven
- Channel Independent
- No Business Logic
- Easily Replaceable

The bot is responsible only for communication.

All business decisions belong to the Commerce Engine.

---

# High-Level Architecture

```mermaid
flowchart LR

TG[Telegram Group]

TG --> WEBHOOK[Telegram Webhook]

WEBHOOK --> TELEGRAM_ADAPTER[Telegram Adapter]

TELEGRAM_ADAPTER --> CHANNEL_ADAPTER[Channel Adapter]

CHANNEL_ADAPTER --> EVENT_BUS[Spring Event Bus]

EVENT_BUS --> PRODUCT_MODULE[Product Module]

EVENT_BUS --> ORDER_MODULE[Order Module]

EVENT_BUS --> AUTOMATION_MODULE[Automation Module]

EVENT_BUS --> PAYMENT_MODULE[Payment Module]

EVENT_BUS --> NOTIFICATION_MODULE[Notification Module]
```

---

# Responsibilities

The Telegram Bot is responsible for:

- Receiving Telegram updates
- Parsing incoming messages
- Downloading images
- Parsing captions
- Detecting replies
- Detecting callback queries
- Uploading media
- Sending outgoing messages
- Publishing business events

The Telegram Bot is NOT responsible for:

- Product creation
- Product validation
- Inventory updates
- AI processing
- OCR
- Payment processing
- Invoice generation
- Order approval
- Customer management

---

# Telegram Bot Setup

## Create Bot

Create the bot using:

```
@BotFather
```

Configure:

- Bot Name
- Bot Username
- Bot Token

---

## Disable Privacy Mode

Privacy Mode must be disabled.

This allows the bot to receive every message in the merchant group.

---

## Add Bot to Merchant Group

Merchant creates a Telegram Group.

Merchant adds the Bot.

Merchant grants Administrator permissions.

Required permissions:

- Read Messages
- Send Messages
- Read Media
- Delete Messages (optional)

---

# Webhook Configuration

Telegram sends updates to:

```
POST /api/v1/channel/telegram/webhook
```

Content-Type

```
application/json
```

---

# Telegram Update Types

The bot supports:

| Update Type | Supported |
|-------------|-----------|
| Message | Yes |
| Edited Message | Future |
| Callback Query | Yes |
| Inline Query | Future |
| Poll | No |
| Chat Member | Future |

---

# Supported Message Types

| Message | Supported |
|----------|-----------|
| Text | Yes |
| Photo | Yes |
| Video | Future |
| Voice | Future |
| Sticker | Ignore |
| Document | Yes |
| Contact | Future |
| Location | Future |

---

# Merchant Product Upload Flow

Merchant posts:

- Product Image
- Caption

Example:

```
Blue Soft Silk Saree

₹2,499

New Arrival
```

Telegram sends:

```json
{
  "message_id": 100,
  "chat": {
      "id": 12345
  },
  "photo": [],
  "caption": "Blue Soft Silk Saree ₹2499"
}
```

Telegram Adapter publishes:

```
ProductPostedEvent
```

---

# Customer Order Flow

Customer replies:

```
Need 2
```

Telegram includes:

```json
reply_to_message
```

Example

```text
Merchant

Blue Saree

↓

Customer Reply

Need 2
```

Telegram Adapter extracts:

- Original Message ID
- Customer
- Quantity
- Conversation

Publishes:

```
OrderRequestedEvent
```

---

# Merchant Approval Flow

Automation Module requests approval.

Telegram Bot sends:

```
Customer:

Priya

Product:

Blue Silk Saree

Quantity:

2

[Approve]

[Reject]

[Unavailable]
```

Merchant clicks:

Approve

Telegram sends:

```
Callback Query
```

Telegram Adapter publishes:

```
OrderApprovedEvent
```

---

# Callback Buttons

Supported Buttons

Approve

Reject

Unavailable

Mark Paid

Complete Order

Buttons contain:

```
Action

Order ID

Merchant ID
```

Example

```
approve:order123
```

---

# Outgoing Messages

The Telegram Bot sends:

Order Confirmation

```
Your order has been confirmed.
```

Order Rejection

```
Sorry, the item is unavailable.
```

Payment Request

```
Please complete payment.

UPI Link
```

Invoice

PDF Document

Inventory Alert

```
Only 2 pieces remaining.
```

---

# Image Download

The Telegram Adapter:

Receives

```
file_id
```

Requests

```
getFile
```

Downloads

Image

Stores

Temporary Storage

Publishes

```
MediaDownloadedEvent
```

---

# Image Upload

Generated documents:

Invoice

Quotation

Receipt

Uploaded using:

```
sendDocument
```

---

# Reply Detection

Telegram provides:

```
reply_to_message
```

Example

Merchant

```
Blue Silk Saree
```

↓

Customer

```
Need 3
```

The adapter resolves

Message ID

↓

Product ID

↓

OrderRequestedEvent

Business modules never use Telegram Message IDs.

---

# Normalized Message Model

Every Telegram message becomes:

```text
Channel

Conversation ID

Message ID

Sender ID

Sender Name

Timestamp

Message Type

Text

Attachments

Reply Reference
```

---

# Conversation Mapping

Telegram

```
Chat ID
```

↓

Internal

```
Conversation ID
```

This allows future migration to WhatsApp.

---

# User Mapping

Telegram User

↓

Customer

Merchant

↓

Merchant Account

Telegram IDs never appear inside business modules.

---

# Event Mapping

| Telegram Event | Business Event |
|----------------|----------------|
| Photo Message | ProductPostedEvent |
| Reply Message | OrderRequestedEvent |
| Callback Approve | OrderApprovedEvent |
| Callback Reject | OrderRejectedEvent |
| Callback Unavailable | ProductUnavailableEvent |

---

# Error Handling

Possible Errors

Invalid Update

Missing Image

Download Failure

Unknown Merchant

Unknown Product

Malformed Callback

Telegram Timeout

Rate Limit

---

# Retry Strategy

Transient failures

Retry

3 times

Exponential Backoff

Permanent failures

Log

Notify

Ignore duplicate updates

---

# Logging

Log

Webhook Received

Message Parsed

Image Downloaded

Callback Received

Message Sent

Event Published

Errors

Logs must include

Request ID

Merchant ID

Conversation ID

Timestamp

---

# Security

The Telegram Adapter shall:

Validate webhook source.

Protect Bot Token.

Encrypt configuration.

Validate image types.

Limit upload size.

Prevent replay attacks.

Sanitize captions.

Reject unsupported files.

---

# Performance Targets

| Operation | Target |
|------------|---------|
| Webhook Response | < 2 seconds |
| Message Parsing | < 200 ms |
| Image Download | < 3 seconds |
| Callback Handling | < 1 second |
| Message Sending | < 2 seconds |

---

# Configuration

Example

```yaml
telegram:

  bot-token: ${TELEGRAM_BOT_TOKEN}

  webhook-url: https://api.example.com/webhook

  download-directory: /tmp/images

  max-file-size: 20MB

  timeout: 30s

  retry-count: 3
```

---

# Telegram Adapter Package Structure

```text
telegram/

├── controller/

│   └── TelegramWebhookController

│

├── service/

│   ├── TelegramMessageService

│   ├── TelegramMediaService

│   ├── TelegramCallbackService

│

├── mapper/

│   ├── TelegramMessageMapper

│   ├── TelegramUserMapper

│

├── dto/

│   ├── TelegramUpdate

│   ├── TelegramMessage

│

├── config/

│   └── TelegramConfiguration

│

├── event/

│   └── TelegramEventPublisher

│

└── client/

    └── TelegramApiClient
```

---

# Future Enhancements

The architecture supports:

- Telegram Channels
- Multiple Merchant Groups
- Telegram Topics
- Multiple Bots
- Inline Search
- Rich Menus
- Scheduled Messages
- Broadcast Messages
- Telegram Business Accounts

---

# Design Decisions

| Decision | Reason |
|----------|--------|
| Thin Adapter | Keeps business logic independent |
| Event Driven | Loose coupling |
| Stateless | Horizontal scalability |
| Webhook Based | Better performance than polling |
| Reply Detection | Natural ordering experience |
| Callback Buttons | Better merchant workflow |
| Normalized Messages | Channel independence |

---

# Summary

The Telegram Bot is the first implementation of the Channel Adapter architecture.

It serves as a lightweight bridge between Telegram and the Commerce Engine by translating Telegram-specific updates into normalized business events and converting business responses back into Telegram messages.

By keeping all Telegram-specific logic isolated within the adapter, the platform remains channel-independent and can easily support additional messaging platforms such as WhatsApp, Instagram, or a Web application without modifying the core business modules.