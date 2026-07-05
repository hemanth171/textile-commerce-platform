# Product Upload Sequence

```mermaid
sequenceDiagram

Merchant->>Telegram: Upload Photo

Telegram->>Channel Adapter: Webhook

Channel Adapter->>Product Module: ProductPostedEvent

Product Module->>OCR Module: Extract Text

OCR Module-->>Product Module: Price

Product Module->>AI Module: Analyze Image

AI Module-->>Product Module: Metadata

Product Module->>Database: Save Product

Product Module->>Merchant: Product Created
```