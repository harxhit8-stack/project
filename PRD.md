# Product Requirements Document (PRD)
**Project Name:** NoteNest (Simple Personal Notes App)  
**Tech Stack:** React (Functional Components + Hooks) + `react-router-dom`  
**Core Concepts:** React Component Composition, State Management with `useState`, Side Effects with `useEffect`, Client-Side Routing

---

## 1. Project Overview (Your 30-Second Viva Pitch)
**NoteNest** is a lightweight, frontend-only React Single Page Application (SPA) where users can view, add, and read personal notes. 

It uses a simple, everyday idea so that every part of the app maps directly to one of the four core React concepts—making it effortless to understand and explain in a viva.

---

## 2. Core Features (Strictly Mapped to Your 4 Concepts)

### Feature 1: Multi-Page Navigation Without Reloading *(Client-Side Routing)*
* **What it does:** Users can switch seamlessly between three views using `react-router-dom`:
  * `/` — **Home Page** (Displays all saved notes)
  * `/add` — **Add Note Page** (Simple form to create a new note)
  * `/note/:id` — **Note Detail Page** (Displays the full content of one selected note)
* **Why it's here:** Demonstrates how React swaps components based on the URL without requesting new HTML pages from a server or losing app state.

### Feature 2: Reusable UI Building Blocks *(React Component Composition)*
* **What it does:** Uses small, reusable wrapper components—`<Layout>` and `<Card>`—that accept `props.children`.
  * `<Layout>` wraps every page with a shared Navbar and consistent page padding.
  * `<Card>` wraps individual notes and the Add Note form in a clean, styled box.
* **Why it's here:** Demonstrates **composition over inheritance** and keeps the UI modular without duplicating JSX.

### Feature 3: Interactive Notes & Form Inputs *(State Management with `useState`)*
* **What it does:**
  * Stores the main `notes` array in `App.jsx` so all pages can access it.
  * Tracks the `title` and `body` input fields inside `AddNotePage.jsx` as the user types.
* **Why it's here:** Demonstrates how React triggers automatic UI re-renders whenever state changes, and how state is lifted to a common parent.

### Feature 4: Auto-Save & Live Browser Tab Title *(Side Effects with `useEffect`)*
* **What it does:**
  1. **Sync with `localStorage`:** Whenever the `notes` state changes, `useEffect` automatically saves the updated list to the browser's `localStorage` so notes survive a page refresh.
  2. **Sync with Browser Tab:** Updates `document.title` (e.g., `"NoteNest (3 Notes)"`) whenever the note count changes.
* **Why it's here:** Demonstrates how to safely run operations *outside* React's rendering flow using dependency arrays (`[notes]`).

---

## 3. Scope & Constraints
* **100% Frontend React App:** No backend server, no database, and no external APIs—persistence is handled purely via `localStorage` inside `useEffect`.