# Container Diagram

```mermaid
flowchart LR

Telegram

Nginx

SpringBoot[Spring Boot Modular Monolith]

PostgreSQL

Redis

MinIO

AI

OCR

Payment

Telegram --> Nginx

Nginx --> SpringBoot

SpringBoot --> PostgreSQL

SpringBoot --> Redis

SpringBoot --> MinIO

SpringBoot --> AI

SpringBoot --> OCR

SpringBoot --> Payment
```