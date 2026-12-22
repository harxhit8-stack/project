# Product Requirements Document (PRD): PulseBoard

## 1. Product Overview
**PulseBoard** is a Single Page Application (SPA) that enables engineering teams and contributors to browse, filter, inspect, and submit software issues and feature requests. It communicates with a REST API and delivers a resilient, validated, and accessible user experience.

---

## 2. Concept Traceability Matrix
All ten core engineering concepts are mapped directly to product requirements and verified across the HLD and LLD:

| # | Concept | Product Feature / Requirement |
|---|---|---|
| 1 | **Async data fetching from API** | Live `GET` and `POST` communication with a remote REST API via a dedicated service layer. |
| 2 | **Client-side routing** | Instant navigation across Dashboard (`/`), Issue Detail (`/issues/:id`), Create Issue (`/new`), and 404 (`*`) views without full-page reloads. |
| 3 | **Form handling - controlled inputs** | Interactive "Create Issue" form where `title`, `category`, `priority`, and `description` are bound to React state with live character counts. |
| 4 | **Form validation** | Client-side validation on field blur and form submit, blocking invalid API requests and showing inline field-level errors. |
| 5 | **Frontend deployment** | Production static bundle deployed to a global CDN with environment variables and SPA fallback rewrite rules. |
| 6 | **JavaScript - async/await** | Readable, sequential asynchronous logic with structured `try/catch/finally` error handling for all network operations. |
| 7 | **JavaScript - Promises vs callbacks** | Modern Promise-based retry/delay utility replacing legacy callback-based timers to eliminate callback hell and enable `async/await` composition. |
| 8 | **Side effects with `useEffect`** | Automated data fetching on mount/route-param changes, dynamic `document.title` updates, and `AbortController` cleanup on unmount. |
| 9 | **State management with `useState`** | Reactive local state for fetched issues, search/priority filters, controlled form fields, touched/error maps, and UI statuses. |
| 10 | **Loading & error UI states** | Loading indicators, empty-result states, disabled submit buttons with spinners, and actionable error banners with "Retry" triggers. |

---

## 3. Target Audience & User Stories

### 3.1 Target Users
* **Contributors:** Browse existing issues, search/filter by priority, and submit new bug reports or feature requests.
* **Maintainers:** Inspect individual issue details via shareable deep links (`/issues/:id`).

### 3.2 Core User Stories
* **US-01 (Browse & Filter Issues):** As a user, I want to view issues fetched asynchronously on load and filter them by keyword or priority, seeing a loading state while data is in transit.
* **US-02 (Deep-Link Navigation):** As a user, I want to click any issue to inspect it at `/issues/:id` without a page reload, and share that URL directly.
* **US-03 (Create Issue):** As a user, I want to fill out a form with Title, Category, Priority, and Description, seeing real-time character counts as I type.
* **US-04 (Inline Validation):** As a user, I want immediate validation feedback when I leave a field (`onBlur`) or click Submit (`onSubmit`), preventing incomplete submissions.
* **US-05 (Graceful Failure & Recovery):** As a user, if the network drops or the API returns an error, I want to see a clear error banner with a "Retry" button instead of a broken screen.
* **US-06 (Production Access):** As a user, I want to access the deployed app over HTTPS, including refreshing directly on `/new` or `/issues/42` without hitting a server 404.

---

## 4. Functional Requirements

### 4.1 Issue Dashboard (`/`)
* Fetches issues asynchronously on mount via `useEffect` and `async/await`.
* Manages `issues`, `searchQuery`, `priorityFilter`, `isLoading`, and `error` using `useState`.
* Cancels in-flight requests on unmount using `AbortController`.
* Renders distinct UI states for **Loading**, **Error (with Retry)**, **Empty Filter Results**, and **Data**.

### 4.2 Issue Detail View (`/issues/:id`)
* Reads `:id` from client-side route parameters and fetches the corresponding issue asynchronously.
* Updates `document.title` with the issue title via `useEffect`.
* Displays a dedicated error/not-found state if the issue ID does not exist or the request fails.

### 4.3 Create Issue Form (`/new`)
* Implements controlled inputs for:
  * **Title** (`text`): Required, 5–100 characters. Displays live `X / 100` character counter.
  * **Category** (`select`): Must be one of `bug`, `feature`, `docs`.
  * **Priority** (`select`): Must be one of `low`, `medium`, `high`.
  * **Description** (`textarea`): Required, minimum 20 characters. Displays live character counter.
* Validates individual fields on blur (`touched` state) and all fields on submit.
* Disables the submit button and displays a loading label during the `POST` request.
* Redirects to `/` upon success; displays an inline submission error banner on failure.

### 4.4 Resilient Async Utility (Promises vs. Callbacks)
* Wraps a legacy callback-based delay utility into a standard `Promise` (`delayPromise`) so the API client can perform clean `async/await` retry backoff on transient network failures.

---

## 5. Non-Functional Requirements
* **Performance:** First Contentful Paint (FCP) under 1.5s on standard 4G connections.
* **Reliability:** Zero unhandled promise rejections; all async calls wrapped in `try/catch/finally` with `AbortError` filtering.
* **Accessibility:** All form controls paired with `<label htmlFor>`, `aria-invalid` attributes on errored fields, and `aria-live="polite"` error messages.
* **Deployment:** Automated static build (`vite build`) deployed to a CDN with `/* -> /index.html` SPA rewrite rules and `VITE_API_BASE_URL` environment configuration.

---

## 6. Acceptance Criteria
1. Navigating between `/`, `/issues/:id`, and `/new` triggers zero full-page browser reloads.
2. Submitting an invalid form blocks the `POST` request and displays field-specific inline errors.
3. Unmounting a page mid-request aborts the fetch without triggering state updates on an unmounted component.
4. Refreshing the browser on a deployed deep link (e.g., `/issues/5`) resolves cleanly to `IssueDetailPage`.