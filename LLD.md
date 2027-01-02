# Low-Level Design (LLD)
**Project Name:** ShopGrid

---

## 1. Folder Structure
```text
shopgrid/
├── sql/
│   ├── schema.sql        # PostgreSQL tables with PK/FK constraints
│   └── queries.sql       # INNER JOIN and LEFT JOIN queries
├── mongo/
│   ├── reviewModel.js    # Mongoose schema modeling (embedded replies & validation)
│   └── reviewCrud.js     # Create, Read, Update, Delete functions
└── package.json
```

---

## 2. PostgreSQL Implementation

### A. Relational Schema with PK/FK (`sql/schema.sql`)
```sql
-- 1. Users Table (Parent)
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(150) UNIQUE NOT NULL
);

-- 2. Products Table (Parent)
CREATE TABLE products (
  id SERIAL PRIMARY KEY,
  name VARCHAR(120) NOT NULL,
  price NUMERIC(10, 2) NOT NULL CHECK (price >= 0)
);

-- 3. Orders Table (Child — links users & products via Foreign Keys)
CREATE TABLE orders (
  id SERIAL PRIMARY KEY,
  user_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  product_id INT NOT NULL REFERENCES products(id) ON DELETE RESTRICT,
  quantity INT NOT NULL CHECK (quantity > 0)
);
```

### B. SQL JOIN Queries (`sql/queries.sql`)
```sql
-- INNER JOIN: Returns only users who HAVE placed an order, with product details
SELECT 
  orders.id AS order_id,
  users.name AS customer_name,
  products.name AS product_name,
  orders.quantity,
  (orders.quantity * products.price) AS total_amount
FROM orders
INNER JOIN users ON orders.user_id = users.id
INNER JOIN products ON orders.product_id = products.id;

-- LEFT JOIN: Returns ALL users, even those with NO orders yet (order_id will be NULL)
SELECT 
  users.name AS customer_name,
  orders.id AS order_id
FROM users
LEFT JOIN orders ON users.id = orders.user_id;
```

---

## 3. MongoDB Implementation

### A. Schema Modeling (`mongo/reviewModel.js`)
```javascript
import mongoose from "mongoose";

// Embedded sub-document schema for replies
const replySchema = new mongoose.Schema({
  author: { type: String, required: true },
  text: { type: String, required: true },
  createdAt: { type: Date, default: Date.now }
});

// Main Review Schema
const reviewSchema = new mongoose.Schema(
  {
    productId: { type: Number, required: true }, // Links to Postgres products.id
    userId: { type: Number, required: true },    // Links to Postgres users.id
    rating: { type: Number, required: true, min: 1, max: 5 },
    comment: { type: String, required: true, trim: true },
    tags: { type: [String], default: [] },       // Flexible array
    replies: { type: [replySchema], default: [] } // Embedded sub-documents
  },
  { timestamps: true }
);

export const Review = mongoose.model("Review", reviewSchema);
```

### B. CRUD Operations (`mongo/reviewCrud.js`)
```javascript
import { Review } from "./reviewModel.js";

// CREATE: Add a new review
export async function createReview(data) {
  return await Review.create(data);
}

// READ: Get all reviews for a specific product
export async function getReviewsByProduct(productId) {
  return await Review.find({ productId }).sort({ createdAt: -1 });
}

// UPDATE: Edit a review's rating/comment and return the updated document
export async function updateReview(reviewId, updates) {
  return await Review.findByIdAndUpdate(
    reviewId,
    updates,
    { new: true, runValidators: true }
  );
}

// DELETE: Remove a review by ID
export async function deleteReview(reviewId) {
  return await Review.findByIdAndDelete(reviewId);
}
```

---

## 4. Function & Constraint Deep Dive (Why This, Not Another?)

### 1. `PRIMARY KEY` & `FOREIGN KEY` (`REFERENCES users(id)`)
* **How it works:** `PRIMARY KEY` uniquely identifies each row in a table (`users.id`). `FOREIGN KEY` enforces that `orders.user_id` must match an existing `id` in `users`.
* **Why it is needed:** Guarantees **referential integrity**—you cannot create an order for a user ID that doesn't exist.
* **Why not just store plain `INT` columns without `FOREIGN KEY`?** Without an FK constraint, the database would silently accept invalid IDs (like `user_id = 9999`), creating "orphan" orders and broken reports.

### 2. `INNER JOIN` vs. `LEFT JOIN`
* **How they work:** `INNER JOIN` matches rows that exist in **both** tables. `LEFT JOIN` keeps **every row from the left table** (`users`) and fills missing matches from the right table (`orders`) with `NULL`.
* **Why not use `INNER JOIN` for the "All Customers" report?** Because `INNER JOIN` silently drops new users who haven't placed an order yet. You need `LEFT JOIN` to see them.

### 3. Embedded `replySchema` inside `reviewSchema` *(MongoDB Schema Modeling)*
* **How it works:** Replies are stored directly inside the parent `Review` document as an array of sub-documents.
* **Why it is needed:** Loading a review and all its replies takes **one single database read**—no extra lookup or join needed.
* **Why not always embed everything?** If a product had millions of reviews, embedding all reviews inside a `Product` document would hit MongoDB's **16 MB document size limit**. That's why `reviews` is its own collection referencing `productId`.

### 4. `findByIdAndUpdate(id, updates, { new: true, runValidators: true })`
* **How it works:** Finds a review by `_id`, applies the updates, re-runs schema rules (like `rating` 1–5), and returns the **updated** document.
* **Why those options matter:**
  * Without `{ new: true }`, Mongoose returns the **old** document before the update.
  * Without `{ runValidators: true }`, Mongoose skips schema validation on updates—meaning someone could update `rating` to `99`.

---

## 5. Quick Viva Q&A
* **Q1: What is the difference between `ON DELETE CASCADE` and `ON DELETE RESTRICT` in `orders`?**
  * *Answer:* `CASCADE` on `user_id` automatically deletes a user's orders if the user is deleted. `RESTRICT` on `product_id` blocks deleting a product that already appears in past orders, protecting order history.
* **Q2: Why did you use MongoDB for reviews instead of another SQL table?**
  * *Answer:* Reviews have flexible fields like `tags` and nested `replies`. Storing them as JSON-like documents lets us read a full review with replies in a single query without complex multi-table JOINs.
* **Q3: What is the difference between `Review.find()` and `Review.findById()`?**
  * *Answer:* `find()` always returns an **array** of matching documents (even if 0 or 1 match). `findById()` returns a **single document** or `null`.