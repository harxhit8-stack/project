# Product Requirements Document (PRD)
**Project Name:** DevList — User Directory  
**Tech Stack:** HTML, CSS, Vanilla JavaScript (100% Frontend Only)  
**External API:** JSONPlaceholder (`https://jsonplaceholder.typicode.com/users`)  
**Core Concepts:** Async Data Fetching, Client-Side Routing, JavaScript Closures, JavaScript Hoisting

---

## 1. Project Overview (Your 30-Second Viva Pitch)
**DevList** is a lightweight Single Page Application (SPA) built with Vanilla JavaScript that displays a directory of users fetched from the **JSONPlaceholder** API. 

Users can switch between the **Home** page, **Users List** page, and individual **User Profile** pages without the browser ever reloading. Behind the scenes, it uses a **Closure** to privately cache fetched API data, and uses **Hoisting** to organize the app's startup cleanly.

---

## 2. Core Features (Strictly Mapped to Your 4 Concepts)

### Feature 1: Multi-View Navigation *(Client-Side Routing)*
* **What it does:** Lets the user navigate between three views using URL hashes:
  * `#/` — Home / Welcome view
  * `#/users` — List of all 10 users
  * `#/user/1` — Detailed profile for a specific user (Name, Email, Company, City)
* **Why it's here:** Demonstrates how a Single Page Application changes screens by listening to URL changes and updating the DOM, without requesting new HTML files from a server.

### Feature 2: Live User Loading *(Async Data Fetching from API)*
* **What it does:** Fetches real JSON data from `https://jsonplaceholder.typicode.com/users` using `fetch()` and `async/await`.
* **States Displayed:** Shows a `"Loading..."` message while waiting, the user cards on success, or an error message if the network fails.
* **Why it's here:** Demonstrates non-blocking HTTP requests and safe `try / catch` error handling.

### Feature 3: Private API Data Cache *(JavaScript Closures)*
* **What it does:** When the user visits `#/users` or `#/user/1` a second time, the app loads the data **instantly from memory** instead of calling the JSONPlaceholder API again.
* **Why it's here:** Uses a closure (`createUserCache`) to keep the `cache` object completely private so no other code can accidentally overwrite or corrupt it.

### Feature 4: Clean Top-Down Initialization *(JavaScript Hoisting)*
* **What it does:** The entry point (`initApp()`) is called at the very top of `app.js` so anyone reading the file immediately sees how the app starts, while the actual `function initApp()` declaration lives further down.
* **Why it's here:** Demonstrates how JavaScript hoists `function` declarations to the top of their scope, while `const`/`let` variables stay in the Temporal Dead Zone (TDZ) until declared.

---

## 3. Scope & Constraints
* **100% Frontend Only:** Built with only `index.html`, `style.css`, and `app.js`.
* **Strictly Focused:** No backend server, no database, no forms, and no external libraries.