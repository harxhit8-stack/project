# Low-Level Design (LLD): PulseBoard

## 1. Directory Structure
```text
src/
├── main.jsx                  # Entry point & BrowserRouter setup
├── App.jsx                   # Route definitions
├── services/
│   ├── apiClient.js          # Core async/await fetch wrapper
│   ├── issueService.js       # Domain API calls (GET/POST)
│   └── legacyAdapter.js      # Promises vs Callbacks demonstration & wrapper
├── utils/
│   └── validateIssue.js      # Pure form validation logic
├── components/
│   ├── Navbar.jsx            # Client-side navigation links
│   ├── LoadingSpinner.jsx    # Loading UI state component
│   └── ErrorBanner.jsx       # Error UI state component with Retry
└── pages/
    ├── DashboardPage.jsx     # useState + useEffect + Async fetch
    ├── IssueDetailPage.jsx   # Route params + AbortController cleanup
    ├── CreateIssuePage.jsx   # Controlled inputs + Validation + POST
    └── NotFoundPage.jsx      # 404 fallback
vercel.json                   # Frontend deployment SPA rewrite config
```

---

## 2. Core Concept Implementations

### 2.1 Promises vs. Callbacks (`src/services/legacyAdapter.js`)
Demonstrates why Promises supersede callbacks and how to promisify a callback-based utility (e.g., a delayed retry helper).

```javascript
// Legacy Callback Pattern (Prone to nesting & manual error propagation)
export function delayCallback(ms, callback) {
  setTimeout(() => {
    if (ms < 0) {
      callback(new Error("Delay cannot be negative"), null);
    } else {
      callback(null, `Waited ${ms}ms`);
    }
  }, ms);
}

// Modern Promise Wrapper (Composable with async/await & try/catch)
export function delayPromise(ms) {
  return new Promise((resolve, reject) => {
    delayCallback(ms, (err, result) => {
      if (err) return reject(err);
      resolve(result);
    });
  });
}
```

### 2.2 Async Data Fetching with `async/await` (`src/services/apiClient.js`)
Centralizes HTTP error checking, JSON parsing, and `AbortSignal` support.

```javascript
const BASE_URL = import.meta.env.VITE_API_BASE_URL || "https://jsonplaceholder.typicode.com";

export async function apiRequest(endpoint, options = {}) {
  const response = await fetch(`${BASE_URL}${endpoint}`, {
    headers: { "Content-Type": "application/json", ...options.headers },
    ...options,
  });

  if (!response.ok) {
    throw new Error(`HTTP Error ${response.status}: ${response.statusText}`);
  }

  return await response.json();
}
```

### 2.3 Client-Side Routing (`src/App.jsx`)
```jsx
import { BrowserRouter, Routes, Route } from "react-router-dom";
import Navbar from "./components/Navbar";
import DashboardPage from "./pages/DashboardPage";
import IssueDetailPage from "./pages/IssueDetailPage";
import CreateIssuePage from "./pages/CreateIssuePage";
import NotFoundPage from "./pages/NotFoundPage";

export default function App() {
  return (
    <BrowserRouter>
      <Navbar />
      <main>
        <Routes>
          <Route path="/" element={<DashboardPage />} />
          <Route path="/issues/:id" element={<IssueDetailPage />} />
          <Route path="/new" element={<CreateIssuePage />} />
          <Route path="*" element={<NotFoundPage />} />
        </Routes>
      </main>
    </BrowserRouter>
  );
}
```

