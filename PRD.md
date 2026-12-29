# Product Requirements Document (PRD)
**Project Name:** QuickBite — Visual Order Queue  
**Tech Stack:** HTML, CSS, Vanilla JavaScript (100% Frontend Only)  
**Core Concepts:** JavaScript Event Loop, Promises vs. Callbacks, `async/await`

---

## 1. Project Overview (Your 30-Second Viva Pitch)
**QuickBite** is a pure frontend web app that simulates a restaurant order queue. Instead of hiding JavaScript's asynchronous behavior in the browser console, it **visually prints every step on the screen** in real time. 

This makes it easy to see and explain:
1. How the **Event Loop** prioritizes tasks (Sync vs. Microtasks vs. Macrotasks).
2. Why **Promises** are cleaner and safer than nested **Callbacks**.
3. How **`async/await`** processes an entire order queue cleanly, one order at a time.

---

## 2. Problem Statement & Objective
* **Problem:** JavaScript is single-threaded, yet it handles multiple delayed tasks without freezing the webpage. Beginners often struggle to visualize *why* a Promise runs before a `setTimeout(..., 0)` or *why* `async/await` is preferred over callbacks.
* **Objective:** Build a lightweight, zero-backend visual simulator where each button on the screen directly demonstrates one core JavaScript concept.

---

## 3. Core Features (Mapped to Concepts)

### Feature 1: Event Loop Priority Simulator *(JavaScript Event Loop)*
* **What it does:** When the user clicks **"Test Event Loop"**, the app triggers three tasks at the exact same time:
  1. A **Synchronous** task (Log: *"Order Received"*).
  2. A **Macrotask** via `setTimeout(..., 0)` (Log: *"Send Receipt"*).
  3. A **Microtask** via `Promise.resolve().then(...)` (Log: *"Verify Payment"*).
* **Visual Proof:** Even though `setTimeout` is written *before* the Promise in the code, the screen shows:
  1. `Order Received` (Call Stack)
  2. `Verify Payment` (Microtask Queue — higher priority)
  3. `Send Receipt` (Macrotask Queue — lower priority)

### Feature 2: Single Order Preparation *(Promises vs. Callbacks)*
* **What it does:** Prepares one order through 3 delayed steps (1 second each): **Validate → Cook → Pack**.
* **User Interaction:** Two buttons side-by-side:
  * **"Run with Callbacks"** — Uses nested `setTimeout` callbacks.
  * **"Run with Promises"** — Uses a flat `.then()` / `.catch()` chain.
* **Visual Proof:** Shows that both produce the same output, while letting you explain why Promises solve "Callback Hell" and centralize error handling.

### Feature 3: Sequential Order Queue *(JavaScript `async/await`)*
* **What it does:** Users can add multiple orders (e.g., Order #1, Order #2, Order #3) to a visual queue and click **"Process Queue"**.
* **Visual Proof:** Uses `async/await` to finish Order #1 completely before starting Order #2, while keeping the browser UI responsive (not frozen). Includes a **"Simulate Failure"** checkbox to demonstrate `try / catch / finally`.

---

## 4. Scope & Constraints
* **100% Frontend Only:** Runs entirely in the browser using HTML, CSS, and Vanilla JS. No backend server, no database, and no external APIs.
* **Non-Blocking UI:** The user can still click buttons or type while orders are being processed.