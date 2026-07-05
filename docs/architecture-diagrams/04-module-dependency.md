# Module Dependencies

```mermaid
flowchart TD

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

Admin

Security

Shared --> Channel

Shared --> Product

Shared --> Order

Shared --> Payment

Shared --> Notification

Product --> AI

Product --> OCR

Order --> Inventory

Automation --> Payment

Automation --> Notification
```