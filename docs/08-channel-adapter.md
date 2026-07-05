# 08 - Channel Adapter Design

Version: 1.0

Status: Draft

Author: Architecture Team

---

# Purpose

This document defines the Channel Adapter architecture for the Textile Commerce Automation Platform (TCAP).

The Channel Adapter provides an abstraction layer between external communication platforms (Telegram, WhatsApp, Instagram, etc.) and the internal business modules.

The purpose of this abstraction is to ensure that business logic remains completely independent of any messaging platform.

---

# Why a Channel Adapter?

The platform initially supports Telegram.

However, future versions should support:

- WhatsApp Business
- Instagram
- Facebook Messenger
- Website Chat
- Mobile Application
- Shopify
- Marketplace Integrations

Without an adapter, business modules would become tightly coupled to Telegram APIs.

The Channel Adapter isolates platform-specific logic from the commerce engine.

---

# Architectural Principle

Business modules must never communicate directly with Telegram APIs.

Instead:

```
Telegram

↓

Telegram Adapter

↓

Channel Adapter Interface

↓

Business Events

↓

Commerce Engine
```

The business layer only understands normalized domain events.

---

# High-Level Architecture

```mermaid
flowchart LR

TG[Telegram]

WA[WhatsApp]

IG[Instagram]

WEB[Website]

TG --> TA[Telegram Adapter]

WA --> WAA[WhatsApp Adapter]

IG --> IA[Instagram Adapter]

WEB --> WEBA[Web Adapter]

TA --> CA[Channel Adapter Interface]

WAA --> CA

IA --> CA

WEBA --> CA

CA --> APP[Commerce Engine]
```

---

# Responsibilities

The Channel Adapter is responsible for:

- Receiving incoming messages
- Sending outgoing messages
- Mapping platform-specific payloads
- Downloading media
- Uploading media
- Normalizing users
- Normalizing conversations
- Publishing business events
- Handling message acknowledgements

The Channel Adapter is NOT responsible for:

- Order Processing
- Inventory
- AI
- Payments
- Product Management
- Notifications
- Business Rules

---

# Supported Operations

Every adapter must implement the same operations.

## Receive Message

Input

Platform Message

Output

Normalized Message

---

## Send Message

Input

Normalized Outgoing Message

Output

Platform Message ID

---

## Download Media

Input

Media Identifier

Output

Image/File

---

## Upload Media

Input

Image/File

Output

Platform Media Identifier

---

## Get User

Input

Platform User ID

Output

Normalized Customer

---

## Get Conversation

Input

Conversation ID

Output

Normalized Conversation

---

## Reply to Message

Input

Original Message

Reply

Output

Platform Reply

---

## Send Buttons

Input

Button Definition

Output

Platform Buttons

---

# Channel Adapter Interface

Every communication platform must implement this interface.

```java
ChannelAdapter

receiveMessage()

sendMessage()

downloadMedia()

uploadMedia()

reply()

getUser()

getConversation()

acknowledge()

supportsFeature()
```

Future adapters simply implement this contract.

---

# Telegram Adapter

Responsibilities

- Telegram Webhook
- Message Parsing
- Image Download
- Reply Detection
- Callback Button Handling
- Message Sending

Telegram-specific code exists only inside this adapter.

---

# WhatsApp Adapter

Future implementation.

Responsibilities

- WhatsApp Webhook
- Media Download
- Interactive Messages
- Template Messages
- Status Updates

No business logic.

---

# Instagram Adapter

Future implementation.

Responsibilities

- Instagram Webhooks
- Story Replies
- Direct Messages
- Image Retrieval

---

# Web Adapter

Future implementation.

Responsibilities

- REST API
- WebSocket
- Browser Sessions

---

# Incoming Message Flow

```mermaid
sequenceDiagram

Telegram->>Telegram Adapter: Incoming Update

Telegram Adapter->>Channel Adapter: Normalize Message

Channel Adapter->>Commerce Engine: Publish Business Event
```

