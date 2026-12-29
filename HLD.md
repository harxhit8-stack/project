# High-Level Design (HLD)
**Project Name:** QuickBite — Visual Order Queue  
**Architecture Type:** Client-Side Browser Application (HTML + CSS + Vanilla JS)

---

## 1. System Architecture
Because this is a pure frontend application, all logic runs inside the **Browser's JavaScript Engine** and **Web APIs**.

```text
+---------------------------------------------------------------+
|                  HTML / CSS USER INTERFACE                    |
|  [ Test Event Loop ]  [ Callbacks ]  [ Promises ]  [ Queue ]  |
|                 Live Visual Log & Queue Display               |
+-------------------------------+-------------------------------+
                                | DOM Events (Button Clicks)
                                v
+---------------------------------------------------------------+
|                  VANILLA JS LOGIC (app.js)                    |
|  1. runEventLoopDemo()       --> Event Loop Concept           |
|  2. orderWithCallbacks()     --> Callback Hell Concept        |
|  3. orderWithPromises()      --> Promise Chaining Concept     |
|  4. processQueueAsync()      --> async/await Concept          |
+-------------------------------+-------------------------------+
                                | Schedules Timers & Promises
                                v
+---------------------------------------------------------------+
|                BROWSER RUNTIME & EVENT LOOP                   |
|                                                               |
|   +-----------------+       +-----------------------------+   |
|   |   Call Stack    | <---- |  1. Microtask Queue         |   |
|   | (Sync JS Code)  |       |     (Promises, await)       |   |
|   +-----------------+       +-----------------------------+   |
|            ^                +-----------------------------+   |
|            +--------------- |  2. Macrotask Queue         |   |
|            (Event Loop      |     (setTimeout)            |   |
|             checks Micro    +-----------------------------+   |
|             first, then Macro)                                |
+---------------------------------------------------------------+
```

---

## 2. Tech Stack
* **HTML5:** Provides the buttons, checkboxes, and log containers.
* **CSS3:** Styles the queue cards and color-codes the logs (e.g., Blue = Sync, Purple = Microtask, Orange = Macrotask, Red = Error).
* **Vanilla JavaScript (ES6+):** Handles DOM manipulation, timers (`setTimeout`), Promises, and `async/await`.

---

## 3. Data Flow (Pure Frontend)
1. **User clicks a button** in `index.html`.
2. An **Event Listener** in `app.js` triggers the corresponding JS function.
3. Synchronous code runs immediately on the **Call Stack**.
4. Delayed tasks (`setTimeout`) are handed off to **Browser Web APIs**, so the browser does not freeze.
5. When timers finish or Promises resolve, the **Event Loop** pushes them back to the Call Stack (Microtasks first, then Macrotasks).
6. A helper function (`logToScreen()`) updates the **DOM** so the user visually sees the exact execution order.