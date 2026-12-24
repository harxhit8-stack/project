# Low-Level Design (LLD)
**Project Name:** Async Café

---

## 1. Folder Structure
```text
async-cafe/
├── src/
│   ├── services/
│   │   └── coffeeService.js   # Pure JS functions (Callbacks, Promises, async/await)
│   ├── components/
│   │   ├── MenuBoard.jsx      # async/await + useEffect (mount)
│   │   ├── OrderSimulator.jsx # Callbacks vs. Promises UI
│   │   └── CafeTimer.jsx      # useEffect with cleanup
│   ├── App.jsx                # Root component + useEffect (dependency)
│   └── main.jsx               # Entry point
└── package.json
```

---

## 2. State Design
* **`App.jsx`:**
  * `completedOrders` (Number, default `0`): Tracks total finished orders.
  * `showTimer` (Boolean, default `true`): Toggles `CafeTimer` to test `useEffect` cleanup.
* **`MenuBoard.jsx`:**
  * `items` (Array, default `[]`): Stores fetched menu items.
  * `isLoading` (Boolean, default `false`): Controls loading indicator.
  * `error` (String | null, default `null`): Stores error message if API fails.
* **`OrderSimulator.jsx`:**
  * `logs` (Array of Strings, default `[]`): Displays step-by-step order progress.
* **`CafeTimer.jsx`:**
  * `seconds` (Number, default `0`): Counts how long the café has been open.

---

## 3. Core Logic & Implementation Details

### A. Callbacks vs. Promises (`coffeeService.js`)

**1. The Callback Way (Nested / "Callback Hell")**
```javascript
export function orderWithCallbacks(addLog, onComplete) {
  setTimeout(() => {
    addLog("1. Order received (Callback)");
    setTimeout(() => {
      addLog("2. Coffee brewed (Callback)");
      setTimeout(() => {
        addLog("3. Coffee served! (Callback)");
        onComplete();
      }, 1000);
    }, 1000);
  }, 1000);
}
```
* *Why it's bad:* Deeply nested, hard to read, and every single step needs its own error handling.

**2. The Promise Way (Flat & Readable)**
```javascript
const delay = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

export function orderWithPromises(addLog, onComplete) {
  delay(1000)
    .then(() => {
      addLog("1. Order received (Promise)");
      return delay(1000);
    })
    .then(() => {
      addLog("2. Coffee brewed (Promise)");
      return delay(1000);
    })
    .then(() => {
      addLog("3. Coffee served! (Promise)");
      onComplete();
    })
    .catch((err) => {
      addLog("Error: " + err.message); // Single centralized error handler!
    });
}
```
* *Why it's better:* Flat chaining (`.then()`), easy to read, and one `.catch()` handles errors from *any* step.

---

### B. `async/await` with `try/catch/finally` (`MenuBoard.jsx`)
```javascript
const fetchMenu = async () => {
  setIsLoading(true);
  setError(null);

  try {
    const response = await fetch("https://api.sampleapis.com/coffee/hot");
    if (!response.ok) {
      throw new Error("Failed to fetch menu");
    }
    const data = await response.json();
    setItems(data.slice(0, 5)); // Show top 5 items
  } catch (err) {
    setError(err.message);
  } finally {
    setIsLoading(false); // Always runs, whether success or error
  }
};
```

---

### C. Side Effects with `useEffect`

**1. Run Once on Mount (`MenuBoard.jsx`)**
```javascript
useEffect(() => {
  fetchMenu();
}, []); // Empty array = run only once when component loads
```

**2. Run When Specific State Changes (`App.jsx`)**
```javascript
useEffect(() => {
  document.title = `Async Café (${completedOrders} Orders)`;
}, [completedOrders]); // Runs only when `completedOrders` changes
```

**3. Cleanup Function to Prevent Memory Leaks (`CafeTimer.jsx`)**
```javascript
useEffect(() => {
  const timerId = setInterval(() => {
    setSeconds((prev) => prev + 1);
  }, 1000);

  // Cleanup function: runs when component unmounts
  return () => {
    clearInterval(timerId);
  };
}, []);
```

---

## 4. Error Handling & Edge Cases
1. **Network Failure:** Handled inside `try/catch` in `fetchMenu()`. The app sets the `error` state and displays a "Retry" button instead of crashing.
2. **Non-200 HTTP Responses:** `fetch()` does not reject on 404 or 500 errors, so we explicitly check `if (!response.ok) throw new Error(...)`.
3. **Memory Leak on Unmount:** If the user hides `CafeTimer`, the `return () => clearInterval(timerId)` cleanup stops the timer immediately.

---

## 5. AI Viva Preparation (Likely Questions & Simple Answers)

* **Q1: Why are Promises better than Callbacks?**
  * *Answer:* Callbacks lead to deeply nested code ("Callback Hell") and scattered error handling. Promises keep code flat with `.then()` chaining and give us one centralized `.catch()` for errors.
* **Q2: What is `async/await`? Does it replace Promises?**
  * *Answer:* No, `async/await` is built *on top* of Promises (syntactic sugar). It lets us write asynchronous code that looks synchronous and use standard `try/catch` blocks for errors.
* **Q3: Why can't we make the `useEffect` callback function itself `async`?**
  * *Answer:* Because an `async` function always returns a Promise, but `useEffect` expects either nothing or a **cleanup function**. So we define the `async` function *inside* `useEffect` and call it.
* **Q4: What does the dependency array `[]` in `useEffect` do?**
  * *Answer:* An empty array `[]` runs the effect once on mount. Adding a variable like `[completedOrders]` runs it on mount and whenever that variable changes. Omitting it runs it after *every* render.
* **Q5: Why did you use a cleanup function in `CafeTimer`?**
  * *Answer:* To clear the `setInterval` when the component unmounts. Without it, the timer would keep running in the background, causing a memory leak.
  