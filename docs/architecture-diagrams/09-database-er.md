# Entity Relationship Diagram

```mermaid
erDiagram

MERCHANT ||--o{ PRODUCT : owns

PRODUCT ||--o{ INVENTORY : has

CUSTOMER ||--o{ ORDER : places

ORDER ||--|{ ORDER_ITEM : contains

PRODUCT ||--o{ ORDER_ITEM : references

ORDER ||--|| PAYMENT : has

ORDER ||--|| INVOICE : generates

PRODUCT ||--o{ PRODUCT_IMAGE : contains

PRODUCT ||--|| AI_METADATA : analyzed_by
```