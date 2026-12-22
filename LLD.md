# Low-Level Design (LLD): PulseBoard

## 1. Directory Structure
```text
pulseboard/
├── .env.example                  # Environment variable template
├── vercel.json                   # Frontend deployment SPA rewrite rules
└── src/
    ├── main.jsx                  # React root entry point
    ├── App.jsx                   # Client-side router configuration
    ├── services/
    │   ├── legacyAdapter.js      # Promises vs. Callbacks wrapper (delayPromise)
    │   ├── apiClient.js          # Core async/await fetch client with retry
    │   └── issueService.js       # Domain API layer (getAll, getById, create)
    ├── utils/
    │   └── validateIssue.js      # Pure form validation rules
    ├── components/
    │   ├── Navbar.jsx            # SPA navigation links
    │   ├── LoadingSpinner.jsx    # Loading UI state component
    │   └── ErrorBanner.jsx       # Error UI state component with Retry
    └── pages/
        ├── DashboardPage.jsx     # Issue list, filters, useState/useEffect
        ├── IssueDetailPage.jsx   # Dynamic :id route + AbortController
        ├── CreateIssuePage.jsx   # Controlled inputs + onBlur/onSubmit validation
        └── NotFoundPage.jsx      # 404 fallback view
```

---

## 2. Core Concept Implementations

### 2.1 Promises vs. Callbacks (`src/services/legacyAdapter.js`)
Demonstrates converting an error-first callback utility into a composable `Promise` used by `apiClient.js` for retry backoff.

```javascript
// Legacy Callback Pattern: error-first callback, cannot be awaited directly
export function delayCallback(ms, callback) {
  if (typeof ms !== "number" || ms < 0) {
    callback(new Error("Delay must be a non-negative number"), null);
    return;
  }
  setTimeout(() => {
    callback(null, `Waited ${ms}ms`);
  }, ms);
}

// Modern Promise Wrapper: composable with async/await and try/catch
export function delayPromise(ms) {
  return new Promise((resolve, reject) => {
    delayCallback(ms, (err, result) => {
      if (err) return reject(err);
      resolve(result);
    });
  });
}
```

### 2.2 Async Data Fetching with `async/await` & Retry (`src/services/apiClient.js`)
Uses `async/await`, `AbortSignal`, and `delayPromise` for resilient HTTP requests.

```javascript
import { delayPromise } from "./legacyAdapter";

const BASE_URL =
  import.meta.env.VITE_API_BASE_URL || "https://jsonplaceholder.typicode.com";

export async function apiRequest(endpoint, options = {}, retries = 1) {
  const { signal, headers, ...rest } = options;

  for (let attempt = 0; attempt <= retries; attempt++) {
    try {
      const response = await fetch(`${BASE_URL}${endpoint}`, {
        signal,
        headers: { "Content-Type": "application/json", ...headers },
        ...rest,
      });

      if (!response.ok) {
        throw new Error(`HTTP ${response.status}: ${response.statusText}`);
      }

      return await response.json();
    } catch (err) {
      // Never retry if the request was intentionally aborted
      if (err.name === "AbortError") throw err;

      const isLastAttempt = attempt === retries;
      if (isLastAttempt) throw err;

      // Backoff using our promisified delay utility
      await delayPromise(300 * (attempt + 1));
    }
  }
}
```

### 2.3 Domain Service Layer (`src/services/issueService.js`)
Decouples UI components from raw endpoints and normalizes external API payloads to match PulseBoard's domain schema.

```javascript
import { apiRequest } from "./apiClient";

const PRIORITIES = ["low", "medium", "high"];
const CATEGORIES = ["bug", "feature", "docs"];

function normalizeIssue(raw) {
  return {
    id: raw.id,
    title: raw.title,
    description: raw.body || raw.description || "",
    category: raw.category || CATEGORIES[raw.id % CATEGORIES.length],
    priority: raw.priority || PRIORITIES[raw.id % PRIORITIES.length],
  };
}

export const issueService = {
  async getAll(signal) {
    const data = await apiRequest("/posts?_limit=12", { signal });
    return data.map(normalizeIssue);
  },

  async getById(id, signal) {
    const data = await apiRequest(`/posts/${id}`, { signal });
    return normalizeIssue(data);
  },

  async create(payload) {
    const data = await apiRequest("/posts", {
      method: "POST",
      body: JSON.stringify(payload),
    });
    return normalizeIssue({ ...payload, id: data.id });
  },
};
```

### 2.4 Client-Side Routing (`src/App.jsx`)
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

