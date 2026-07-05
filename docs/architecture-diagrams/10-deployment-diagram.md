# Deployment Diagram

```mermaid
flowchart LR

Internet

Telegram

Nginx

SpringBoot

PostgreSQL

Redis

MinIO

AI

Payment

Internet --> Telegram

Telegram --> Nginx

Nginx --> SpringBoot

SpringBoot --> PostgreSQL

SpringBoot --> Redis

SpringBoot --> MinIO

SpringBoot --> AI

SpringBoot --> Payment
```