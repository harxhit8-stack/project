# Product Requirements Document (PRD): PulseBoard

## 1. Product Overview
**PulseBoard** is a Single Page Application (SPA) that enables engineering teams and community users to browse, inspect, submit, and manage software issues and feature requests. It communicates with a REST API and provides a fast, resilient, and validated user experience.

---

## 2. Concept Traceability Matrix
All ten core engineering concepts are directly tied to product capabilities:

| # | Concept | Product Feature / Requirement |
|---|---|---|
| 1 | **Async data fetching from API** | Live retrieval and submission of issues from a remote REST API. |
| 2 | **Client-side routing** | Seamless navigation across Dashboard, Issue Detail, Create Issue, and 404 views without full-page reloads. |
| 3 | **Form handling - controlled inputs** | Interactive "Create Issue" form where every field reflects real-time application state. |
| 4 | **Form validation** | Client-side validation preventing malformed or incomplete issue submissions with inline feedback. |
| 5 | **Frontend deployment** | Publicly accessible production build hosted on a global CDN with SPA routing support. |
| 6 | **JavaScript - async/await** | Clean, readable asynchronous workflows for all API interactions and form submissions. |
| 7 | **JavaScript - Promises vs callbacks** | Standardized Promise-based architecture replacing legacy callback-based notification/retry utilities to prevent callback hell. |
| 8 | **Side effects with `useEffect`** | Automated data fetching on route/filter changes, document title updates, and request cleanup on unmount. |
| 9 | **State management with `useState`** | Reactive local state for issue lists, filters, form inputs, validation errors, and UI statuses. |
| 10 | **Loading & error UI states** | Skeleton loaders, submission spinners, empty states, and actionable error banners with retry buttons. |

---

## 3. Target Audience & User Stories

### 3.1 Target Users
* **Contributors:** Browse open issues and submit new bug reports or feature requests.
* **Maintainers:** Filter issues by status/priority and inspect full issue details.

### 3.2 Core User Stories
* **US-01 (Browse Issues):** As a user, I want to see a list of issues fetched from the API immediately upon opening the app, with a loading indicator while data is in transit.
* **US-02 (Navigate Views):** As a user, I want to click on any issue to view its full details at `/issues/:id` and navigate back without the browser refreshing the page.
* **US-03 (Create Issue):** As a user, I want to fill out a form with Title, Category, Priority, and Description, seeing real-time character counts and instant feedback.
* **US-04 (Validate Input):** As a user, I want clear inline error messages if I try to submit an empty title or a description that is too short, so I can fix mistakes before sending data.
* **US-05 (Handle Failures):** As a user, if the network fails or the API returns an error, I want to see a clear error message with a "Retry" button instead of a blank screen.
* **US-06 (Access Anywhere):** As a user, I want to access the deployed application via a live HTTPS URL, including direct deep links like `/issues/42`.

---

## 4. Functional Requirements

### 4.1 Issue Dashboard (`/`)
* Fetches issues asynchronously from the REST API on initial mount (`useEffect` + `async/await`).
* Stores fetched issues, search query, and status filter in component state (`useState`).
* Displays a loading skeleton while fetching and an error banner with a retry trigger on failure.

### 4.2 Issue Detail View (`/issues/:id`)
* Uses client-side routing parameters (`:id`) to fetch a single issue asynchronously.
* Cancels in-flight requests if the user navigates away before completion.
* Displays a dedicated "Issue Not Found" UI for invalid IDs.

### 4.3 Create Issue Form (`/new`)
* Implements controlled inputs for `title`, `category`, `priority`, and `description`.
* Validates fields on blur and on submit:
  * **Title:** Required, 5–100 characters.
  * **Category:** Must be one of `bug`, `feature`, `docs`.
  * **Description:** Required, minimum 20 characters.
* Disables the submit button and shows a loading spinner during the `POST` request.
* Redirects to `/` upon successful creation and triggers a toast notification.

### 4.4 Legacy Utility Modernization
* Replaces legacy callback-based retry/delay utilities with Promise-based equivalents so all async flows compose cleanly with `async/await`.

---

## 5. Non-Functional Requirements
* **Performance:** Initial First Contentful Paint (FCP) under 1.5s on 4G networks.
* **Reliability:** Zero unhandled promise rejections; all network calls wrapped in `try/catch`.
* **Deployment:** Automated CI/CD deployment from `main` branch with SPA rewrite rules (`/* -> /index.html`).
* **Accessibility:** Form inputs must be linked to `<label>` elements and validation errors announced via `aria-live="polite"`.

---

## 6. Acceptance Criteria
1. Navigating between `/`, `/new`, and `/issues/:id` triggers zero full-page reloads.
2. Submitting an invalid form blocks the API call and highlights all invalid fields.
3. Simulating an offline network displays the Error UI and recovers cleanly when "Retry" is clicked after reconnecting.
4. Direct navigation to a deep link (e.g., `https://pulseboard.app/issues/12`) on the deployed site loads the app without a 404 server error.