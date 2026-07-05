# TCAP Implementation Tasks

## Overview

This document breaks the implementation of the Textile Commerce Automation Platform (TCAP) into small, incremental tasks.

Guidelines:

- Complete one task at a time.
- Ensure the project builds successfully after each task.
- Write or update tests for every completed task.
- Update documentation when architecture or behavior changes.
- Commit each completed task with a meaningful Git commit message.

---

# Phase 1 – Foundation

## Project Setup

- [ ] T001 - Create Maven project using Spring Boot 3.x and Java 21
- [ ] T002 - Configure parent POM and dependency management
- [ ] T003 - Configure Maven plugins (Compiler, Surefire, Failsafe, JaCoCo)
- [ ] T004 - Create root package structure
- [ ] T005 - Create module package skeletons
- [ ] T006 - Add Lombok, MapStruct, Validation dependencies

## Configuration

- [ ] T010 - Configure `application.yml`
- [ ] T011 - Configure `application-dev.yml`
- [ ] T012 - Configure `application-test.yml`
- [ ] T013 - Configure `application-prod.yml`
- [ ] T014 - Implement configuration properties classes

## Database

- [ ] T020 - Configure PostgreSQL datasource
- [ ] T021 - Configure Flyway
- [ ] T022 - Create initial Flyway migration
- [ ] T023 - Verify Flyway execution
- [ ] T024 - Configure Hibernate settings

## Redis

- [ ] T030 - Configure Redis connection
- [ ] T031 - Create Redis configuration
- [ ] T032 - Add Redis health check

## Logging

- [ ] T040 - Configure Logback
- [ ] T041 - Add Correlation ID filter
- [ ] T042 - Configure request logging
- [ ] T043 - Configure global exception logging

## Security

- [ ] T050 - Configure Spring Security
- [ ] T051 - Add JWT placeholder
- [ ] T052 - Configure security filters

## Shared Module

- [ ] T060 - Create BaseEntity
- [ ] T061 - Create AuditableEntity
- [ ] T062 - Create ApiResponse
- [ ] T063 - Create Constants
- [ ] T064 - Create common utility classes

## Event Infrastructure

- [ ] T070 - Create DomainEvent interface
- [ ] T071 - Create BaseEvent
- [ ] T072 - Create EventPublisher
- [ ] T073 - Configure Spring Application Events

## Docker

- [ ] T080 - Create Dockerfile
- [ ] T081 - Create docker-compose.yml
- [ ] T082 - Configure PostgreSQL container
- [ ] T083 - Configure Redis container
- [ ] T084 - Configure MinIO container

## Testing

- [ ] T090 - Configure JUnit 5
- [ ] T091 - Configure Mockito
- [ ] T092 - Configure Testcontainers
- [ ] T093 - Create sample integration test

---

# Phase 2 – Domain Model

## Merchant

- [ ] T100 - Create Merchant entity
- [ ] T101 - Create Merchant repository
- [ ] T102 - Create Merchant service
- [ ] T103 - Create Merchant DTOs
- [ ] T104 - Create Merchant mapper

## Customer

- [ ] T110 - Create Customer entity
- [ ] T111 - Create Customer repository
- [ ] T112 - Create Customer service
- [ ] T113 - Create Customer DTOs
- [ ] T114 - Create Customer mapper

## Product

- [ ] T120 - Create Product entity
- [ ] T121 - Create ProductImage entity
- [ ] T122 - Create AIMetadata entity
- [ ] T123 - Create Product repository
- [ ] T124 - Create Product service
- [ ] T125 - Create Product mapper

## Inventory

- [ ] T130 - Create Inventory entity
- [ ] T131 - Create Inventory repository
- [ ] T132 - Create Inventory service

## Order

- [ ] T140 - Create Order entity
- [ ] T141 - Create OrderItem entity
- [ ] T142 - Create Order repository
- [ ] T143 - Create Order service
- [ ] T144 - Create Order mapper

## Payment

- [ ] T150 - Create Payment entity
- [ ] T151 - Create Payment repository
- [ ] T152 - Create Payment service

## Invoice

- [ ] T160 - Create Invoice entity
- [ ] T161 - Create Invoice repository
- [ ] T162 - Create Invoice service

