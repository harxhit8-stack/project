# HLD — Next.js Post Explorer

*A bird's-eye view of the Next.js frontend architecture and data flow.*

---

## 1. System Architecture
```text
[ User Browser ]
       │
       ▼
[ Next.js Frontend App (Deployed on Vercel) ]
       │
       ├── Client-Side Routing (next/link, useRouter)
       │     ├── /            ──► Home Page (Fetches & lists posts)
       │     ├── /posts/[id]  ──► Single Post Detail Page
       │     └── /create      ──► Controlled Form + Validation
       │
       └── Async API Layer (fetch + async/await + Promises)
             └──► Public REST API (jsonplaceholder.typicode.com)
```

## 2. User & Data Flow
1. **Browse Posts (`/`):** User opens the app → Next.js fetches posts asynchronously from the public API using `fetch` + `async/await`.
2. **Client-Side Navigation (`/posts/[id]`):** User clicks any post → Next.js `<Link>` switches views instantly in the browser without a full page reload.
3. **Create Post (`/create`):** User fills out controlled inputs → clicks Submit → client-side validation runs → if valid, an `async` `POST` request is sent via `fetch`.
4. **Redirect:** After successful submission, `useRouter().push('/')` navigates back to the Home page.

## 3. Deployment Architecture
* Code is pushed to GitHub → **Vercel** automatically runs `next build` and deploys the live frontend application.