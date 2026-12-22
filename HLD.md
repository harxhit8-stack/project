# HLD (High-Level Design)

## 1. Architecture Overview
A client-side Single Page Application (SPA) built with React. All logic, state, validation, and rendering happen directly in the browser.
[ User ]
│
▼
[ App (Root Component) ]
├── [ Header ]
├── [ Main Container (Responsive Layout) ]
│      ├── [ Form Component ] ──► Controlled Inputs + Validation
│      └── [ StatusMessage ]  ──► Loading / Error / Success UI
└── [ Footer ]
## 2. Data & Execution Flow
1. **Mount:** `App` renders → `useEffect` triggers an `async/await` Promise to load initial data.
2. **Loading State:** UI shows a loading indicator until the Promise resolves.
3. **User Input:** Typing triggers `onChange` → updates `useState` (Controlled Input).
4. **Validation & Submit:** On submit, validation runs. If valid, an `async` submit handler runs inside the JavaScript Event Loop.
5. **UI Update:** State updates to show either Success or Error UI.

## 3. Deployment
- Code pushed to GitHub → deployed as a static frontend build on **Vercel**.