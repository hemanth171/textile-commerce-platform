# System Context

```mermaid
flowchart LR

Merchant

Customer

Telegram

Payment Provider

AI Provider

OCR Engine

TCAP[Textile Commerce Automation Platform]

Merchant --> Telegram

Customer --> Telegram

Telegram --> TCAP

TCAP --> Payment Provider

TCAP --> AI Provider

TCAP --> OCR Engine
```