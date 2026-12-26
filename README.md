```mermaid
erDiagram
    customers ||--o{ orders : places
    orders ||--o{ order_items : contains
    products ||--o{ order_items : includes

    customers {
        int customer_id PK
        string full_name
        string email
    }

    products {
        int product_id PK
        string sku
        string name
        float unit_price
    }

    orders {
        int order_id PK
        int customer_id FK
        string status
    }

    order_items {
        int order_id PK
        int product_id PK
        int quantity
        float unit_price
    }
```
