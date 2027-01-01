# High-Level Design (HLD)
**Project Name:** NoteNest  
**Architecture Type:** Client-Side Single Page Application (React SPA)

---

## 1. Component Composition & Architecture Tree
Instead of building one giant `App.jsx`, the UI is composed from small, focused components nested inside reusable wrappers (`Layout` and `Card`):

```text
App.jsx  (Holds shared `notes` state via useState + runs useEffect side effects)
 └── <BrowserRouter>  (Enables Client-Side Routing)
      └── <Layout>    (Composition Wrapper: renders Navbar + {props.children})
           └── <Routes>
                ├── Route "/"         --> <HomePage notes={notes} />
                │                          └── Maps over notes -> <Card> (Composition)
                ├── Route "/add"      --> <AddNotePage onAddNote={addNote} />
                │                          └── Wraps form in <Card> (Composition)
                └── Route "/note/:id" --> <NoteDetailPage notes={notes} />
                                           └── Wraps note in <Card> (Composition)
```

---

## 2. Data Flow (Unidirectional / Top-Down)
1. **State Lifted Up:** `App.jsx` owns the `notes` state because all three routes (`HomePage`, `AddNotePage`, `NoteDetailPage`) need access to it.
2. **Props Down:** `App.jsx` passes `notes` down to `HomePage` and `NoteDetailPage`, and passes an `addNote` callback function down to `AddNotePage`.
3. **Events Up:** When a user submits a new note in `AddNotePage`, it calls `onAddNote(newNote)`. `App.jsx` updates `notes` via `setNotes(...)`.
4. **Side Effect Triggered:** Because `notes` changed, `useEffect` in `App.jsx` runs automatically to save the new list to `localStorage` and update `document.title`.

---

## 3. Route Table
| URL Path | Component Rendered | Purpose |
| :--- | :--- | :--- |
| `/` | `HomePage` | Lists all notes with links to each note's detail page |
| `/add` | `AddNotePage` | Controlled form to create a new note and redirect to `/` |
| `/note/:id` | `NoteDetailPage` | Reads `:id` via `useParams()` and shows that specific note |
| `*` | Fallback View | Shows a simple "404 - Page Not Found" message with a link Home |

---

## 4. Concept-to-Architecture Mapping (Viva Quick Reference)
| Concept | Where It Lives | Why It Is Used There |
| :--- | :--- | :--- |
| **Component Composition** | `Layout.jsx`, `Card.jsx` | Reuses layout and styling across all pages using `{children}` |
| **`useState`** | `App.jsx`, `AddNotePage.jsx` | Manages the notes list and form inputs so the UI re-renders automatically |
| **`useEffect`** | `App.jsx` | Syncs `notes` to `localStorage` and updates `document.title` when `notes` changes |
| **Client-Side Routing** | `App.jsx`, `Navbar.jsx`, `NoteDetailPage.jsx` | Switches views via URL without reloading the browser |