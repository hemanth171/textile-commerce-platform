# System Context

```mermaid
flowchart LR

subgraph Users
    merchant[Merchant]
    customer[Customer]
end

subgraph External Systems
    telegram[Telegram]
    payment[Payment Provider]
    ai[AI Provider]
    ocr[OCR Engine]
end

subgraph TCAP
    platform[Textile Commerce Automation Platform]
end

merchant --> telegram
customer --> telegram
telegram --> platform

platform --> payment
platform --> ai
platform --> ocr
```