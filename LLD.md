# Low-Level Design (LLD)
**Project Name:** QuickBite — Visual Order Queue

---

## 1. Folder Structure
```text
quickbite-order-queue/
├── index.html   # UI layout (buttons, queue list, live log box)
├── style.css    # Visual styling & color-coded badges
└── app.js       # All JavaScript logic (Event Loop, Callbacks, Promises, async/await)
```

---

## 2. Core Functions & Implementation (`app.js`)

### Helper 1: `logToScreen(message, type)`
```javascript
function logToScreen(message, type = "info") {
  const logBox = document.getElementById("log-box");
  const entry = document.createElement("div");
  entry.className = `log-entry ${type}`;
  entry.textContent = message;
  logBox.appendChild(entry);
}
```

### Helper 2: `delay(ms, shouldFail = false)`
```javascript
function delay(ms, shouldFail = false) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (shouldFail) {
        reject(new Error("Kitchen ran out of ingredients!"));
      } else {
        resolve();
      }
    }, ms);
  });
}
```

### Concept 1: `runEventLoopDemo()` *(Event Loop)*
```javascript
function runEventLoopDemo() {
  logToScreen("1. [SYNC] Order Received (Call Stack)", "sync");

  setTimeout(() => {
    logToScreen("3. [MACROTASK] Receipt Printed (setTimeout 0ms)", "macro");
  }, 0);

  Promise.resolve().then(() => {
    logToScreen("2. [MICROTASK] Payment Verified (Promise)", "micro");
  });

  logToScreen("1.5. [SYNC] Ready for next customer (Call Stack)", "sync");
}
```

### Concept 2A: `orderWithCallbacks()` *(Callbacks)*
```javascript
function orderWithCallbacks() {
  logToScreen("Starting Order (Callbacks)...", "info");
  setTimeout(() => {
    logToScreen("Step 1: Order Validated (Callback)", "macro");
    setTimeout(() => {
      logToScreen("Step 2: Food Cooked (Callback)", "macro");
      setTimeout(() => {
        logToScreen("Step 3: Order Packed! (Callback)", "macro");
      }, 1000);
    }, 1000);
  }, 1000);
}
```

### Concept 2B: `orderWithPromises(shouldFail)` *(Promises)*
```javascript
function orderWithPromises(shouldFail = false) {
  logToScreen("Starting Order (Promises)...", "info");
  delay(1000)
    .then(() => {
      logToScreen("Step 1: Order Validated (Promise)", "micro");
      return delay(1000, shouldFail);
    })
    .then(() => {
      logToScreen("Step 2: Food Cooked (Promise)", "micro");
      return delay(1000);
    })
    .then(() => {
      logToScreen("Step 3: Order Packed! (Promise)", "micro");
    })
    .catch((error) => {
      logToScreen(`Error: ${error.message}`, "error");
    });
}
```

### Concept 3: `processQueueAsync(orders, shouldFail)` *(`async/await`)*
```javascript
async function processQueueAsync(orders, shouldFail = false) {
  logToScreen("Processing Order Queue...", "info");

  for (const order of orders) {
    try {
      logToScreen(`Cooking ${order}...`, "info");
      await delay(1000, shouldFail); // Pauses this function ONLY, not the browser
      logToScreen(`${order} Completed!`, "micro");
    } catch (error) {
      logToScreen(`Failed on ${order}: ${error.message}`, "error");
      break; // Stop queue on critical error
    } finally {
      logToScreen(`Cleaned up station for ${order}.`, "sync");
    }
  }
}
```
How & Why It Applies to QuickBite (Order Queue)
In QuickBite, a user enters an order (like "Burger") and clicks Place Order to push it into the async processing queue.

