# PRD (Product Requirements Document)

## 1. Project Overview
A simple, responsive React frontend application built to demonstrate core frontend concepts: controlled forms, validation, state, side effects, UI states, async JavaScript, and deployment.

## 2. Core Features (Strictly from Rubric)
- **Form Handling (Controlled Inputs):** All form fields (`name`, `email`, `message`) are controlled by React state.
- **Form Validation:** Client-side checks (empty fields, email format) with clear error messages before submission.
- **Loading & Error UI States:** Visual feedback while async operations run (`Loading...`) and when something fails (`Error` message with retry option).
- **State Management (`useState`):** Stores input values, validation errors, submitted data, loading flag, and error flag.
- **Side Effects (`useEffect`):** Runs tasks like reading/saving data in `localStorage` or simulating an initial data load when the component mounts.
- **React Component Composition:** UI is split into small, reusable components (`Header`, `Form`, `InputField`, `StatusMessage`, `Footer`).
- **Responsive Layout & Styling:** Works smoothly on mobile, tablet, and desktop using CSS Flexbox/Grid and media queries.
- **Async JavaScript:** Uses `async/await` and `Promises` (instead of nested callbacks) to simulate form submission and data loading.
- **Frontend Deployment:** Built and deployed live on Vercel / GitHub Pages.

## 3. Non-Goals
- No backend server, database, or external API server. Everything runs in the browser.