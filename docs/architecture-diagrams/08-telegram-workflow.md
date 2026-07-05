# Telegram Workflow

```mermaid
flowchart TD

Merchant

Telegram Group

Telegram Bot

Channel Adapter

Commerce Engine

Merchant --> Telegram Group

Telegram Group --> Telegram Bot

Telegram Bot --> Channel Adapter

Channel Adapter --> Commerce Engine
```