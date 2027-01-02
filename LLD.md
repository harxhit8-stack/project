# Low-Level Design (LLD)

**Project Name:** ShopGrid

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

## 4. Relational Schema Design Reference (PostgreSQL — PK/FK)

### Key SQL Constraints Used & Why
* **`PRIMARY KEY` (PK):** Uniquely identifies every row in a table by combining `UNIQUE` and `NOT NULL` automatically, while PostgreSQL creates an index on it behind the scenes. It gives each user, product, and order a single permanent ID so other tables (and MongoDB reviews via `productId`) can reliably reference the exact record.
* **`SERIAL` / `GENERATED ALWAYS AS IDENTITY`:** Automatically assigns a new incrementing integer ID whenever a row is inserted. (`GENERATED ALWAYS AS IDENTITY` is the modern SQL-standard version of `SERIAL`.) Prevents your app code from manually tracking IDs and avoids collisions during concurrent inserts.
* **`FOREIGN KEY ... REFERENCES`:** Links a column in a child table (`orders.user_id`) to the `PRIMARY KEY` (or a `UNIQUE` key) of a parent table (`users.id`). Enforces **referential integrity**—PostgreSQL rejects an order referencing a nonexistent `user_id` or `product_id`, preventing "orphan" records.
* **`ON DELETE` Rule (`RESTRICT`, `CASCADE`, `SET NULL`):** Tells PostgreSQL what to do with child rows in `orders` if someone deletes a referenced parent row.
  * `CASCADE` on `user_id` automatically deletes a user's orders if the user is deleted.
  * `RESTRICT` on `product_id` blocks deleting a product that already appears in past orders, protecting order history.
  * `SET NULL` keeps the order row but clears the link.
* **Supporting Rules (`NOT NULL`, `UNIQUE`, `CHECK`):** Enforce required fields, prevent duplicate emails, and validate simple rules (like `price >= 0` or `quantity > 0`) at the table level—even if someone writes to the database directly.

### What Happens If You Use Different Approaches? (PostgreSQL)

| Alternative Approach | What Happens Instead |
| :--- | :--- |
| **Storing user/product details directly inside `orders` (no FK / one flat table)** | Repeating names, emails, and prices across every order wastes space and causes update anomalies—changing a product price or user email updates some rows and leaves older rows stale. |
| **Plain `INT` column (`user_id INT`) without `FOREIGN KEY`** | PostgreSQL accepts any number, including `user_id = 9999` for a nonexistent user. Your database fills with orphan orders that disappear in `INNER JOIN` queries or break downstream lookups. |
| **Using a mutable field (like `email` or `name`) as the PK** | If a user changes their email or a product is renamed, every referencing table has to update too (or break). A surrogate integer ID stays stable even when details change. |
| **Omitting `PRIMARY KEY` altogether** | Duplicate rows can be inserted with no reliable way to target, update, delete, or join a single specific record. |
| **`ON DELETE CASCADE` on `orders.product_id` when history matters** | Deleting a product automatically wipes out past order records linked to it, breaking billing history and reporting. (`CASCADE` fits owned items rather than historical orders tied to a product.) |
| **Checking references only in Node.js / app code instead of DB constraints** | Extra round-trip queries are needed before every insert, and concurrent requests (race conditions) can slip an invalid ID through between the check and the insert. |

## 5. Schema Modeling Reference (MongoDB / Mongoose)

### Functions Used for Schema Modeling & Why
* **`new mongoose.Schema(definition, options)`:** Defines the blueprint for a review document—field names, data types (`String`, `Number`, `Date`, `Array`), validation rules (`required`, `min`, `max`, `trim`), defaults (`default`), and options like `timestamps: true`. Centralizes rules in one place so invalid data (like a missing `productId` or a rating of `10`) is rejected before reaching MongoDB, and `timestamps: true` auto-manages `createdAt` and `updatedAt`.
* **Nested / Embedded Sub-document Schema (`replySchema` inside `replies`):** Defines the structure for tightly coupled child data (replies) directly inside the parent review document. Reading a review fetches its replies in **one single database query**, while still validating each nested item's fields.
* **`mongoose.model("Review", reviewSchema)`:** Compiles the schema blueprint into a **Model** class tied to the `reviews` collection. You cannot run database queries directly on a raw schema object—the Model exposes CRUD methods (`create`, `find`, `findByIdAndUpdate`, `findByIdAndDelete`) and triggers validation automatically on inserts and `.save()`.
* **Built-in Field Validators (`required`, `min`/`max`, `trim`, `default`):** Protect data integrity at the database layer—ensuring clean whitespace, valid rating bounds (`1–5`), and required references back to PostgreSQL product/user IDs.

