# Product Requirements Document (PRD)
**Project Name:** ShopGrid (Hybrid Order & Product Review System)  
**Tech Stack:** Node.js + PostgreSQL (SQL) + MongoDB with Mongoose (NoSQL)  
**Core Concepts Covered:**  
1. Relational Schema Design with PK/FK *(SQL - Postgres)*  
2. SQL JOINs *(SQL - Postgres)*  
3. Schema Modeling *(NoSQL - MongoDB)*  
4. CRUD Operations *(NoSQL - MongoDB)*

---

## 1. Project Overview (Your 30-Second Viva Pitch)
**ShopGrid** is a lightweight backend data project for a mini e-commerce store that uses **two databases on purpose**—each for what it does best:
* **PostgreSQL (SQL):** Stores structured, connected data—**Users**, **Products**, and **Orders**—linked strictly with **Primary Keys (PK)** and **Foreign Keys (FK)**. It uses **SQL JOINs** to generate combined order reports.
* **MongoDB (NoSQL):** Stores flexible **Product Reviews** where each product can have different tags, ratings, and embedded replies. It demonstrates **NoSQL schema modeling** and full **CRUD operations**.

---

## 2. Problem Statement & Objective
* **Problem:** Using one database style for everything can be awkward—SQL is strict and great for financial/order links, while NoSQL is flexible and great for rich, nested user reviews.
* **Objective:** Build a minimal, crystal-clear project that shows **why and how** to model relational tables with PK/FK + JOINs in Postgres, alongside flexible documents + CRUD in MongoDB.

---

## 3. Core Features (Strictly Mapped to Your 4 Concepts)

### Feature 1: Customers, Products & Orders *(PostgreSQL — Relational Schema with PK/FK)*
* **What it does:** Creates three normalized tables (`users`, `products`, `orders`) linked with Primary Keys (`id`) and Foreign Keys (`user_id`, `product_id`).
* **Why it's here:** Guarantees **referential integrity** so an order can never belong to a fake user or a nonexistent product.

### Feature 2: Order Summary Report *(PostgreSQL — SQL JOINs)*
* **What it does:** Combines `orders`, `users`, and `products` in one query to display: *"Rahul bought Wireless Mouse for ₹999"*.
* **Includes:**
  * `INNER JOIN` — Shows only orders that have matching users and products.
  * `LEFT JOIN` — Shows all users, even those who have **not** placed an order yet.

### Feature 3: Flexible Product Reviews *(MongoDB — Schema Modeling)*
* **What it does:** Models a `Review` collection using Mongoose with:
  * References (`productId`, `userId` pointing to Postgres IDs)
  * Validation rules (`rating` between 1–5)
  * **Embedded sub-documents** (`replies` array inside each review) and flexible fields (`tags` array).
* **Why it's here:** Shows when to **embed** data inside a document (fast single-read for replies) instead of creating extra JOIN tables.

### Feature 4: Full Review Management *(MongoDB — CRUD Operations)*
* **What it does:** Implements all four CRUD operations on the `Review` collection:
  * **Create:** `Review.create()` — Add a new product review.
  * **Read:** `Review.find()` / `Review.findById()` — Fetch reviews for a product.
  * **Update:** `Review.findByIdAndUpdate()` — Edit rating, comment, or add a reply.
  * **Delete:** `Review.findByIdAndDelete()` — Remove a review.

---

## 4. Scope & Constraints
* **No Frontend / No Auth / No Extra Middleware:** Focused 100% on database schema design, SQL JOINs, MongoDB schema modeling, and CRUD operations so every line is effortless to explain in a viva.