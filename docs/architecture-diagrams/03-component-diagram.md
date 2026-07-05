# Component Diagram

```mermaid
flowchart TD

ChannelAdapter

ProductModule

OrderModule

InventoryModule

AutomationModule

PaymentModule

NotificationModule

AIModule

OCRModule

ChannelAdapter --> ProductModule

ChannelAdapter --> OrderModule

OrderModule --> InventoryModule

InventoryModule --> AutomationModule

AutomationModule --> PaymentModule

AutomationModule --> NotificationModule

ProductModule --> AIModule

ProductModule --> OCRModule
```