## How it works: When the form is submitted, a dedicated synchronous function—validateOrderInput(orderName)—checks the input before any Promise, callback, or async/await function is triggered.
function validateOrderInput(orderName) {
  const trimmed = orderName.trim();
  if (!trimmed) {
    return { isValid: false, message: "Order name cannot be empty." };
  }
  if (trimmed.length < 2) {
    return { isValid: false, message: "Order name must be at least 2 characters." };
  }
  return { isValid: true, message: "" };
}
## Why it is needed here: It acts as a gatekeeper before the Event Loop gets involved. Without it, empty or junk orders would enter the async queue, waste timers (setTimeout), trigger unnecessary Promises, and clutter the visual queue on screen.
## Why We Can't Use Other Functions / Approaches Instead
If the viva examiner asks "Why did you use a separate synchronous validateOrderInput() function instead of X?", here are the exact reasons:

## Why not alert() for showing errors?
alert() is blocking. It completely freezes the JavaScript Call Stack and pauses the Event Loop until the user clicks OK. In QuickBite, that would freeze all other orders currently cooking in the queue. Instead, we update an inline error <p> tag in the DOM.


## 3. Function-by-Function Deep Dive (Viva Guide)

### 1. `logToScreen(message, type)`
* **How it works:** Creates a new `<div>`, applies a CSS class based on the task type, and appends it to the log container in the DOM.
* **Why it needs to be here:** It visually displays the exact order of execution on the webpage instead of hiding it in `console.log`.
* **Why other functions can't be used instead:** Using `alert()` would freeze the entire browser and block the Event Loop. Using `console.log()` wouldn't be visible on the UI for a live visual demonstration.

### 2. `delay(ms, shouldFail)`
* **How it works:** Wraps `setTimeout` inside a `new Promise`. After `ms` milliseconds, it calls `resolve()` (success) or `reject()` (failure).
* **Why it needs to be here:** `setTimeout` is callback-based by default. Wrapping it in a Promise allows us to use `.then()`, `.catch()`, and `await` with it.
* **Why other functions can't be used instead:** You cannot use a synchronous `while` loop to create a delay, because a `while` loop blocks the Call Stack and freezes the entire browser tab. You also cannot `await` a raw `setTimeout` directly because `setTimeout` returns a timer ID, not a Promise.

### 3. `runEventLoopDemo()`
* **How it works:** Schedules a synchronous log, a `setTimeout(..., 0)`, and a `Promise.resolve().then(...)` in one function.
* **Why it needs to be here:** Proves visually that the Event Loop always clears the **Call Stack** first, then empties the **Microtask Queue** (Promises), and only then runs the **Macrotask Queue** (`setTimeout`).
* **Why other functions can't be used instead:** If we used only `setTimeout` or only `Promise`, we couldn't demonstrate the priority difference between the Microtask Queue and Macrotask Queue.

### 4. `orderWithCallbacks()` vs. `orderWithPromises()`
* **How they work:** Both execute 3 sequential 1-second steps. `orderWithCallbacks` nests each `setTimeout` inside the previous one. `orderWithPromises` returns a Promise at each step and chains them with `.then()`.
* **Why they need to be here:** Having both side-by-side lets you visually contrast "Callback Hell" (deep nesting, hard to maintain, no single error handler) against Promises (flat chaining, single `.catch()` for all steps).
* **Why other functions can't be used instead:** Running three `setTimeout` calls *without* nesting or chaining would make all 3 steps run at the same time (in parallel) instead of step-by-step (sequentially).

### 5. `processQueueAsync(orders, shouldFail)`
* **How it works:** Loops through an array of orders using a `for...of` loop and pauses at `await delay(1000)` until each order finishes, handling errors with `try/catch/finally`.
* **Why it needs to be here:** Demonstrates why `async/await` is the cleanest way to handle **loops of asynchronous tasks**.
* **Why other functions can't be used instead:**
  * **Why not `.forEach()`?** `array.forEach(async ...)` does **not** wait for `await`—it fires all orders at the exact same time in parallel. A standard `for...of` loop is required for sequential execution.
  * **Why not `.then()` chains?** Chaining `.then()` dynamically for an unknown number of orders in a queue is messy and hard to read compared to a simple `for...of` loop with `await`.