### 2.5 Dashboard: `useState`, `useEffect`, & Loading/Error/Empty UI (`src/pages/DashboardPage.jsx`)
```jsx
import { useState, useEffect, useCallback } from "react";
import { Link } from "react-router-dom";
import { issueService } from "../services/issueService";
import LoadingSpinner from "../components/LoadingSpinner";
import ErrorBanner from "../components/ErrorBanner";

export default function DashboardPage() {
  const [issues, setIssues] = useState([]);
  const [searchQuery, setSearchQuery] = useState("");
  const [priorityFilter, setPriorityFilter] = useState("all");
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState(null);

  const loadIssues = useCallback(async (signal) => {
    setIsLoading(true);
    setError(null);
    try {
      const data = await issueService.getAll(signal);
      setIssues(data);
    } catch (err) {
      if (err.name !== "AbortError") {
        setError(err.message || "Unable to load issues.");
      }
    } finally {
      setIsLoading(false);
    }
  }, []);

  useEffect(() => {
    document.title = "PulseBoard | Open Issues";
    const controller = new AbortController();
    loadIssues(controller.signal);
    return () => controller.abort();
  }, [loadIssues]);

  const filteredIssues = issues.filter((issue) => {
    const matchesSearch = issue.title
      .toLowerCase()
      .includes(searchQuery.toLowerCase());
    const matchesPriority =
      priorityFilter === "all" || issue.priority === priorityFilter;
    return matchesSearch && matchesPriority;
  });

  if (isLoading) return <LoadingSpinner message="Fetching issues..." />;
  if (error) return <ErrorBanner message={error} onRetry={() => loadIssues()} />;

  return (
    <section>
      <h1>Open Issues</h1>
      <div>
        <input
          type="search"
          aria-label="Search issues"
          placeholder="Search by title..."
          value={searchQuery}
          onChange={(e) => setSearchQuery(e.target.value)}
        />
        <select
          aria-label="Filter by priority"
          value={priorityFilter}
          onChange={(e) => setPriorityFilter(e.target.value)}
        >
          <option value="all">All Priorities</option>
          <option value="low">Low</option>
          <option value="medium">Medium</option>
          <option value="high">High</option>
        </select>
      </div>

      {filteredIssues.length === 0 ? (
        <p>No issues match your current filters.</p>
      ) : (
        <ul>
          {filteredIssues.map((issue) => (
            <li key={issue.id}>
              <Link to={`/issues/${issue.id}`}>{issue.title}</Link>
              <span> [{issue.category} / {issue.priority}]</span>
            </li>
          ))}
        </ul>
      )}
    </section>
  );
}
```

### 2.6 Issue Detail View: Dynamic Route Params & Cleanup (`src/pages/IssueDetailPage.jsx`)
```jsx
import { useState, useEffect, useCallback } from "react";
import { useParams, Link } from "react-router-dom";
import { issueService } from "../services/issueService";
import LoadingSpinner from "../components/LoadingSpinner";
import ErrorBanner from "../components/ErrorBanner";

export default function IssueDetailPage() {
  const { id } = useParams();
  const [issue, setIssue] = useState(null);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState(null);

  const loadIssue = useCallback(async (signal) => {
    setIsLoading(true);
    setError(null);
    try {
      const data = await issueService.getById(id, signal);
      setIssue(data);
      document.title = `PulseBoard | ${data.title}`;
    } catch (err) {
      if (err.name !== "AbortError") {
        setError(err.message || "Issue not found.");
      }
    } finally {
      setIsLoading(false);
    }
  }, [id]);

  useEffect(() => {
    const controller = new AbortController();
    loadIssue(controller.signal);
    return () => controller.abort();
  }, [loadIssue]);

  if (isLoading) return <LoadingSpinner message="Loading issue details..." />;
  if (error) return <ErrorBanner message={error} onRetry={() => loadIssue()} />;

  return (
    <article>
      <Link to="/">Back to Dashboard</Link>
      <h1>{issue.title}</h1>
      <p>
        <strong>Category:</strong> {issue.category} |{" "}
        <strong>Priority:</strong> {issue.priority}
      </p>
      <p>{issue.description}</p>
    </article>
  );
}
```

### 2.7 Form Validation (`src/utils/validateIssue.js`)
Matches every validation rule specified in `PRD.md` Section 4.3.

