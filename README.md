# Textile Commerce Automation Platform (TCAP)

> AI-powered commerce automation platform for textile merchants.

---

# Vision

The Textile Commerce Automation Platform (TCAP) transforms Telegram (and later WhatsApp, Instagram, and other messaging platforms) into a complete commerce system for small and medium textile merchants.

Instead of manually maintaining catalogs, responding to customer messages, creating invoices, tracking inventory, and requesting payments, TCAP automates the entire workflow using AI and event-driven architecture.

The long-term goal is to provide merchants with a digital commerce assistant that requires minimal manual effort while remaining affordable and easy to use.

---

# Problem Statement

Many textile merchants today conduct business entirely through messaging applications.

A typical workflow looks like this:

1. Merchant uploads saree photos to a Telegram group.
2. Customers browse the images.
3. Customers reply to an image to place an order.
4. Merchant manually checks inventory.
5. Merchant manually calculates price.
6. Merchant manually creates invoices.
7. Merchant manually requests payment.
8. Merchant manually tracks orders.

As the business grows, this process becomes:

- Time-consuming
- Error-prone
- Difficult to scale
- Hard to track
- Dependent on manual work

TCAP automates these repetitive tasks.

---

# Solution

The platform automatically performs the following:

- Detect new product posts
- Download product images
- Extract printed text using OCR
- Analyze products using AI
- Generate SKUs
- Build a searchable product catalog
- Detect customer replies
- Create customer orders
- Request merchant approval
- Reserve inventory
- Generate invoices
- Generate payment requests
- Track payment status
- Notify customers
- Maintain complete audit history

---

# MVP Workflow

```text
Merchant uploads product

↓

Telegram Bot receives message

↓

OCR extracts text

↓

AI identifies metadata

↓

Product created automatically

↓

Customer replies to product

↓

Order created

↓

Merchant approves

↓

Inventory reserved

↓

Invoice generated

↓

Payment link generated

↓

Customer pays

↓

Order completed

↓

Customer notified
```

---

# Architecture

The project uses a **Modular Monolith** architecture with event-driven communication between modules.

```text
                   Telegram

                       │

              Channel Adapter

                       │

     ┌────────────────────────────────┐
     │        Spring Boot App          │
     │                                │
     │ Merchant Module                │
     │ Customer Module                │
     │ Product Module                 │
     │ Inventory Module               │
     │ Order Module                   │
     │ Payment Module                 │
     │ Notification Module            │
     │ AI Module                      │
     │ OCR Module                     │
     │ Automation Module              │
     │ Shared Module                  │
     └────────────────────────────────┘

             PostgreSQL
                 Redis
                 MinIO
```

---

# Key Architectural Principles

- Modular Monolith
- Domain-Driven Design (DDD)
- Event-Driven Communication
- Clean Architecture
- SOLID Principles
- Provider Abstraction
- Channel Abstraction
- Secure by Default

---

# Technology Stack

| Layer | Technology |
|---------|------------|
| Language | Java 21 |
| Framework | Spring Boot 3.x |
| Build | Maven |
| Database | PostgreSQL |
| Cache | Redis |
| Object Storage | MinIO |
| ORM | Spring Data JPA |
| Database Migration | Flyway |
| Security | Spring Security + JWT |
| Mapping | MapStruct |
| AI | Provider Abstraction (OpenAI, Gemini, Claude, Ollama) |
| OCR | Tesseract (default) |
| Containerization | Docker |
| API Documentation | SpringDoc OpenAPI |
| Testing | JUnit 5, Mockito, Testcontainers |

---

# Project Structure

```text
textile-commerce-platform/

├── docs/
├── prompts/
├── deployment/

├── src/
│   ├── main/
│   └── test/

├── docker-compose.yml
├── Dockerfile
├── pom.xml
└── README.md
```

---

# Module Structure

```text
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

Each module contains:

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

---

# Getting Started

## Prerequisites

- Java 21
- Maven 3.9+
- Docker
- Docker Compose
- Git

---

## Clone the Repository

```bash
git clone https://github.com/your-org/textile-commerce-platform.git

cd textile-commerce-platform
```

---

## Start Infrastructure

```bash
docker compose up -d
```

This starts:

- PostgreSQL
- Redis
- MinIO

---

## Build the Project

```bash
mvn clean install
```

---

## Run the Application

```bash
mvn spring-boot:run
```

or

```bash
java -jar target/*.jar
```

---

# Application URLs

| Service | URL |
|----------|-----|
| Application | http://localhost:8080 |
| Swagger UI | http://localhost:8080/swagger-ui.html |
| OpenAPI | http://localhost:8080/v3/api-docs |
| Health | http://localhost:8080/actuator/health |
| Metrics | http://localhost:8080/actuator/prometheus |
| MinIO Console | http://localhost:9001 |

---

# Environment Variables

Create a `.env` file (or configure your environment) with values such as:

```text
SPRING_PROFILES_ACTIVE=dev

DB_HOST=localhost
DB_PORT=5432
DB_NAME=tcap
DB_USERNAME=tcap
DB_PASSWORD=change-me

REDIS_HOST=localhost
REDIS_PORT=6379

MINIO_ENDPOINT=http://localhost:9000
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=minioadmin

JWT_SECRET=replace-with-a-secure-secret

TELEGRAM_BOT_TOKEN=your-bot-token

AI_PROVIDER=openai
AI_API_KEY=your-ai-key

PAYMENT_PROVIDER=mock
PAYMENT_API_KEY=your-payment-key
```

Never commit secrets to Git.

---

# Documentation

The `docs/` directory contains the complete architecture and design documentation.

```text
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
```

---

# Development Workflow

1. Read the relevant design document.
2. Implement the corresponding phase prompt.
3. Write unit tests.
4. Write integration tests.
5. Verify database migrations.
6. Update documentation if required.

---

# Testing

Run all tests:

```bash
mvn test
```

Run integration tests:

```bash
mvn verify
```

---

# Deployment

Development:

```bash
docker compose up
```

Production:

- Docker Compose (MVP)
- Kubernetes (future)

Deployment resources are located in:

```text
deployment/
```

---

# Roadmap

Current MVP:

- Telegram Integration
- AI Product Recognition
- OCR
- Product Catalog
- Order Management
- Inventory
- Invoice Generation
- Payment Requests
- Notifications

Future:

- WhatsApp Adapter
- Instagram Adapter
- Mobile App
- Web Portal
- Multi-Merchant Support
- Multi-Language Support
- Analytics Dashboard
- AI Sales Assistant
- Courier Integration
- GST Invoicing
- Loyalty Program

---

# Design Principles

The project is guided by the following principles:

- Keep business logic independent of messaging platforms.
- Build modular, testable components.
- Communicate internally using domain events.
- Abstract external providers behind interfaces.
- Automate repetitive merchant tasks.
- Design for future scalability without premature complexity.

---

# Contributing

Contributions are welcome.

Before submitting changes:

1. Follow the coding standards.
2. Keep module boundaries intact.
3. Write tests for new functionality.
4. Update documentation where applicable.
5. Ensure all checks pass.

---

# License

Choose an appropriate license for your needs, such as:

- MIT
- Apache License 2.0
- GPL v3

---

# Future Vision

TCAP is designed to evolve from a Telegram-first MVP into a complete AI-powered omnichannel commerce platform for textile merchants.

By maintaining clear architecture boundaries, provider abstractions, and event-driven communication, the platform can grow to support multiple messaging channels, enterprise integrations, advanced AI capabilities, and cloud-native deployments without fundamental redesign.