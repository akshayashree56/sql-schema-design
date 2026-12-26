# sql-schema-design
UpStartInterns Task 02 - Database Schema Design
# Database Schema Design - Task 02

## Project Description
This project demonstrates a database schema for a bakery
order management system using PostgreSQL.

The database follows Third Normal Form (3NF).

## Database Tables

1. customers - Stores customer details.
2. products - Stores product information.
3. orders - Stores customer orders.
4. order_items - Stores products included in orders.

## ER Diagram

```mermaid
erDiagram
    customers ||--o{ orders : places
    orders ||--|{ order_items : contains
    products ||--o{ order_items : includes

    customers {
        INT customer_id PK
        VARCHAR full_name
        VARCHAR email UK
    }

    products {
        INT product_id PK
        VARCHAR sku UK
        VARCHAR name
        DECIMAL unit_price
    }

    orders {
        INT order_id PK
        INT customer_id FK
        TIMESTAMP ordered_at
        VARCHAR status
    }

    order_items {
        INT order_id PK,FK
        INT product_id PK,FK
        INT quantity
        DECIMAL unit_price
    }
```

## How to Run

1. Install PostgreSQL.
2. Create a database named bakery_db.
3. Run the schema.sql file.

Command:

psql -d bakery_db -f schema.sql

## Design Notes

- The database follows Third Normal Form (3NF).
- Primary keys uniquely identify records.
- Foreign keys establish relationships between tables.
- Constraints help maintain data integrity.
- Product prices in order_items preserve historical prices.
- Order totals can be calculated without storing redundant data.
