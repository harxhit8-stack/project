# HLD — High-Level Design

*A bird's-eye view of how the frontend system works.*

## 1. System Architecture
```
[ User Browser (Desktop / Mobile) ]
                │
                ▼
     [ Deployed React SPA ]   (Vercel / Netlify)
                │
     ┌──────────┴──────────┐
     ▼                     ▼
[ UI Layer ]         [ Async / Logic Layer ]
• Header             • useEffect (Side Effects)
• Form + Validation  • async/await & Promises
• Loading / Error UI • Event Loop & Closures
```

## 2. Key Architectural Decisions
* **Single Page Application (SPA):** Uses React to update only changed UI parts without full page reloads.
* **Component Composition:** UI is split into small, reusable components that pass data down via `props`.
* **Unidirectional Data Flow:** State lives in the parent/relevant component and flows downward; user actions trigger state updates upward.
* **Responsive First:** Layouts use CSS Flexbox/Grid and media queries so they work on any screen size.
* **Automated Deployment:** Pushing code to GitHub triggers an automatic build (`npm run build`) and live deployment...