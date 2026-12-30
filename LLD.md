# Low-Level Design (LLD)

**Project Name:** DevList — User Directory

## 1. Folder Structure

```text
devlist-user-directory/
├── index.html   # Nav links + single <div id="app"></div> container
├── style.css    # Clean card & layout styles
└── app.js       # All 5 concepts implemented in one easy-to-read file
```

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
// 3. HTTP STATUS CODE HANDLER
// ==========================================
function validateHttpResponse(response) {
  if (response.status === 200) {
    return; // 200 OK -> Safe to parse JSON
  }
  if (response.status === 404) {
    throw new Error("404 Not Found: That user does not exist.");
  }
  if (response.status >= 400 && response.status < 500) {
    throw new Error(`Client Error (${response.status}): Invalid request.`);
  }
  if (response.status >= 500) {
    throw new Error(`Server Error (${response.status}): API is currently down. Try again later.`);
  }
  if (!response.ok) {
    throw new Error(`Unexpected HTTP Error (${response.status}).`);
  }
}


// ==========================================
// 4. ASYNC DATA FETCHING FROM API
// ==========================================
async function fetchUserData(endpoint = "") {
  const cacheKey = endpoint || "all_users";

  // Check our Closure Cache first
  if (userCache.has(cacheKey)) {
    return userCache.get(cacheKey);
  }

  const response = await fetch(`${API_BASE}${endpoint}`);

  // Validate HTTP status code BEFORE parsing JSON or caching
  validateHttpResponse(response);

  const data = await response.json();
  userCache.set(cacheKey, data); // Only cache valid 200 OK responses!
  return data;
}


// ==========================================
// 5. CLIENT-SIDE ROUTING (Hash Router)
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
      app.innerHTML = `<p class="error">${err.message}</p>`;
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
      app.innerHTML = `<p class="error">${err.message}</p><a href="#/users">← Back to Users</a>`;
    }
    return;
  }

  app.innerHTML = `<h2>404 - Page Not Found</h2><a href="#/">Go Home</a>`;
}
```

## 3. Function-by-Function Viva Explanation

### 1. `initApp()` *(Demonstrates Hoisting)*
* **How it works:** Attaches a `hashchange` event listener to `window` and calls `handleRoute()` once so the initial page loads. It is called at the top of `app.js` before its `function initApp()` declaration.
* **Why it is needed:** It boots up the router and lets us write clean, top-down readable code using JavaScript's function hoisting.
* **Why other functions/approaches can't be used instead:** If we wrote `const initApp = () => { ... }` and called it at the top, JavaScript would throw a **`ReferenceError` (Temporal Dead Zone)** because `const` variables are not initialized during hoisting.

### 2. `createUserCache()` *(Demonstrates Closures)*
* **How it works:** Declares a local `const cache = {}` object and returns three inner methods (`get`, `set`, `has`). Even after `createUserCache()` finishes running, those inner methods "remember" and keep access to `cache` via **lexical scoping**.
* **Why it is needed:** It prevents unnecessary repeat API calls to JSONPlaceholder while keeping `cache` **private** (encapsulated).
* **Why other functions/approaches can't be used instead:** A plain global variable (`window.cache = {}`) can be accidentally overwritten or deleted by any code in the app. A closure protects the data.

### 3. `validateHttpResponse(response)` *(Demonstrates HTTP Status Codes Used Correctly)*
* **How it works:** Checks `response.status` right after `fetch()` resolves. If it is `200`, it lets execution continue. If it is `404`, `4xx`, or `5xx`, it throws a clear, status-specific `Error`.
* **Why it is needed:** `fetch()` **only rejects on network failures** (like no internet). If the API returns `404 Not Found` (e.g., `#/user/999`) or `500 Server Error`, `fetch()` still resolves normally! Without this function, our app would try to render an empty `{}` object as a user profile and even save that broken data into our Closure Cache.
* **Why other functions/approaches can't be used instead:**
  * **Why not just rely on `try/catch` around `fetch()`?** Because `try/catch` alone will **not** catch HTTP `404` or `500` errors from `fetch()`. You must manually inspect `response.status` or `response.ok` and `throw` an error.
  * **Why not only check `if (!response.ok)`?** `response.ok` only tells you *true* (`200–299`) or *false*. Checking specific `response.status` codes (`404` vs `500`) lets you tell the user *why* it failed—whether the user ID doesn't exist (`404`) or the server is down (`500`).

### 4. `fetchUserData(endpoint)` *(Demonstrates Async Data Fetching)*
* **How it works:** Checks `userCache` first. If not cached, it uses `await fetch(...)`, calls `validateHttpResponse(response)`, parses the JSON with `await response.json()`, saves it to the cache, and returns it.
* **Why it is needed:** Network requests take time. `async/await` lets the browser stay responsive while waiting for JSONPlaceholder to reply.
* **Why other functions/approaches can't be used instead:** Synchronous `XMLHttpRequest` freezes the entire browser tab and is deprecated.

### 5. `handleRoute()` *(Demonstrates Client-Side Routing)*
* **How it works:** Reads `window.location.hash` (e.g., `#/users` or `#/user/2`), matches it against our routes, fetches data if needed, and updates `document.getElementById("app").innerHTML`.
* **Why it is needed:** Switches between views smoothly without reloading the browser page, which keeps our in-memory `userCache` closure alive.
* **Why other functions/approaches can't be used instead:** Normal `<a href="/users.html">` links trigger a full page reload, wiping out `userCache`. `history.pushState` causes 404 errors on refresh in a pure local frontend setup without a server.

## 4. Quick Viva Q&A

* **Q1: Why doesn't `try/catch` automatically catch a `404` error when using `fetch()`?**
  * *Answer:* Because in the Fetch API, a `404` or `500` is still a valid HTTP response from the server, so the Promise **resolves**. `fetch()` only rejects on actual network failures (like offline mode or DNS failure). That's why we check `response.status` inside `validateHttpResponse()`.
* **Q2: What is the difference between `4xx` and `5xx` status codes?**
  * *Answer:* `4xx` (like `400`, `404`) means a **client-side error**—the request was bad or the requested user doesn't exist. `5xx` (like `500`, `503`) means a **server-side error**—the request was fine, but the API server failed.
* **Q3: Why do we call `validateHttpResponse(response)` *before* `userCache.set()`?**
  * *Answer:* So we never cache broken or empty error responses (like a `404` `{}` object). Only valid `200 OK` data gets saved in the Closure Cache.