```javascript
const VALID_CATEGORIES = ["bug", "feature", "docs"];
const VALID_PRIORITIES = ["low", "medium", "high"];

export function validateIssue(values) {
  const errors = {};
  const title = values.title.trim();
  const description = values.description.trim();

  if (!title) {
    errors.title = "Title is required.";
  } else if (title.length < 5) {
    errors.title = "Title must be at least 5 characters.";
  } else if (title.length > 100) {
    errors.title = "Title cannot exceed 100 characters.";
  }

  if (!VALID_CATEGORIES.includes(values.category)) {
    errors.category = "Please select a valid category.";
  }

  if (!VALID_PRIORITIES.includes(values.priority)) {
    errors.priority = "Please select a valid priority.";
  }

  if (!description) {
    errors.description = "Description is required.";
  } else if (description.length < 20) {
    errors.description = "Description must be at least 20 characters.";
  }

  return errors;
}
```

### 2.8 Controlled Inputs, `onBlur` + `onSubmit` Validation, & Submission (`src/pages/CreateIssuePage.jsx`)
```jsx
import { useState, useEffect } from "react";
import { useNavigate } from "react-router-dom";
import { issueService } from "../services/issueService";
import { validateIssue } from "../utils/validateIssue";

const INITIAL_VALUES = {
  title: "",
  category: "bug",
  priority: "medium",
  description: "",
};

export default function CreateIssuePage() {
  const navigate = useNavigate();
  const [formValues, setFormValues] = useState(INITIAL_VALUES);
  const [touched, setTouched] = useState({});
  const [errors, setErrors] = useState({});
  const [isSubmitting, setIsSubmitting] = useState(false);
  const [submitError, setSubmitError] = useState(null);

  useEffect(() => {
    document.title = "PulseBoard | Create Issue";
  }, []);

  const handleChange = (e) => {
    const { name, value } = e.target;
    const updated = { ...formValues, [name]: value };
    setFormValues(updated);
    if (touched[name]) {
      setErrors(validateIssue(updated));
    }
  };

  const handleBlur = (e) => {
    const { name } = e.target;
    setTouched((prev) => ({ ...prev, [name]: true }));
    setErrors(validateIssue(formValues));
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    const allTouched = {
      title: true,
      category: true,
      priority: true,
      description: true,
    };
    setTouched(allTouched);

    const validationErrors = validateIssue(formValues);
    setErrors(validationErrors);
    if (Object.keys(validationErrors).length > 0) return;

    setIsSubmitting(true);
    setSubmitError(null);
    try {
      await issueService.create(formValues);
      navigate("/");
    } catch (err) {
      setSubmitError(err.message || "Failed to create issue.");
    } finally {
      setIsSubmitting(false);
    }
  };

  return (
    <form onSubmit={handleSubmit} noValidate>
      <h1>Create New Issue</h1>
      {submitError && <p role="alert">{submitError}</p>}

      <div>
        <label htmlFor="title">Title ({formValues.title.length}/100)</label>
        <input
          id="title"
          name="title"
          value={formValues.title}
          onChange={handleChange}
          onBlur={handleBlur}
          aria-invalid={Boolean(touched.title && errors.title)}
        />
        {touched.title && errors.title && (
          <span aria-live="polite">{errors.title}</span>
        )}
      </div>

      <div>
        <label htmlFor="category">Category</label>
        <select
          id="category"
          name="category"
          value={formValues.category}
          onChange={handleChange}
          onBlur={handleBlur}
        >
          <option value="bug">Bug</option>
          <option value="feature">Feature</option>
          <option value="docs">Docs</option>
        </select>
      </div>

      <div>
        <label htmlFor="priority">Priority</label>
        <select
          id="priority"
          name="priority"
          value={formValues.priority}
          onChange={handleChange}
          onBlur={handleBlur}
        >
          <option value="low">Low</option>
          <option value="medium">Medium</option>
          <option value="high">High</option>
        </select>
      </div>

      <div>
        <label htmlFor="description">
          Description ({formValues.description.length} chars)
        </label>
        <textarea
          id="description"
          name="description"
          value={formValues.description}
          onChange={handleChange}
          onBlur={handleBlur}
          aria-invalid={Boolean(touched.description && errors.description)}
        />
        {touched.description && errors.description && (
          <span aria-live="polite">{errors.description}</span>
        )}
      </div>

      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? "Submitting..." : "Create Issue"}
      </button>
    </form>
  );
}
```

---

## 3. Frontend Deployment Configuration

### 3.1 Environment Variables (`.env.example`)
```ini
VITE_API_BASE_URL=https://jsonplaceholder.typicode.com
```

### 3.2 SPA Rewrite Rules (`vercel.json`)
Ensures deep links (e.g., `/issues/5`, `/new`) resolve to `index.html` in production without server 404 errors:
```json
{
  "rewrites": [
    { "source": "/(.*)", "destination": "/index.html" }
  ]
}
```