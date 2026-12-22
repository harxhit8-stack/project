# High-Level Design (HLD): PulseBoard

## 1. System Architecture Overview
PulseBoard is a client-side Single Page Application (SPA) built with **React**, **React Router v6**, and **Vite**, deployed to a static edge CDN, and communicating with an external REST API over HTTPS.

```text
+-----------------------------------------------------------------------+
|                           Browser (Client)                            |
|                                                                       |
|  +-----------------------+          +------------------------------+  |
|  |  Client-Side Router   | -------> |       Page Components        |  |
|  |  (React Router v6)    |          | (Dashboard, Detail, Create)  |  |
|  +-----------------------+          +--------------+---------------+  |
|                                                    |                  |
|                                      useState / useEffect             |
|                                                    v                  |
|  +-----------------------+          +------------------------------+  |
|  |    UI State Layer     | <------- |     Domain Service Layer     |  |
|  | (Loading/Error/Empty) |          |      (issueService.js)       |  |
|  +-----------------------+          +--------------+---------------+  |
|                                                    |                  |
|                                                    v                  |
|                                     +------------------------------+  |
|                                     |    Core Async HTTP Client    |  |
|                                     | (apiClient + legacyAdapter)  |  |
|                                     +--------------+---------------+  |
+----------------------------------------------------|------------------+
                                                     | HTTPS (JSON)
                                                     v
                                      +------------------------------+
                                      |      External REST API       |
                                      | (GET /issues, POST /issues)  |
                                      +------------------------------+
```

---

## 2. Technology Stack
* **UI Library:** React 18+ (Functional Components, `useState`, `useEffect`)
* **Routing:** React Router DOM v6 (`BrowserRouter`, `Routes`, `Route`, `useParams`, `useNavigate`)
* **Networking:** Native `fetch` API with `async/await`, `Promise`-based retry backoff, and `AbortController`
* **Build Tool:** Vite (`import.meta.env` for build-time config)
* **Deployment:** Vercel / Netlify (Global CDN + SPA Rewrite Rules)

---

## 3. Architectural Mapping of the 10 Concepts

### 3.1 Client-Side Routing (Concept 2)
`BrowserRouter` intercepts navigation via the HTML5 History API and renders the matching route inside a shared layout (`Navbar` + `<main>`):
* `/` $\rightarrow$ `DashboardPage`
* `/issues/:id` $\rightarrow$ `IssueDetailPage`
* `/new` $\rightarrow$ `CreateIssuePage`
* `*` $\rightarrow$ `NotFoundPage`

### 3.2 Layered Async Data Fetching & `async/await` (Concepts 1 & 6)
UI components **never** call `fetch` directly. All network traffic flows through two strict layers:
1. **`apiClient.js`:** Handles base URL resolution, JSON headers, HTTP status validation (`response.ok`), `AbortSignal` propagation, and retry backoff using `async/await`.
2. **`issueService.js`:** Exposes domain-specific methods (`getAll`, `getById`, `create`) that normalize API payloads into the PulseBoard domain model (`id`, `title`, `category`, `priority`, `description`).

### 3.3 Promises vs. Callbacks Architecture (Concept 7)
* **Problem with Callbacks:** Legacy error-first callbacks (`fn(arg, (err, res) => ...)`) cause inversion of control, nested "callback hell," and fragmented error handling that cannot be caught by `try/catch`.
* **Solution (Promisification):** `legacyAdapter.js` wraps a legacy callback-based timer (`delayCallback`) into a standard `Promise` (`delayPromise`). `apiClient.js` awaits `delayPromise` between retry attempts, demonstrating seamless composition with `async/await`.

### 3.4 State Management (`useState`) & Side Effects (`useEffect`) (Concepts 8 & 9)
* **`useState`:** Owns localized, reactive UI state—avoiding unnecessary global state complexity.
  * *Dashboard:* `issues`, `searchQuery`, `priorityFilter`, `isLoading`, `error`.
  * *Detail:* `issue`, `isLoading`, `error`.
  * *Create Form:* `formValues`, `touched`, `errors`, `isSubmitting`, `submitError`.
* **`useEffect`:** Synchronizes React with external systems:
  * Triggers async fetches on mount or when `:id` changes.
  * Returns a cleanup function calling `controller.abort()` to prevent race conditions and memory leaks.
  * Syncs `document.title` with the active view.

### 3.5 Controlled Forms & Validation Pipeline (Concepts 3 & 4)
```text
User Input -> onChange -> setFormValues (useState) -> Re-render Controlled Input
User Blur  -> onBlur   -> setTouched + validateIssue() -> Inline Field Error
Form Submit -> onSubmit -> validateIssue(all) -> [Valid?] -> issueService.create()
                                                    |
                                                 [Invalid] -> Block API & Show Errors
```
* **Pure Validation:** `validateIssue.js` is a deterministic, side-effect-free function shared by both `onBlur` and `onSubmit` handlers.

### 3.6 Deterministic UI State Machine (Concept 10)
Every async view explicitly handles all four states so the user never sees a blank or frozen screen:
1. **Loading:** Renders `<LoadingSpinner />` (or disabled button with spinner on form submit).
2. **Error:** Renders `<ErrorBanner message={error} onRetry={...} />`.
3. **Empty:** Renders a helpful empty-state message when filters match zero issues.
4. **Success:** Renders the live data.

### 3.7 Frontend Deployment Pipeline (Concept 5)
```text
Git Push (main) -> CI Pipeline -> npm ci && npm run build -> /dist Static Assets
                                                                    |
                                                                    v
                                                       CDN Edge Distribution
                                                   (Rewrite: /(.*) -> /index.html)
```
* **SPA Rewrite Rule:** Ensures direct browser requests to `/issues/42` or `/new` return `/index.html` (HTTP 200) so React Router can resolve the route client-side.
* **Environment Isolation:** `VITE_API_BASE_URL` separates staging and production API endpoints without code changes.