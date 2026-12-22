# LLD — Next.js Post Explorer

*Code-level structure showing how all 10 frontend and JavaScript concepts are implemented.*

---

## 1. Next.js App Router Folder Structure
```text
app/
├── layout.js                # Shared Navbar with <Link> (Client-side routing)
├── page.js                  # Home: Async API data fetching (GET /posts)
├── posts/
│   └── [id]/
│       └── page.js          # Dynamic Route: Fetches single post by ID
└── create/
    └── page.js              # Client Component ('use client'): Form & Validation
utils/
└── validatePost.js          # Pure JS validation helper function
```

## 2. State & Form Design (`/create/page.js`)
| State Variable | Type | Purpose |
| :--- | :--- | :--- |
| `formData` | `Object` | Holds controlled input values (`title`, `body`, `email`) |
| `errors` | `Object` | Holds field-specific validation error messages |
| `isSubmitting` | `Boolean` | Disables button and shows feedback while `POST` request runs |

## 3. Implementation Breakdown by Topic
| Concept | How It Is Implemented in Code |
| :--- | :--- |
| **Async Data Fetching from API** | `fetch('https://jsonplaceholder.typicode.com/posts')` inside an `async` function to fetch and render posts. |
| **Client-Side Routing** | Uses Next.js `<Link href="/create">` for instant page transitions and `useRouter().push('/')` after form submission. |
| **Form Handling (Controlled Inputs)** | `'use client'` component with `useState({ title: '', body: '', email: '' })`; every input binds `value` and `onChange`. |
| **Form Validation** | `validatePost(formData)` checks required fields, title length $\ge 5$, and valid email regex before calling `fetch`. |
| **JS — `async/await`** | Used with `try { const res = await fetch(...); } catch (err) { ... }` for clean, readable API calls. |
| **JS — Promises vs Callbacks** | `fetch()` returns a **Promise**, handled with `async/await` instead of nested callbacks (avoiding callback hell). |
| **JS — Closures** | Event handlers (`handleChange`, `handleSubmit`) remember and access outer component state (`formData`, `setErrors`). |
| **JS — Event Loop** | `fetch()` and `Promise` resolutions run through the browser's Microtask Queue so the UI stays responsive. |
| **JS — Hoisting** | Helper functions (`function validatePost() {}`) are declared cleanly; `const`/`let` are used everywhere to avoid `var` hoisting bugs. |
| **Frontend Deployment** | GitHub repo connected to **Vercel** (`next build`), producing a live production URL. |