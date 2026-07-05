# CLAUDE.md

## Purpose

This document provides implementation guidance for Claude Code while developing the Textile Commerce Automation Platform (TCAP).

This project is intentionally designed as a **Modular Monolith** with strict architectural boundaries.

Your primary responsibility is to preserve the architecture while implementing features.

Never sacrifice architecture for convenience.

---

# Read These Documents First

Before implementing any feature, read:

docs/

01-product-vision.md

02-business-requirements.md

03-system-architecture.md

04-domain-model.md

05-database-design.md

06-event-driven-design.md

07-module-design.md

08-channel-adapter.md

09-ai-design.md

10-telegram-bot-design.md

11-order-workflow.md

12-api-specification.md

13-security.md

14-deployment.md

15-roadmap.md

---

# Architecture

Architecture Style

Modular Monolith

Patterns

- Domain Driven Design
- Event Driven Architecture
- Clean Architecture
- SOLID Principles

---

# Technology Stack

Java 21

Spring Boot 3.x

Spring Data JPA

Spring Security

PostgreSQL

Redis

Flyway

MapStruct

Lombok

Docker

JUnit 5

Mockito

Testcontainers

---

# Module Boundaries

Modules

Shared

Channel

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

Security

Admin

Each module owns:

- Controller
- Service
- Repository
- Domain
- DTO
- Mapper
- Events
- Configuration

No module may directly access another module's repository.

Communication must occur through:

- Service Interfaces
- Domain Events

---

# Channel Adapter Rule

Telegram is only a communication channel.

Never place business logic inside Telegram handlers.

Allowed:

Telegram Update

↓

Channel Adapter

↓

Business Event

Not Allowed:

Telegram Update

↓

Business Logic

↓

Database

---

# Business Logic

Business rules belong only in services.

Controllers should remain thin.

Repositories should never contain business logic.

---

# Events

Use Spring Application Events.

Events should describe something that already happened.

Examples

ProductCreatedEvent

OrderCreatedEvent

PaymentReceivedEvent

Do not use events as commands.

---

# AI

The AI module must expose interfaces only.

Business modules must never depend on a specific AI provider.

Support future providers.

OpenAI

Gemini

Claude

Ollama

Azure OpenAI

---

# OCR

OCR is a provider.

Treat it exactly like AI.

Never hardcode Tesseract.

---

# Payments

Never couple the Order module to a payment gateway.

Order

↓

Payment Service

↓

Provider Adapter

---

# Database

Every entity extends AuditableEntity.

Use UUID primary keys.

Use optimistic locking.

Never use cascade delete without justification.

---

# DTO Rules

Never expose entities directly.

Use immutable DTOs.

Prefer Java Records.

---

# Mapping

Always use MapStruct.

Avoid manual mapping.

---

# Logging

Always include:

Correlation ID

User ID (if available)

Merchant ID (if available)

Never log:

Passwords

JWT

API Keys

Tokens

Payment secrets

---

# Security

External secrets belong in configuration.

Never hardcode credentials.

Never commit secrets.

---

# Code Style

Constructor Injection

Meaningful class names

No field injection

Small methods

Small classes

High cohesion

Low coupling

Package-private visibility where possible

---

# Testing

Every new feature requires:

Unit Tests

Integration Tests

Repository Tests (if applicable)

Validation Tests

---

# Documentation

Whenever architecture changes:

Update documentation.

Never leave documentation outdated.

---

# When Unsure

Prefer architecture over convenience.

Prefer readability over cleverness.

Prefer explicitness over magic.

Keep modules independent.

Keep the design clean.

Think like a Staff Engineer, not a code generator.