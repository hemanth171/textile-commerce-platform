# Event Flow

```mermaid
flowchart TD

ProductPostedEvent

ProductCreatedEvent

OrderRequestedEvent

OrderApprovedEvent

InventoryReservedEvent

InvoiceGeneratedEvent

PaymentLinkCreatedEvent

PaymentReceivedEvent

OrderCompletedEvent

NotificationSentEvent

ProductPostedEvent --> ProductCreatedEvent

ProductCreatedEvent --> OrderRequestedEvent

OrderRequestedEvent --> OrderApprovedEvent

OrderApprovedEvent --> InventoryReservedEvent

InventoryReservedEvent --> InvoiceGeneratedEvent

InvoiceGeneratedEvent --> PaymentLinkCreatedEvent

PaymentLinkCreatedEvent --> PaymentReceivedEvent

PaymentReceivedEvent --> OrderCompletedEvent

OrderCompletedEvent --> NotificationSentEvent
```