# Phase 1 – Foundation & Project Setup

## Objective

You are a Senior Staff Software Engineer responsible for building the **Textile Commerce Automation Platform (TCAP)**.

This phase focuses only on establishing the technical foundation.

Do **NOT** implement any business features yet.

The goal is to produce a clean, production-quality Spring Boot project that future phases can build upon.

---

# Project Overview

TCAP is an AI-powered commerce automation platform for textile merchants.

Merchants post product images in Telegram.

Customers reply to those images to place orders.

The platform automates:

- Product catalog creation
- AI metadata extraction
- Order management
- Inventory
- Invoice generation
- Payment requests
- Notifications

Architecture:

- Modular Monolith
- Event Driven
- Spring Boot 3.x
- Java 21
- PostgreSQL
- Redis
- Docker
- Maven

---

# Read These Documents First

Before writing any code, read and understand:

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

# Phase Goal

Build the complete technical foundation.

At the end of this phase the application must compile and run successfully.

No Telegram integration.

No AI.

No OCR.

No Payments.

No Business Logic.

---

# Technology Stack

Java 21

Spring Boot 3.x

Spring Web

Spring Data JPA

Spring Validation

Spring Security

Spring Boot Actuator

PostgreSQL

Redis

Flyway

MapStruct

Lombok

Maven

Docker

JUnit 5

Mockito

Testcontainers

---

# Project Structure

Create the following package structure.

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

config/
```

Each module must contain

```text
controller/

service/

repository/

domain/

dto/

mapper/

event/

exception/

config/
```

Even if empty.

---

# Infrastructure

Configure

Spring Boot

PostgreSQL

Flyway

Redis

Spring Events

Actuator

Logging

Configuration Properties

Validation

---

# Database

Configure PostgreSQL.

Use Flyway migrations.

Create migration folder.

Do not create business tables yet.

Only Flyway metadata.

---

# Security

Configure Spring Security.

JWT placeholder implementation.

Authentication endpoints may return dummy responses.

Security configuration must be modular.

---

# Logging

Configure

SLF4J

Logback

Correlation ID Filter

Request Logging

Global Exception Logging

---

# Configuration

Support

application.yml

application-dev.yml

application-test.yml

application-prod.yml

Externalize all secrets.

---

# Docker

Create

Dockerfile

docker-compose.yml

Services

Application

PostgreSQL

Redis

MinIO

---

# Health Monitoring

Enable

Spring Boot Actuator

Expose

```
/actuator/health

/actuator/info

/actuator/prometheus
```

---

# Exception Handling

Create

GlobalExceptionHandler

BaseBusinessException

ValidationException

ResourceNotFoundException

ErrorResponse

---

# Shared Module

Implement

BaseEntity

AuditableEntity

ApiResponse

Constants

Enums

Utility Classes

Date Utilities

Validation Utilities

---

# Event Infrastructure

Create

DomainEvent interface

BaseEvent

EventPublisher

Spring Event configuration

No business events yet.

---

# Testing

Configure

JUnit

Mockito

Testcontainers

Create one sample integration test.

---

# Code Quality

Use

Constructor Injection

No Field Injection

SOLID Principles

Clean Code

No Static Utility Abuse

Meaningful Package Names

Immutable DTOs where possible

---

# Maven

Configure plugins

Compiler

Surefire

Failsafe

JaCoCo

Spotless

Checkstyle (optional)

---

# README

Generate

Project overview

How to run

Docker commands

Profiles

Architecture summary

---

# Deliverables

At the end of Phase 1 the project shall contain

Complete Maven project

Working Spring Boot application

Docker support

Flyway

Redis

PostgreSQL

Logging

Health checks

Exception handling

Configuration

Module skeleton

Shared module

Security skeleton

Event infrastructure

Unit test example

README

---

# Acceptance Criteria

The following commands must succeed.

```bash
mvn clean install
```

```bash
docker compose up
```

Application starts successfully.

Database connects successfully.

Flyway migration executes.

Health endpoint returns UP.

Redis connects.

Docker builds successfully.

No compilation warnings.

No failing tests.

---

# Do NOT Build

Do not implement

Telegram

Orders

Products

AI

OCR

Payments

Inventory

Notifications

Business Rules

Those belong to later phases.

---

# Coding Standards

Use Java 21 features where appropriate.

Prefer records for immutable DTOs.

Use constructor injection.

Use package-private visibility where possible.

Write meaningful JavaDoc for public APIs.

Avoid premature optimization.

Keep modules independent.

Follow Domain-Driven Design principles.

---

# Expected Outcome

By the end of this phase, TCAP should be a production-quality technical foundation ready for feature implementation in subsequent phases.