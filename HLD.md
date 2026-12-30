# High-Level Design (HLD)
**Project Name:** DevList — User Directory  
**Architecture Type:** Client-Side Single Page Application (SPA)

---

## 1. System Architecture
All routing, caching, status-code validation, and UI rendering happen inside the browser. The only external communication is a read-only HTTP `GET` request to JSONPlaceholder.

```text
+-------------------------------------------------------------------+
|                   USER (Browser Window)                           |
|          Clicks links: [ Home ]  [ Users ]  [ User #1 ]           |
+---------------------------------+---------------------------------+
                                  | Changes URL Hash (#/user/999)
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
                 |                                 | HTTP Response
                 |                                 v
                 |                 +--------------------------------+
                 |                 |   HTTP STATUS CODE CHECKER     |
                 |                 |  200 -> Parse JSON & Cache     |
                 |                 |  404 -> Throw "Not Found"      |
                 |                 |  500+ -> Throw "Server Error"  |
                 |                 +---------------+----------------+
                 |                                 | Valid Data OR Error
                 v                                 v
+-------------------------------------------------------------------+
|                     DOM RENDERER (#app div)                       |
|      Injects the matching HTML view or status-specific error      |
+-------------------------------------------------------------------+
```

---

## 2. Tech Stack
* **HTML5 (`index.html`):** Contains the navigation bar (`<a href="#/...">`) and a single empty `<div id="app"></div>` container where views are rendered.
* **CSS3 (`style.css`):** Simple styling for navigation links, user cards, and error banners.
* **Vanilla JavaScript (`app.js`):** Handles hoisting startup, closure cache, async API fetching, HTTP status code handling, and hash routing.

---

## 3. HTTP Status Code Handling Map
| Status Code | Category | Meaning in DevList | App Behavior |
| :--- | :--- | :--- | :--- |
| **`200 OK`** | `2xx` Success | User(s) found and returned | Parse JSON, save to Closure Cache, render UI |
| **`400 Bad Request`** | `4xx` Client Error | Malformed request | Do not cache; display client error message |
| **`404 Not Found`** | `4xx` Client Error | User ID doesn't exist (e.g., `#/user/999`) | Do not cache; display *"User not found (404)"* |
| **`500–599`** | `5xx` Server Error | JSONPlaceholder server issue | Do not cache; display *"Server error, try again later"* |

---

## 4. Route Table
| URL Hash | View Rendered | Data Needed |
| :--- | :--- | :--- |
| `#/` (or empty) | Home Page | None |
| `#/users` | All Users List | `GET /users` (or from Closure Cache) |
| `#/user/:id` | Single User Profile | `GET /users/:id` (or from Closure Cache) |
| Any other hash | 404 Not Found View | None |

## 3. How Data Flows Through the App
Page Loads: The App Initializer runs immediately (relying on Hoisting) and attaches the router listener.

Route Matches: The Client-Side Router reads the current hash (#/users or #/users/:id).

Cache Check: The app asks the Closure Cache if user data is already stored in memory.

If yes (Cache Hit): It returns the saved data instantly—zero API wait time.

If no (Cache Miss): The Async Data Layer fetches from JSONPlaceholder, saves the response inside the Closure Cache, and returns it.

UI Updates: The view module injects the HTML for either the User List or the User Detail page into the DOM.