### What Happens If You Use Different Functions or Approaches? (MongoDB)

| Alternative Approach | What Happens Instead |
| :--- | :--- |
| **Raw MongoDB driver (`collection.insertOne()`) instead of `new mongoose.Schema()` + `mongoose.model()`** | MongoDB accepts any shape, typos (`commnt` instead of `comment`), or wrong types (`rating: "five"`). You lose built-in type casting and centralized validation, so data quickly becomes inconsistent. |
| **Manual `if` checks inside route handlers instead of schema validators** | Validation logic gets duplicated across every endpoint (`POST`, `PUT`, `PATCH`). Missing a check in even one route allows malformed documents straight into the collection. |
| **`ref` + `.populate()` (referencing) instead of embedded sub-documents** | Child data moves into a separate collection, forcing Mongoose to run extra lookup queries behind the scenes (`.populate()`) when reading a review. Embedding is faster for small, tightly owned child data like replies that stay bounded in size. |
| **Always embedding everything (e.g., embedding all reviews inside a `Product` document)** | If a product gets millions of reviews, the document hits MongoDB's **16 MB document size limit**. Keeping `reviews` in its own collection referencing `productId` prevents that. |
| **`Schema.Types.Mixed` (or empty `{}`) instead of typed fields** | You lose validation and type safety for that field. Mongoose also won't automatically detect nested changes inside `Mixed` objects unless you manually call `.markModified()`, which causes updates to silently fail to save. |
| **Skipping `{ runValidators: true }` on `findByIdAndUpdate()`** | Unlike `.create()` and `.save()` (which run validators automatically), Mongoose update queries skip schema validators by default—allowing invalid updates like `rating: 99`. |
| **Skipping `{ new: true }` on `findByIdAndUpdate()`** | Mongoose returns the **old** document before the update instead of the newly updated document. |
| **Manually setting `new Date()` instead of `timestamps: true`** | You have to handle `createdAt` and `updatedAt` in every create and update path yourself, making stale or missing timestamps easy to introduce. |
| **Putting flexible review structures in PostgreSQL instead of MongoDB** | Adding new optional review attributes (like category-specific tags or nested replies) requires rigid table migrations (`ALTER TABLE`), extra join tables, or sparse `NULL` columns. |

## 6. SQL JOINs & CRUD Quick Function Guide

* **`INNER JOIN` vs. `LEFT JOIN`:** `INNER JOIN` matches rows that exist in **both** tables. `LEFT JOIN` keeps **every row from the left table** (`users`) and fills missing matches from the right table (`orders`) with `NULL`. Using `INNER JOIN` for an "All Customers" report silently drops new users who haven't placed an order yet.
* **`Review.find()` vs. `Review.findById()`:** `find()` always returns an **array** of matching documents (even if 0 or 1 match). `findById()` returns a **single document** or `null`.
* **`findByIdAndUpdate(id, updates, { new: true, runValidators: true })`:** Finds a review by `_id`, applies updates, re-runs schema rules (`rating` 1–5), and returns the **updated** document.

## 7. Quick Viva Q&A

* **Q1: What is the difference between `ON DELETE CASCADE` and `ON DELETE RESTRICT` in `orders`?**
  * *Answer:* `CASCADE` on `user_id` automatically deletes a user's orders if the user is deleted. `RESTRICT` on `product_id` blocks deleting a product that already appears in past orders, protecting order history.
* **Q2: Why did you use MongoDB for reviews instead of another SQL table?**
  * *Answer:* Reviews have flexible fields like `tags` and nested `replies`. Storing them as JSON-like documents lets us read a full review with replies in a single query without complex multi-table JOINs.
* **Q3: What is the difference between `Review.find()` and `Review.findById()`?**
  * *Answer:* `find()` always returns an **array** of matching documents (even if 0 or 1 match). `findById()` returns a **single document** or `null`.
* **Q4: How would you summarize Schema Modeling in 20 seconds?**
  * *Answer:* MongoDB is schemaless by default, so in ShopGrid I use Mongoose's `new mongoose.Schema()` with validation rules and embedded sub-documents, then compile it with `mongoose.model()`. This keeps flexible review data clean and consistent in one place, loads replies in a single read without extra `.populate()` lookups, and prevents bad data from entering MongoDB.
* **Q5: How would you summarize Relational Schema Design (PK/FK) in 20 seconds?**
  * *Answer:* In ShopGrid's PostgreSQL database, I separate structured entities like users, products, and orders into distinct tables. Each table uses a `PRIMARY KEY` to uniquely identify rows, and `orders` uses `FOREIGN KEY` constraints referencing those primary keys to enforce referential integrity—avoiding duplicated data and stopping orphan orders from entering the database.