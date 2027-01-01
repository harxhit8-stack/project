# Low-Level Design (LLD)
**Project Name:** NoteNest

---

## 1. Folder Structure
```text
notenest/
├── src/
│   ├── components/
│   │   ├── Layout.jsx        # Composition wrapper (Navbar + {children})
│   │   └── Card.jsx          # Reusable styled box ({children})
│   ├── pages/
│   │   ├── HomePage.jsx      # Displays list of notes
│   │   ├── AddNotePage.jsx   # Form with local useState + useNavigate()
│   │   └── NoteDetailPage.jsx# Reads URL :id with useParams()
│   ├── App.jsx               # Root state (useState), side effects (useEffect), Routes
│   └── main.jsx              # Entry point
└── package.json
```

---

## 2. Core Code Implementation

### A. Component Composition (`Layout.jsx` & `Card.jsx`)
```jsx
// components/Layout.jsx
import { Link } from "react-router-dom";

export default function Layout({ children }) {
  return (
    <div className="app-shell">
      <nav className="navbar">
        <Link to="/">NoteNest</Link>
        <Link to="/add">+ Add Note</Link>
      </nav>
      <main className="content">{children}</main>
    </div>
  );
}

// components/Card.jsx
export default function Card({ children }) {
  return <div className="card-box">{children}</div>;
}
```

### B. State, Side Effects & Routing (`App.jsx`)
```jsx
import { useState, useEffect } from "react";
import { BrowserRouter, Routes, Route } from "react-router-dom";
import Layout from "./components/Layout";
import HomePage from "./pages/HomePage";
import AddNotePage from "./pages/AddNotePage";
import NoteDetailPage from "./pages/NoteDetailPage";

export default function App() {
  // 1. useState with lazy initializer to load saved notes once
  const [notes, setNotes] = useState(() => {
    const saved = localStorage.getItem("notenest_notes");
    return saved ? JSON.parse(saved) : [];
  });

  // 2. useEffect: Side effects synced to [notes]
  useEffect(() => {
    localStorage.setItem("notenest_notes", JSON.stringify(notes));
    document.title = `NoteNest (${notes.length} Notes)`;
  }, [notes]);

  const addNote = (newNote) => {
    setNotes((prevNotes) => [newNote, ...prevNotes]);
  };

  // 3. Client-Side Routing + Component Composition
  return (
    <BrowserRouter>
      <Layout>
        <Routes>
          <Route path="/" element={<HomePage notes={notes} />} />
          <Route path="/add" element={<AddNotePage onAddNote={addNote} />} />
          <Route path="/note/:id" element={<NoteDetailPage notes={notes} />} />
        </Routes>
      </Layout>
    </BrowserRouter>
  );
}
```

### C. Local State & Programmatic Navigation (`AddNotePage.jsx`)
```jsx
import { useState } from "react";
import { useNavigate } from "react-router-dom";
import Card from "../components/Card";

export default function AddNotePage({ onAddNote }) {
  const [title, setTitle] = useState("");
  const [body, setBody] = useState("");
  const navigate = useNavigate();

  const handleSubmit = (e) => {
    e.preventDefault();
    if (!title.trim()) return;

    onAddNote({ id: String(Date.now()), title, body });
    navigate("/"); // Redirect to Home without page reload
  };

  return (
    <Card>
      <form onSubmit={handleSubmit}>
        <input value={title} onChange={(e) => setTitle(e.target.value)} placeholder="Title" />
        <textarea value={body} onChange={(e) => setBody(e.target.value)} placeholder="Write note..." />
        <button type="submit">Save Note</button>
      </form>
    </Card>
  );
}
```

### D. Dynamic Route Parameters (`NoteDetailPage.jsx`)
```jsx
import { useParams, Link } from "react-router-dom";
import Card from "../components/Card";

export default function NoteDetailPage({ notes }) {
  const { id } = useParams();
  const note = notes.find((n) => n.id === id);

  if (!note) return <Card><p>Note not found.</p><Link to="/">Go Back</Link></Card>;

  return (
    <Card>
      <h2>{note.title}</h2>
      <p>{note.body}</p>
      <Link to="/">← Back to All Notes</Link>
    </Card>
  );
}
```

---

