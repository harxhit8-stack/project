# Product Requirements Document (PRD)
**Project Name:** Async Café (Interactive Order & Live Menu App)  
**Core Concepts Covered:** JavaScript Callbacks vs. Promises, `async/await`, React `useEffect`

---

## 1. Project Overview (Your 30-Second Viva Pitch)
**Async Café** is a simple, single-page React web application that simulates a coffee shop. It visually demonstrates how JavaScript handles tasks that take time (asynchronous operations) and how React manages side effects. 

Instead of using complex business logic, it uses a relatable real-world process—**ordering coffee and loading a menu**—so every concept is easy to see, understand, and explain.

---

## 2. Problem Statement & Objective
* **Problem:** Beginners often struggle to see the practical difference between Callbacks, Promises, and `async/await`, and they often misuse React's `useEffect` hook (leading to infinite loops or memory leaks).
* **Objective:** Build a clean, interactive app where each feature maps directly to one core JavaScript/React concept.

---

## 3. Core Features (Mapped to Concepts)

### Feature 1: The Coffee Order Simulator *(Callbacks vs. Promises)*
* **What it does:** Simulates a 3-step coffee-making process where each step takes 1 second:
  1. Take Order
  2. Brew Coffee
  3. Serve Coffee
* **User Interaction:** The user can click **"Order (Using Callbacks)"** or **"Order (Using Promises)"** to run the exact same workflow and see the live step-by-step logs on the screen.
* **Why it's here:** Allows you to directly compare nested callbacks ("Callback Hell") against flat, readable Promise chains (`.then()` and `.catch()`).

### Feature 2: Live Daily Specials Menu *(JavaScript `async/await`)*
* **What it does:** Fetches a list of café specials from a public API (or mock API) and displays them on the screen.
* **User Interaction:** Includes a **"Refresh Menu"** button and a **"Simulate Error"** toggle.
* **States Displayed:** Loading spinner, Menu list (Success), or Friendly error message (Error).
* **Why it's here:** Demonstrates clean asynchronous data fetching using `async/await` with `try`, `catch`, and `finally`.

### Feature 3: Auto-Load, Live Timer & Browser Tab Counter *(React `useEffect`)*
* **What it does:**
  1. **On Mount:** Automatically loads the Daily Specials menu the moment the app opens.
  2. **On State Change:** Updates the browser tab title (e.g., `"Async Café (3 Orders)"`) every time a coffee order is completed.
  3. **With Cleanup:** Runs a live "Café Open Timer" (counting seconds) that can be toggled on/off without causing memory leaks.
* **Why it's here:** Covers all three essential `useEffect` patterns: empty dependency array `[]`, specific dependency `[orderCount]`, and cleanup functions.

---

## 4. User Flow
1. User opens **Async Café**.
2. `useEffect` automatically triggers the `async/await` function to load the **Daily Specials Menu**.
3. User clicks **"Order (Using Promises)"** to watch the 3-step coffee preparation logs appear one by one.
4. Once served, the **Completed Orders** counter increases, and `useEffect` updates the browser tab title.
5. User toggles the **Café Open Timer** off, triggering the `useEffect` cleanup function to stop the background timer.

---

## 5. Success Criteria
* The UI never freezes while waiting for coffee orders or API data.
* Errors (like a failed API call) are caught gracefully and shown to the user without crashing the app.
* Toggling the timer on and off does not create duplicate timers or memory leaks.