## Notification

- [ ] T170 - Create Notification entity
- [ ] T171 - Create Notification repository
- [ ] T172 - Create Notification service

## Audit

- [ ] T180 - Create AuditLog entity
- [ ] T181 - Create Audit repository

---

# Phase 3 – REST APIs

## Merchant APIs

- [ ] T200 - Merchant controller
- [ ] T201 - Merchant CRUD endpoints

## Customer APIs

- [ ] T210 - Customer controller
- [ ] T211 - Customer CRUD endpoints

## Product APIs

- [ ] T220 - Product controller
- [ ] T221 - Product CRUD endpoints
- [ ] T222 - Product search endpoint

## Inventory APIs

- [ ] T230 - Inventory controller

## Order APIs

- [ ] T240 - Order controller
- [ ] T241 - Order approval endpoint
- [ ] T242 - Order rejection endpoint

## Payment APIs

- [ ] T250 - Payment controller

## Invoice APIs

- [ ] T260 - Invoice controller

## Notification APIs

- [ ] T270 - Notification controller

## API Infrastructure

- [ ] T280 - Configure Swagger/OpenAPI
- [ ] T281 - Add global validation
- [ ] T282 - Add pagination support
- [ ] T283 - Standardize API responses

---

# Phase 4 – Integration & MVP

## Telegram

- [ ] T300 - Create Telegram Bot configuration
- [ ] T301 - Implement webhook endpoint
- [ ] T302 - Parse incoming updates
- [ ] T303 - Download product images
- [ ] T304 - Detect replied messages
- [ ] T305 - Send outbound messages

## OCR

- [ ] T310 - Create OCR provider interface
- [ ] T311 - Implement default OCR provider
- [ ] T312 - Persist OCR results

## AI

- [ ] T320 - Create AI provider interface
- [ ] T321 - Implement default AI provider
- [ ] T322 - Fabric detection
- [ ] T323 - Colour detection
- [ ] T324 - Generate product title
- [ ] T325 - Generate product description

## Product Processing

- [ ] T330 - Generate SKU
- [ ] T331 - Persist AI metadata
- [ ] T332 - Persist product images
- [ ] T333 - Detect duplicate images

## Events

- [ ] T340 - Publish ProductCreatedEvent
- [ ] T341 - Publish OrderCreatedEvent
- [ ] T342 - Publish OrderApprovedEvent
- [ ] T343 - Publish PaymentReceivedEvent

## Automation

- [ ] T350 - Reserve inventory
- [ ] T351 - Generate invoice
- [ ] T352 - Generate payment request
- [ ] T353 - Complete order workflow

## Payments

- [ ] T360 - Payment provider abstraction
- [ ] T361 - Mock payment provider
- [ ] T362 - Handle payment callback

## Notifications

- [ ] T370 - Notification templates
- [ ] T371 - Telegram notifications

## End-to-End

- [ ] T380 - Merchant upload flow
- [ ] T381 - Customer order flow
- [ ] T382 - Merchant approval flow
- [ ] T383 - Payment flow
- [ ] T384 - Order completion flow

---

# Production Readiness

## Observability

- [ ] T400 - Configure Micrometer metrics
- [ ] T401 - Expose Prometheus endpoint
- [ ] T402 - Add custom business metrics

## Performance

- [ ] T410 - Review database indexes
- [ ] T411 - Optimize queries
- [ ] T412 - Add caching where appropriate

## Security

- [ ] T420 - Replace JWT placeholder
- [ ] T421 - Harden security configuration
- [ ] T422 - Validate Telegram signatures

## CI/CD

- [ ] T430 - GitHub Actions pipeline
- [ ] T431 - Build Docker image
- [ ] T432 - Run automated tests

## Documentation

- [ ] T440 - Update architecture docs
- [ ] T441 - Update API docs
- [ ] T442 - Update README

---

# Completion Checklist

Before marking a task complete:

- [ ] Code builds successfully
- [ ] Tests pass
- [ ] Documentation updated (if needed)
- [ ] No compiler warnings
- [ ] Module boundaries preserved
- [ ] Public APIs documented
- [ ] Git commit created