---

# Outgoing Message Flow

```mermaid
sequenceDiagram

Commerce Engine->>Channel Adapter: Send Notification

Channel Adapter->>Telegram Adapter: Convert Format

Telegram Adapter->>Telegram: Deliver Message
```

---

# Message Normalization

Every platform provides different message formats.

The adapter converts them into one internal model.

Example

Telegram

```
photo

caption

chat_id

message_id
```

WhatsApp

```
media

text

phone_number

message_id
```

Internal Model

```
Message

Conversation

Sender

Attachments

Reply Reference

Timestamp
```

Business modules never see Telegram-specific fields.

---

# Normalized Message Model

Every incoming message contains:

- Channel
- Conversation ID
- Message ID
- Sender ID
- Sender Name
- Timestamp
- Message Type
- Text
- Attachments
- Reply Message ID
- Metadata

---

# Supported Message Types

Text

Image

Video

Document

Voice

Sticker

Location

Contact

System

---

# Media Handling

Responsibilities

- Download media
- Store temporarily
- Verify integrity
- Pass to Product Module

Media should never be stored permanently inside the adapter.

---

# Reply Detection

Customer orders are created by replying to product messages.

Example

Merchant

```
Blue Silk Saree

₹2500
```

Customer replies

```
Need 2
```

Telegram provides

reply_to_message_id

The adapter converts this into

```
ProductReference
```

The Order Module does not know about Telegram message IDs.

---

# Merchant Actions

Merchant actions include:

Approve

Reject

Unavailable

These actions arrive as callback events.

The adapter converts them into

OrderApprovedEvent

OrderRejectedEvent

ProductUnavailableEvent

---

# Business Events Published

The Channel Adapter publishes:

ProductPostedEvent

OrderRequestedEvent

CustomerMessageReceivedEvent

MerchantActionEvent

MediaUploadedEvent

No business processing occurs here.

---

# Error Handling

Common failures

- Invalid Message
- Missing Media
- Download Failure
- Unknown User
- Unsupported Message Type

The adapter logs errors and publishes failure events where appropriate.

---

# Security

The adapter shall:

- Validate webhook signatures
- Authenticate platform requests
- Prevent replay attacks
- Sanitize user input
- Validate file types

---

# Performance Requirements

Average message processing

< 500 ms

Image download

< 3 seconds

Webhook acknowledgement

< 2 seconds

Large processing tasks should be asynchronous.

---

# Feature Matrix

| Feature | Telegram | WhatsApp | Instagram | Website |
|----------|-----------|-----------|------------|----------|
| Text | Yes | Yes | Yes | Yes |
| Images | Yes | Yes | Yes | Yes |
| Reply Detection | Yes | Yes | Yes | Yes |
| Buttons | Yes | Yes | Partial | Yes |
| Documents | Yes | Yes | Limited | Yes |
| Voice | Yes | Yes | Limited | Yes |

---

# Extension Strategy

Adding a new communication platform requires:

1. Create new Adapter.
2. Implement Channel Adapter interface.
3. Register adapter.
4. Configure credentials.

No changes are required in:

- Product Module
- Order Module
- Inventory Module
- Payment Module
- AI Module
- Automation Module

---

# Design Principles

The Channel Adapter must:

- Be stateless
- Be lightweight
- Be easily replaceable
- Avoid business logic
- Normalize all platform data
- Publish business events
- Support future messaging platforms

---

# Future Enhancements

The architecture supports future features including:

- Multi-channel merchants
- Simultaneous Telegram + WhatsApp support
- Automatic channel failover
- Customer channel preference
- Omnichannel conversation history
- Unified inbox

---

# Summary

The Channel Adapter isolates all communication platform concerns from the core commerce engine.

By enforcing a common interface and normalized message model, the platform remains independent of Telegram and can easily support additional messaging platforms without modifying business modules.

This design enables long-term scalability while keeping the MVP implementation simple and focused.