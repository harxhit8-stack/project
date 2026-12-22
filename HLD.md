# High-Level Design (HLD): PulseBoard

## 1. System Architecture Overview
PulseBoard is a client-side Single Page Application (SPA) built with **React**, **React Router**, and **Vite**, deployed to a static CDN (Vercel/Netlify), and communicating with an external REST API over HTTPS.

```text
+-------------------------------------------------------------------+
|                        Browser (Client)                           |
|                                                                   |
|  +-----------------------+       +-----------------------------+  |
|  |  Client-Side Router   | ----> |    Page Components          |  |
|  |  (React Router v6)    |       |  (Dashboard, Detail, Form)  |  |
|  +-----------------------+       +--------------+--------------+  |
|                                                 |                 |
|                                  useState / useEffect             |
|                                                 v                 |
|  +-----------------------+       +-----------------------------+  |
|  |   UI State Layer      | <---- |   Async Service Layer       |  |
|  | (Loading/Error/Data)  |       | (async/await + Promises)    |  |
|  +-----------------------+       +--------------+--------------+  |
+-------------------------------------------------|-----------------+
                                                  | HTTPS (JSON)
                                                  v
                                   +-----------------------------+
                                   |     External REST API       |
                                   |  (GET /issues, POST /issues)|
                                   +-----------------------------+
```

---

## 2. Technology Stack
* **UI Framework:** React 18+ (Functional Components, `useState`, `useEffect`)
* **Routing:** React Router DOM v6 (`BrowserRouter`, `Routes`, `Route`)
* **Networking:** Native `fetch` API with `async/await` and `AbortController`
* **Build Tool:** Vite
* **Hosting / Deployment:** Vercel or Netlify (CDN + SPA Rewrite Rules)

---

## 3. Architectural Mapping of the 10 Concepts

### 3.1 Client-Side Routing Architecture (Concept 2)
The application uses `BrowserRouter` to intercept URL changes via the HTML5 History API:
* `/` $\rightarrow$ `DashboardPage` (Issue list + filters)
* `/issues/:id` $\rightarrow$ `IssueDetailPage` (Single issue view)
* `/new` $\rightarrow$ `CreateIssuePage` (Controlled form + validation)
* `*` $\rightarrow$ `NotFoundPage` (Fallback 404 UI)

### 3.2 State & Side-Effect Architecture (Concepts 8 & 9)
* **`useState` (Local State):** Each page owns its localized UI and domain state (`data`, `isLoading`, `error`, `formValues`, `validationErrors`).
* **`useEffect` (Side Effects):** Synchronizes React components with external systems:
  1. Triggering API fetches when a component mounts or route params (`:id`) change.
  2. Cleaning up pending network requests via `AbortController` on unmount to prevent race conditions and memory leaks.

### 3.3 Async Data Fetching & Promise Architecture (Concepts 1, 6, 7)
* **Promises vs. Callbacks (Architectural Decision):**
  * *Legacy Callback Pattern (Avoided):* Deeply nested callbacks (`fetchData(url, onSuccess, onError)`) lead to inversion of control, error-handling fragmentation, and "callback hell."
  * *Promise + `async/await` Pattern (Adopted):* All asynchronous operations (API calls, retry timers, and wrapped legacy utilities) return standard `Promise` objects consumed via `async/await` inside `try/catch/finally` blocks.
* **Service Layer Abstraction:** UI components never call `fetch` directly; they invoke typed service functions (`issueService.getAll()`, `issueService.getById(id)`, `issueService.create(payload)`).

### 3.4 UI State Machine (Concept 10)
Every data-driven view transitions deterministically across four states:

```text
  [IDLE] --(mount/trigger)--> [LOADING]
                                 |
                +----------------+----------------+
                | (2xx Response)                  | (Network/HTTP Error)
                v                                 v
            [SUCCESS]                          [ERROR] --(Retry)--> [LOADING]
```

* **Loading State:** Renders skeleton placeholders or disabled submit buttons with spinners.
* **Error State:** Renders a non-destructive error banner with the failure reason and a retry action.

### 3.5 Controlled Form & Validation Pipeline (Concepts 3 & 4)
* **Single Source of Truth:** React state (`formValues`) drives every `<input>`, `<select>`, and `<textarea>` via `value` and `onChange`.
* **Validation Layer:** A pure, synchronous validation function (`validateIssueForm(values)`) runs on field blur and form submission, returning a map of field-level errors before any API request is dispatched.

### 3.6 Frontend Deployment Pipeline (Concept 5)
```text
[Git Push to main] -> [CI Build: npm run build] -> [Static Bundle (/dist)]
                                                          |
                                                          v
                                            [Global CDN Edge Nodes]
                                            (SPA Rewrite: /* -> /index.html)
```
* **Environment Variables:** API base URLs are injected at build time (`VITE_API_BASE_URL`).
* **SPA Fallback:** All unknown server paths rewrite to `/index.html` with HTTP `200` so React Router can resolve deep links client-side.