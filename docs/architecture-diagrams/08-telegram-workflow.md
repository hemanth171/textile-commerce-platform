# Telegram Workflow

```mermaid
flowchart LR

subgraph Telegram
    merchant[Merchant]
    customer[Customer]
    group[Telegram Group]
    bot[Telegram Bot]
end

subgraph TCAP
    adapter[Channel Adapter]
    product[Product Module]
    order[Order Module]
    automation[Automation Module]
end

merchant --> group
customer --> group

group --> bot
bot --> adapter

adapter --> product
adapter --> order

order --> automation
```