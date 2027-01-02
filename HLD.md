# High-Level Design (HLD)
**Project Name:** ShopGrid  
**Architecture Type:** Dual-Database Backend (Polyglot Persistence)

---

## 1. System Architecture
```text
+-------------------------------------------------------------------+
|                   NODE.JS APPLICATION (Backend)                   |
|        (Order Service -> SQL)      (Review Service -> NoSQL)      |
+-----------------+-------------------------------+-----------------+
                  |                               |
                  v                               v
+---------------------------------+ +-------------------------------+
|    POSTGRESQL (SQL Database)    | |   MONGODB (NoSQL Database)    |
|  Strict Tables + PK/FK + JOINs  | |  Flexible Documents + CRUD    |
|                                 | |                               |
|  [users] (PK: id)               | |  [reviews collection]         |
|     ^                           | |   - productId (ref Postgres)  |
|     | FK: user_id               | |   - userId    (ref Postgres)  |
|  [orders] (PK: id)              | |   - rating (1-5)              |
|     | FK: product_id            | |   - comment                   |
|     v                           | |   - tags: ["fast", "durable"] |
|  [products] (PK: id)            | |   - replies: [{ text, date }] |
+---------------------------------+ +-------------------------------+
```

---

## 2. Why Two Databases? (Viva Goldmine)
| Data Type | Database Chosen | Why This Database Fits Best |
| :--- | :--- | :--- |
| **Users, Products, Orders** | **PostgreSQL (SQL)** | Fixed structure, strict relationships (PK/FK), and multi-table reporting via `JOIN`s. |
| **Product Reviews & Replies** | **MongoDB (NoSQL)** | Flexible fields (tags, optional replies), nested sub-documents, and fast single-query reads/writes. |

---

## 3. Relational Schema Diagram (PostgreSQL)
```text
users                    orders                      products
+------------+           +----------------+          +-------------+
| id (PK)    |<----------| user_id (FK)   |          | id (PK)     |
| name       |   1 : N   | product_id (FK)|--------->| name        |
| email      |           | id (PK)        |  N : 1   | price       |
+------------+           | quantity       |          +-------------+
                         +----------------+
```
* **1 : N (One-to-Many):** One user can place many orders (`users.id` → `orders.user_id`).
* **1 : N (One-to-Many):** One product can appear in many orders (`products.id` → `orders.product_id`).

---

## 4. Document Model (MongoDB — `reviews` Collection)
```json
{
  "_id": "65a1f2c9...",
  "productId": 101,
  "userId": 1,
  "rating": 5,
  "comment": "Amazing battery life!",
  "tags": ["wireless", "value-for-money"],
  "replies": [
    { "author": "Seller", "text": "Thank you for your feedback!" }
  ],
  "createdAt": "2026-01-01T10:00:00Z"
}
```
* **Embedding vs. Referencing:** `replies` are **embedded** directly inside the review document because they are always displayed together with that review.