## 3. Function & Hook Deep Dive (Why This Function, Not Another?)

### 1. `useState` & `setNotes((prev) => ...)` *(State Management)*
* **How it works:** Holds reactive data (`notes`, `title`, `body`) and tells React to re-render the UI whenever the setter function is called.
* **Why it is needed:** React only updates the screen when state or props change. Using the functional updater `prevNotes => [newNote, ...prevNotes]` ensures we always build on the latest state without mutating the original array.
* **Why other approaches can't be used instead:**
  * **Why not a normal `let notes = []` variable?** Changing a normal variable does **not** trigger a React re-render, and the variable gets reset back to `[]` on every re-render.
  * **Why not `notes.push(newNote)`?** `.push()` mutates the existing array in place. React compares state by reference—if the array reference stays the same, React thinks nothing changed and skips re-rendering.

### 2. `useEffect(..., [notes])` *(Side Effects)*
* **How it works:** Runs after React finishes painting the UI, and only re-runs when the `notes` dependency changes.
* **Why it is needed:** Writing to `localStorage` and changing `document.title` are **side effects** (interacting with the browser outside React's component tree).
* **Why other approaches can't be used instead:**
  * **Why not put `localStorage.setItem()` directly inside the component body (during render)?** Rendering must stay pure and fast. Running side effects directly in render causes them to fire unnecessarily on every single render and can cause bugs in React Strict Mode.
  * **Why not omit the `[notes]` dependency array?** Without `[notes]`, `useEffect` would run after *every* render—even when unrelated UI updates happen. With `[]` (empty array), it would only run once on mount and never save newly added notes.

### 3. `Layout({ children })` & `Card({ children })` *(Component Composition)*
* **How it works:** Uses React's built-in `children` prop so any JSX placed between `<Card>...</Card>` is automatically rendered inside the styled container.
* **Why it is needed:** Eliminates duplicated layout and styling code across `HomePage`, `AddNotePage`, and `NoteDetailPage`.
* **Why other approaches can't be used instead:**
  * **Why not copy-paste the Navbar into every page?** If you need to add a new nav link later, you would have to edit every page file manually.
  * **Why not JavaScript class inheritance (`class HomePage extends Layout`)?** React strongly favors **composition over inheritance** because UI components combine in flexible ways that rigid class hierarchies make hard to maintain.

### 4. `<Link to="...">` & `useNavigate()` *(Client-Side Routing)*
* **How it works:** `<Link>` intercepts clicks and updates the browser URL via the History API so React Router swaps the component instantly. `useNavigate()` does the same thing programmatically after a form submits.
* **Why it is needed:** Keeps navigation instant and preserves our in-memory React state.
* **Why other functions/tags can't be used instead:**
  * **Why not a standard HTML `<a href="/add">` tag or `window.location.href = "/"`?** Both force a **full browser page reload**, which destroys the React component tree and resets the entire JavaScript runtime.

### 5. `useParams()` *(Dynamic Routing)*
* **How it works:** Extracts dynamic segments (like `:id` from `/note/1700123`) directly from the active route.
* **Why it is needed:** Allows a single `NoteDetailPage` component to display *any* note dynamically.
* **Why other approaches can't be used instead:** Manually parsing `window.location.pathname.split("/")[2]` is fragile, doesn't automatically re-render when the route changes, and breaks if your base path changes.

---

## 4. Quick Viva Q&A
* **Q1: Why did you pass a function `() => ...` inside `useState` in `App.jsx`?**
  * *Answer:* That's a **lazy initializer**. It ensures `localStorage.getItem()` runs only **once** when the app first loads, instead of reading from `localStorage` on every re-render.
* **Q2: Why did you lift the `notes` state up to `App.jsx` instead of keeping it inside `HomePage.jsx`?**
  * *Answer:* Because `HomePage`, `AddNotePage`, and `NoteDetailPage` are sibling routes that all need the same `notes` data. Lifting state to their closest common parent (`App.jsx`) gives them a single source of truth.
* **Q3: What is the difference between `<Link>` and `useNavigate()`?**
  * *Answer:* `<Link>` is a JSX component used when the user clicks a navigation link. `useNavigate()` is a hook used inside JavaScript functions when we want to redirect *after* an action finishes (like saving a note).