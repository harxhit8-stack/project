# High-Level Design (HLD)
**Project Name:** Async Café

---

## 1. System Architecture
Async Café is a **Client-Side Single Page Application (SPA)** built with React. It does not require a custom backend server; it communicates with a lightweight public/mock API and uses JavaScript timers (`setTimeout` / `setInterval`) to simulate asynchronous work.

```text
+-------------------------------------------------------+
|                   USER (Browser)                      |
+---------------------------+---------------------------+
                            | Clicks buttons / Views UI
                            v
+-------------------------------------------------------+
|                REACT UI LAYER (Components)            |
|  +---------------+  +---------------+  +-----------+  |
|  |  MenuBoard    |  | OrderSimulator|  | CafeTimer |  |
|  | (async/await) |  | (CB vs Prom)  |  | (cleanup) |  |
|  +-------+-------+  +-------+-------+  +-----+-----+  |
+----------|------------------|----------------|--------+
           |                  |                |
           v                  v                v
+-------------------------------------------------------+
|             ASYNC SERVICE & SIDE-EFFECT LAYER         |
|  - fetchMenu() using async/await & fetch()            |
|  - orderWithCallbacks() & orderWithPromises()         |
|  - useEffect() hooks for mount, update, & cleanup     |
+---------------------------+---------------------------+
                            | HTTP GET Request
                            v
+-------------------------------------------------------+
|              EXTERNAL / MOCK API                      |
|      (Returns JSON list of coffee specials)           |
+-------------------------------------------------------+
```

---

## 2. Tech Stack
* **Frontend Library:** React (Functional Components + Hooks)
* **Language:** JavaScript (ES6+)
* **Networking:** Native Browser `fetch()` API
* **Styling:** Plain CSS or Tailwind CSS (kept minimal so the focus stays on JS/React logic)

---

## 3. Component Hierarchy
The app is split into **one parent component** and **three small, focused child components**—one for each concept:

```text
App.jsx (Holds shared `completedOrders` state & updates document.title)
 ├── MenuBoard.jsx       --> Demonstrates `async/await` + `useEffect` (on mount)
 ├── OrderSimulator.jsx  --> Demonstrates Callbacks vs. Promises
 └── CafeTimer.jsx       --> Demonstrates `useEffect` cleanup (`setInterval`)
```

---

## 4. Data Flow
1. **Unidirectional Data Flow (Top-Down):**
   * `App.jsx` holds the `completedOrders` count.
   * `App.jsx` passes an `onOrderComplete` function down to `OrderSimulator.jsx`.
   * When an order finishes, `OrderSimulator.jsx` calls `onOrderComplete()`, which updates `App.jsx` state and triggers `useEffect` to update `document.title`.
2. **Asynchronous Data Flow:**
   * `MenuBoard.jsx` calls an `async` function inside `useEffect`.
   * While waiting for the network response, `isLoading` is `true` (UI shows "Loading...").
   * When the Promise resolves, `menuItems` state is updated, and React re-renders the list.

---

## 5. Concept-to-Architecture Mapping (Viva Quick Reference)
| Concept | Where it lives in the HLD | Why it is used there |
| :--- | :--- | :--- |
| **Callbacks vs. Promises** | `OrderSimulator.jsx` | Runs 3 sequential async steps to visually contrast nested callbacks with flat Promise chains. |
| **`async/await`** | `MenuBoard.jsx` | Fetches external menu data cleanly with `try/catch/finally` error handling. |
| **`useEffect` (Mount)** | `MenuBoard.jsx` | Fetches the menu automatically once when the component first renders. |
| **`useEffect` (Dependency)** | `App.jsx` | Syncs the browser's `document.title` whenever `completedOrders` changes. |
| **`useEffect` (Cleanup)** | `CafeTimer.jsx` | Clears the `setInterval` timer when the component unmounts to prevent memory leaks. |