### 2.4 State (`useState`), Side Effects (`useEffect`), & Loading/Error UI (`src/pages/DashboardPage.jsx`)
```jsx
import { useState, useEffect, useCallback } from "react";
import { Link } from "react-router-dom";
import { apiRequest } from "../services/apiClient";
import LoadingSpinner from "../components/LoadingSpinner";
import ErrorBanner from "../components/ErrorBanner";

export default function DashboardPage() {
  const [issues, setIssues] = useState([]);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState(null);

  const fetchIssues = useCallback(async (signal) => {
    setIsLoading(true);
    setError(null);
    try {
      const data = await apiRequest("/posts?_limit=10", { signal });
      setIssues(data);
    } catch (err) {
      if (err.name !== "AbortError") {
        setError(err.message || "Failed to load issues.");
      }
    } finally {
      setIsLoading(false);
    }
  }, []);

  useEffect(() => {
    const controller = new AbortController();
    fetchIssues(controller.signal);
    return () => controller.abort(); // Cleanup side effect on unmount
  }, [fetchIssues]);

  if (isLoading) return <LoadingSpinner message="Loading issues..." />;
  if (error) return <ErrorBanner message={error} onRetry={() => fetchIssues()} />;

  return (
    <section>
      <h1>Open Issues</h1>
      <ul>
        {issues.map((issue) => (
          <li key={issue.id}>
            <Link to={`/issues/${issue.id}`}>{issue.title}</Link>
          </li>
        ))}
      </ul>
    </section>
  );
}
```

### 2.5 Form Validation (`src/utils/validateIssue.js`)
```javascript
export function validateIssue(values) {
  const errors = {};

  if (!values.title.trim()) {
    errors.title = "Title is required.";
  } else if (values.title.trim().length < 5) {
    errors.title = "Title must be at least 5 characters.";
  }

  if (!values.description.trim()) {
    errors.description = "Description is required.";
  } else if (values.description.trim().length < 20) {
    errors.description = "Description must be at least 20 characters.";
  }

  return errors;
}
```

### 2.6 Controlled Inputs & Form Submission (`src/pages/CreateIssuePage.jsx`)
```jsx
import { useState } from "react";
import { useNavigate } from "react-router-dom";
import { apiRequest } from "../services/apiClient";
import { validateIssue } from "../utils/validateIssue";

export default function CreateIssuePage() {
  const navigate = useNavigate();
  const [formValues, setFormValues] = useState({ title: "", category: "bug", description: "" });
  const [errors, setErrors] = useState({});
  const [isSubmitting, setIsSubmitting] = useState(false);
  const [submitError, setSubmitError] = useState(null);

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormValues((prev) => ({ ...prev, [name]: value }));
    if (errors[name]) setErrors((prev) => ({ ...prev, [name]: undefined }));
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    const validationErrors = validateIssue(formValues);
    if (Object.keys(validationErrors).length > 0) {
      setErrors(validationErrors);
      return;
    }

    setIsSubmitting(true);
    setSubmitError(null);
    try {
      await apiRequest("/posts", {
        method: "POST",
        body: JSON.stringify(formValues),
      });
      navigate("/");
    } catch (err) {
      setSubmitError(err.message);
    } finally {
      setIsSubmitting(false);
    }
  };

  return (
    <form onSubmit={handleSubmit} noValidate>
      {submitError && <p role="alert">{submitError}</p>}

      <label htmlFor="title">Title</label>
      <input id="title" name="title" value={formValues.title} onChange={handleChange} />
      {errors.title && <span aria-live="polite">{errors.title}</span>}

      <label htmlFor="category">Category</label>
      <select id="category" name="category" value={formValues.category} onChange={handleChange}>
        <option value="bug">Bug</option>
        <option value="feature">Feature</option>
        <option value="docs">Docs</option>
      </select>

      <label htmlFor="description">Description</label>
      <textarea id="description" name="description" value={formValues.description} onChange={handleChange} />
      {errors.description && <span aria-live="polite">{errors.description}</span>}

      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? "Submitting..." : "Create Issue"}
      </button>
    </form>
  );
}
```

---

## 3. Frontend Deployment Configuration (`vercel.json`)
Ensures client-side routes work on direct page refresh in production:

```json
{
  "rewrites": [
    { "source": "/(.*)", "destination": "/index.html" }
  ]
}
```