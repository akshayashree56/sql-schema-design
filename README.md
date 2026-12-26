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


## How to Run

This project uses PostgreSQL.

1. Install PostgreSQL.
2. Create a database named bakery_db.
3. Open a terminal.
4. Run the SQL schema using:

    psql -d bakery_db -f schema.sql

## Design Notes

- The database follows Third Normal Form (3NF).
- Each table has a primary key.
- Foreign keys connect related tables.
- NOT NULL constraints prevent missing required values.
- UNIQUE constraints prevent duplicate emails and product SKUs.
- CHECK constraints validate prices, quantities, and order statuses.
- The order_items table connects orders and products.
- Historical product prices are preserved in order_items.
- Order totals are calculated rather than stored to avoid redundancy.
