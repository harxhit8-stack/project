# Low-Level Design (LLD)
**Project Name:** DevList — User Directory

---

## 1. Folder Structure
```text
devlist-user-directory/
├── index.html   # Nav links + single <div id="app"></div> container
├── style.css    # Clean card & layout styles
└── app.js       # All 4 concepts implemented in one easy-to-read file
```

---

## 2. Core Code Implementation (`app.js`)

```javascript
// ==========================================
// 1. HOISTING (Top-Down Entry Point)
// ==========================================
const API_BASE = "https://jsonplaceholder.typicode.com/users";
const userCache = createUserCache(); // Works because function declarations are hoisted!

// Start the app immediately at the top of the file
initApp();


// ==========================================
// 2. CLOSURES (Private In-Memory Cache)
// ==========================================
function createUserCache() {
  // Private variable: cannot be accessed directly from outside
  const cache = {};

  return {
    get(key) {
      return cache[key];
    },
    set(key, data) {
      cache[key] = data;
    },
    has(key) {
      return key in cache;
    }
  };
}


// ==========================================
// 3. ASYNC DATA FETCHING FROM API
// ==========================================
async function fetchUserData(endpoint = "") {
  const cacheKey = endpoint || "all_users";

  // Check our Closure Cache first
  if (userCache.has(cacheKey)) {
    return userCache.get(cacheKey);
  }

  const response = await fetch(`${API_BASE}${endpoint}`);
  if (!response.ok) {
    throw new Error(`HTTP Error: ${response.status}`);
  }

  const data = await response.json();
  userCache.set(cacheKey, data); // Save in private cache
  return data;
}


// ==========================================
// 4. CLIENT-SIDE ROUTING (Hash Router)
// ==========================================
function initApp() {
  window.addEventListener("hashchange", handleRoute);
  handleRoute(); // Render the initial route when page first opens
}

async function handleRoute() {
  const app = document.getElementById("app");
  const hash = window.location.hash || "#/";

  if (hash === "#/") {
    app.innerHTML = `<h1>Welcome to DevList</h1><p>Click "Users" to load the directory.</p>`;
    return;
  }

  if (hash === "#/users") {
    app.innerHTML = `<p>Loading users...</p>`;
    try {
      const users = await fetchUserData();
      app.innerHTML = users
        .map((u) => `<div class="card"><a href="#/user/${u.id}">${u.name}</a></div>`)
        .join("");
    } catch (err) {
      app.innerHTML = `<p class="error">Failed to load users: ${err.message}</p>`;
    }
    return;
  }

  if (hash.startsWith("#/user/")) {
    const id = hash.split("/")[2];
    app.innerHTML = `<p>Loading profile...</p>`;
    try {
      const user = await fetchUserData(`/${id}`);
      app.innerHTML = `
        <a href="#/users">← Back to Users</a>
        <h2>${user.name}</h2>
        <p>Email: ${user.email}</p>
        <p>Company: ${user.company.name}</p>
      `;
    } catch (err) {
      app.innerHTML = `<p class="error">User not found: ${err.message}</p>`;
    }
    return;
  }

  app.innerHTML = `<h2>404 - Page Not Found</h2><a href="#/">Go Home</a>`;
}
```

---

## 3. Function-by-Function Viva Explanation

### 1. `initApp()` *(Demonstrates Hoisting)*
* **How it works:** Attaches a `hashchange` event listener to `window` and calls `handleRoute()` once so the initial page loads. It is called at the top of `app.js` before its `function initApp()` declaration.
* **Why it is needed:** It boots up the router and lets us write clean, top-down readable code using JavaScript's function hoisting.
* **Why other functions/approaches can't be used instead:** If we wrote `const initApp = () => { ... }` (an arrow function or function expression) and called it at the top, JavaScript would throw a **`ReferenceError` (Temporal Dead Zone)** because `const` variables are not initialized during hoisting.

### 2. `createUserCache()` *(Demonstrates Closures)*
* **How it works:** Declares a local `const cache = {}` object and returns three inner methods (`get`, `set`, `has`). Even after `createUserCache()` finishes running, those inner methods "remember" and keep access to `cache` via **lexical scoping**.
* **Why it is needed:** It prevents unnecessary repeat API calls to JSONPlaceholder while keeping `cache` **private** (encapsulated).
* **Why other functions/approaches can't be used instead:** If we used a plain global variable (`window.cache = {}`), any script or bug anywhere in the app could accidentally overwrite or delete it (`cache = null`). A closure protects the data so it can only be accessed through `get`, `set`, and `has`.

### 3. `fetchUserData(endpoint)` *(Demonstrates Async Data Fetching)*
* **How it works:** Checks `userCache` first. If not cached, it uses `await fetch(...)` to request JSON from JSONPlaceholder, verifies `response.ok`, parses the JSON with `await response.json()`, saves it to the cache, and returns it.
* **Why it is needed:** Network requests take time. `async/await` lets the browser stay responsive while waiting for JSONPlaceholder to reply.
* **Why other functions/approaches can't be used instead:**
  * **Why not synchronous `XMLHttpRequest`?** Synchronous XHR freezes the entire browser tab until the API responds and is deprecated.
  * **Why not skip `if (!response.ok)`?** `fetch()` only rejects on network failure (like no internet). It does *not* throw an error on HTTP 404 or 500, so checking `response.ok` is required to catch missing users.

### 4. `handleRoute()` *(Demonstrates Client-Side Routing)*
* **How it works:** Reads `window.location.hash` (e.g., `#/users` or `#/user/2`), matches it against our routes, fetches data if needed, and updates `document.getElementById("app").innerHTML`.
* **Why it is needed:** Switches between views smoothly without reloading the browser page, which also keeps our in-memory `userCache` closure alive.
* **Why other functions/approaches can't be used instead:**
  * **Why not normal `<a href="/users.html">` links?** Normal links trigger a full page reload from the server, which destroys our JavaScript memory (wiping out `userCache`) and breaks the SPA experience.
  * **Why not `history.pushState`?** In a pure local HTML/CSS/JS setup without a backend server, refreshing the page on `/user/2` causes a 404 error. Hash routing (`#/user/2`) works 100% locally in any browser without server configuration.

---

## 4. Quick Viva Q&A
* **Q1: What is a Closure in one sentence?**
  * *Answer:* A closure is when an inner function remembers and can access variables from its outer function's scope even after the outer function has finished executing—like our `get/set` methods remembering `cache` inside `createUserCache()`.
* **Q2: Why did `API_BASE` have to be declared at the top, while `initApp()` could be declared at the bottom?**
  * *Answer:* Because `function` declarations are hoisted completely with their body, so `initApp()` works anywhere. `const API_BASE` is hoisted into the Temporal Dead Zone (TDZ), so accessing it before its declaration line would cause a `ReferenceError`.
* **Q3: Why does the cache reset if I press the browser's Refresh button?**
  * *Answer:* Because our closure stores data in RAM (in-memory). Client-side routing (`#/...`) keeps that memory alive between pages, whereas a full browser refresh restarts the JavaScript engine.