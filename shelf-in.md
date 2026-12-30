## 2. Flowchart

```mermaid
flowchart TD
    A[Open Inventory in app] --> B[Scan shelf]
    B --> B1{Valid shelf?}
    B1 -->|No| B
    B1 -->|Yes| C{Search type}

    C -->|SKU / ASIN / Title| D[Search products]
    C -->|Order ID / LM Tracking / Index item ID| E[Find order items, then their products]
    D --> F{Product found?}
    E --> F
    F -->|No| G[Enter product manually]
    F -->|Yes| H[Select product, old expiry pre-filled]
    G --> I
    H --> I[Check quantity and expiry]

    I --> J[Print SKU barcode]
    J --> K[Move to Physical Inventory]
    K --> L{Same product, store, shelf AND expiry?}
    L -->|Yes| M[Add quantity to that row]
    L -->|No| N[Create new row]
    M --> O[Write IN log]
    N --> O
    O --> P[Next product, same shelf stays selected]
```
