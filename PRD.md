# PRD — Next.js Post Explorer

**Idea:** A simple **Post Explorer** web app built with **Next.js** where users browse posts fetched from a public API, navigate between pages using client-side routing, and submit a new post via a validated controlled form.

**Scope:** Strictly covers the 10 specified frontend concepts.

---

## 1. Objective
Build a lightweight, frontend-only Next.js application that fetches posts from a public REST API (`JSONPlaceholder`), supports instant client-side navigation, and allows users to create posts with clean form validation.

## 2. Target Users
* **End Users:** Anyone browsing posts, viewing post details, or submitting a new post.
* **Evaluators / Teachers:** Reviewing Next.js architecture, form handling, async API calls, and core JavaScript concepts.

## 3. Core Features (Mapped to Your 10 Topics)
1. **Async Data Fetching from API:** Fetches posts from `https://jsonplaceholder.typicode.com/posts` using `fetch` and `async/await`.
2. **Client-Side Routing:** Smooth navigation between Home (`/`), Post Details (`/posts/[id]`), and Create Post (`/create`) without full page reloads using Next.js `<Link>` and `useRouter`.
3. **Form Handling — Controlled Inputs:** The "Create Post" form (`title`, `body`, `email`) is controlled by React state (`value` + `onChange`).
4. **Form Validation:** Checks for empty fields, minimum title length, and valid email format before submission.
5. **JavaScript Core Concepts:** Cleanly demonstrates `async/await`, `Promises vs callbacks`, `Closures`, `Event loop`, and `Hoisting` in the frontend code.
6. **Frontend Deployment:** Hosted live on **Vercel** with a public URL.

## 4. Non-Goals
* No custom backend server or database (uses public `JSONPlaceholder` API).