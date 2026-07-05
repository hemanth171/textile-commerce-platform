# Order Sequence

```mermaid
sequenceDiagram

Merchant->>Telegram: Post Product

Telegram->>TCAP: ProductPostedEvent

TCAP->>AI: Analyze Image

AI-->>TCAP: Metadata

TCAP->>Database: Save Product

Customer->>Telegram: Reply

Telegram->>TCAP: OrderRequestedEvent

TCAP->>Merchant: Approval

Merchant-->>TCAP: Approve

TCAP->>Inventory: Reserve Stock

Inventory-->>TCAP: Reserved

TCAP->>Payment: Generate Link

Payment-->>Customer: Payment Link

Customer->>Payment: Pay

Payment-->>TCAP: Payment Received

TCAP->>Customer: Order Confirmed
```