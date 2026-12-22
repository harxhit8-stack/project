# LLD — Low-Level Design

*How the code, components, state, and files are organized.*

## 1. Folder Structure
```
src/
 ├── components/
 │    ├── Header.jsx          # App title & navigation
 │    ├── UserForm.jsx        # Controlled inputs + validation
 │    ├── StatusBanner.jsx    # Loading spinner & error alerts
 │    └── DataList.jsx        # Displays fetched/submitted items
 ├── utils/
 │    └── validateForm.js     # Pure validation helper function
 ├── App.jsx                  # Main layout & component composition
 ├── main.jsx                 # Entry point
 └── index.css                # Responsive styling (Flexbox/Grid)
```

## 2. State Design (`useState`)
| State Name | Type | Responsibility |
| :--- | :--- | :--- |
| `formData` | `Object` | Holds current values of controlled form inputs. |
| `errors` | `Object` | Holds validation error messages per field. |
| `data` | `Array` | Stores data fetched from API or added by user. |
| `isLoading` | `Boolean` | Shows/hides loading UI during async calls. |
| `error` | `String / null` | Shows error UI if an async call fails. |

## 3. Side Effects & Async Flow (`useEffect` + `async/await`)
1. When `App.jsx` mounts, `useEffect(() => { loadData(); }, [])` runs once.
2. Inside `async function loadData()`:
   * Sets `isLoading(true)` and clears `error(null)`.
   * Calls `await fetch(...)` inside a `try / catch / finally` block.
   * On success: updates `data` state.
   * On failure: updates `error` state so the error UI renders.
   * In `finally`: sets `isLoading(false)`.

## 4. Form Handling & Validation Flow
1. User types → `onChange` updates `formData` (controlled input).
2. User submits → `e.preventDefault()` stops page reload.
3. `validateForm(formData)` checks rules (empty fields, email format, etc.).
4. If errors exist → `setErrors(newErrors)` displays inline messages.
5. If valid → submits data and resets `formData`...