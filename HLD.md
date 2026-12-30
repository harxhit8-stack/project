# High-Level Design (HLD)
**Project Name:** DevList — User Directory  
**Architecture Type:** Client-Side Single Page Application (SPA)

---

## 1. System Architecture
All routing, caching, and UI rendering happen inside the browser. The only external communication is a read-only HTTP `GET` request to JSONPlaceholder.

```text
+-------------------------------------------------------------------+
|                   USER (Browser Window)                           |
|          Clicks links: [ Home ]  [ Users ]  [ User #1 ]           |
+---------------------------------+---------------------------------+
                                  | Changes URL Hash (#/users)
                                  v
+-------------------------------------------------------------------+
|                 CLIENT-SIDE ROUTER (handleRoute)                  |
|          Listens to `hashchange` & reads `location.hash`          |
+---------------------------------+---------------------------------+
                                  | Needs user data
                                  v
+-------------------------------------------------------------------+
|               PRIVATE CACHE CLOSURE (userCache)                   |
|        Checks private `cache` object in lexical scope             |
+----------------+---------------------------------+----------------+
                 | Cache HIT                       | Cache MISS
                 | (Instant return)                v
                 |                 +--------------------------------+
                 |                 | ASYNC DATA FETCHER (fetch API) |
                 |                 +---------------+----------------+
                 |                                 | HTTP GET
                 |                                 v
                 |                 +--------------------------------+
                 |                 |      JSONPlaceholder API       |
                 |                 |  (/users or /users/:id)        |
                 |                 +---------------+----------------+
                 |                                 | JSON Response
                 |                                 | (Saved to Cache)
                 v                                 v
+-------------------------------------------------------------------+
|                     DOM RENDERER (#app div)                       |
|           Injects the matching HTML view into the page            |
+-------------------------------------------------------------------+
```

---

## 2. Tech Stack
* **HTML5 (`index.html`):** Contains the navigation bar (`<a href="#/...">`) and a single empty `<div id="app"></div>` container where views are rendered.
* **CSS3 (`style.css`):** Simple styling for navigation links and user cards.
* **Vanilla JavaScript (`app.js`):** Handles hoisting startup, closure cache, async API fetching, and hash routing.

---

## 3. Route Table
| URL Hash | View Rendered | Data Needed |
| :--- | :--- | :--- |
| `#/` (or empty) | Home Page | None |
| `#/users` | All Users List | `GET /users` (or from Closure Cache) |
| `#/user/:id` | Single User Profile | `GET /users/:id` (or from Closure Cache) |
| Any other hash | 404 Not Found View | None |