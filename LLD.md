# Low-Level Design (LLD)
**Project Name:** TaskVault API

---

## 1. Folder Structure
```text
taskvault-api/
├── .env                  # Real secrets (NEVER committed to Git)
├── .env.example          # Template of required env vars (Committed)
├── .gitignore            # Ignores .env and node_modules/
├── middleware/
│   ├── requestLogger.js  # Logs every incoming request
│   ├── apiKeyAuth.js     # Checks x-api-key against process.env
│   └── errorHandler.js   # Global 500 error catcher
├── routes/
│   └── tasks.js          # RESTful CRUD endpoints + HTTP status codes
├── server.js             # Entry point (loads dotenv & mounts middleware)
└── package.json
```

---

## 2. Core Code Implementation

### A. Entry Point & Environment Setup (`server.js`)
```javascript
import dotenv from "dotenv";
dotenv.config(); // Loads .env variables into process.env BEFORE anything else runs

import express from "express";
import requestLogger from "./middleware/requestLogger.js";
import errorHandler from "./middleware/errorHandler.js";
import taskRoutes from "./routes/tasks.js";

const app = express();
const PORT = process.env.PORT || 3000;

// 1. Built-in Middleware: Parse JSON bodies
app.use(express.json());

// 2. Custom Global Middleware: Log all requests
app.use(requestLogger);

// 3. RESTful Routes
app.use("/api/tasks", taskRoutes);

// 4. Global Error-Handling Middleware (MUST be mounted last)
app.use(errorHandler);

app.listen(PORT, () => {
  console.log(`TaskVault API running on port ${PORT}`);
});
```

### B. Custom Middleware Functions
```javascript
// middleware/requestLogger.js
export default function requestLogger(req, res, next) {
  console.log(`[${new Date().toISOString()}] ${req.method} ${req.originalUrl}`);
  next(); // Pass control to the next middleware/route
}

// middleware/apiKeyAuth.js
export default function apiKeyAuth(req, res, next) {
  const clientKey = req.headers["x-api-key"];
  const serverSecret = process.env.API_SECRET_KEY;

  if (!clientKey || clientKey !== serverSecret) {
    return res.status(401).json({ error: "Unauthorized: Invalid or missing API key" });
  }
  next(); // Authorized -> continue to route handler
}

// middleware/errorHandler.js
export default function errorHandler(err, req, res, next) {
  console.error("Unhandled Error:", err.message);
  res.status(500).json({ error: "Internal Server Error" });
}
```

### C. RESTful Endpoints & HTTP Status Codes (`routes/tasks.js`)
```javascript
import express from "express";
import apiKeyAuth from "../middleware/apiKeyAuth.js";

const router = express.Router();

// Simple in-memory store
let tasks = [
  { id: 1, title: "Learn RESTful Design", completed: true },
  { id: 2, title: "Practice Viva Questions", completed: false }
];

// GET /api/tasks -> 200 OK
router.get("/", (req, res) => {
  res.status(200).json(tasks);
});

// GET /api/tasks/:id -> 200 OK or 404 Not Found
router.get("/:id", (req, res) => {
  const task = tasks.find((t) => t.id === Number(req.params.id));
  if (!task) {
    return res.status(404).json({ error: "Task not found" });
  }
  res.status(200).json(task);
});

// POST /api/tasks -> 201 Created or 400 Bad Request (Protected)
router.post("/", apiKeyAuth, (req, res) => {
  const { title } = req.body;
  if (!title || !title.trim()) {
    return res.status(400).json({ error: "Bad Request: 'title' is required" });
  }

  const newTask = { id: Date.now(), title: title.trim(), completed: false };
  tasks.push(newTask);
  res.status(201).json(newTask);
});

// PUT /api/tasks/:id -> 200 OK, 400, or 404 (Protected)
router.put("/:id", apiKeyAuth, (req, res) => {
  const task = tasks.find((t) => t.id === Number(req.params.id));
  if (!task) {
    return res.status(404).json({ error: "Task not found" });
  }

  const { title, completed } = req.body;
  if (title !== undefined) task.title = title.trim();
  if (completed !== undefined) task.completed = Boolean(completed);

  res.status(200).json(task);
});

// DELETE /api/tasks/:id -> 204 No Content or 404 (Protected)
router.delete("/:id", apiKeyAuth, (req, res) => {
  const index = tasks.findIndex((t) => t.id === Number(req.params.id));
  if (index === -1) {
    return res.status(404).json({ error: "Task not found" });
  }

  tasks.splice(index, 1);
  res.status(204).send(); // 204 must not send a JSON body
});

export default router;
```

---

## 3. Function-by-Function Deep Dive (Viva Guide)

### 1. `dotenv.config()` *(Environment Variables & Secrets)*
* **How it works:** Reads the local `.env` file and attaches every key-value pair to Node's `process.env` object.
* **Why it is needed:** Keeps secrets (`API_SECRET_KEY`) and environment settings (`PORT`) completely separate from our source code.
* **Why other approaches can't be used instead:** Hardcoding `const API_SECRET_KEY = "secret123"` directly in `server.js` exposes your secret to anyone who sees your GitHub repo. Using a plain `config.js` file committed to Git has the exact same security leak.

### 2. `express.json()` *(Built-in Middleware)*
* **How it works:** Intercepts incoming requests with `Content-Type: application/json`, parses the raw JSON stream into a JavaScript object, and attaches it to `req.body`.
* **Why it is needed:** Without it, `req.body` is `undefined`, so `POST` and `PUT` routes cannot read the task `title`.
* **Why other functions can't be used instead:** Manually listening to `req.on("data")` and calling `JSON.parse()` inside every single route would duplicate boilerplate code and crash the server if malformed JSON is sent.

### 3. `requestLogger(req, res, next)` *(Custom Global Middleware)*
* **How it works:** Prints the timestamp, HTTP method, and URL for every request, then calls `next()` to hand control to the next function in the pipeline.
* **Why it is needed:** Gives us centralized visibility into all API traffic in one place.
* **Why other functions can't be used instead:** Putting `console.log()` inside every individual route handler violates DRY (Don't Repeat Yourself). Also, if you forget to call `next()`, the request hangs forever and times out.

### 4. `apiKeyAuth(req, res, next)` *(Route-Level Middleware)*
* **How it works:** Reads `req.headers["x-api-key"]` and compares it to `process.env.API_SECRET_KEY`. If it doesn't match, it immediately stops the request with `401 Unauthorized`. If it matches, it calls `next()`.
* **Why it is needed:** Protects write operations (`POST`, `PUT`, `DELETE`) while leaving read operations (`GET`) public.
* **Why other functions can't be used instead:**
  * **Why not mount it globally with `app.use(apiKeyAuth)`?** Because then even public `GET /api/tasks` requests would be blocked.
  * **Why not return `404` or `400` instead of `401`?** Because `401 Unauthorized` specifically tells the client that authentication failed—`400` means bad input, and `404` means resource not found.

### 5. `errorHandler(err, req, res, next)` *(Global Error Middleware)*
* **How it works:** Express automatically routes any thrown error (or `next(err)`) to this 4-parameter function, which logs the error and sends a clean `500 Internal Server Error` JSON response.
* **Why it is needed:** Prevents the server from crashing or leaking raw stack traces to the client.
* **Why other functions can't be used instead:** A normal 3-parameter middleware `(req, res, next)` will **not** be recognized by Express as an error handler. Express specifically checks for all **4 parameters** `(err, req, res, next)` and requires it to be mounted *after* all routes.

### 6. `res.status(204).send()` in `DELETE /api/tasks/:id` *(HTTP Status Codes)*
* **How it works:** Deletes the task from the array and sends an empty response with status `204 No Content`.
* **Why it is needed:** Tells the client *"The deletion succeeded, and there is no data left to return."*
* **Why other functions can't be used instead:** Using `res.status(204).json({ message: "Deleted" })` violates the HTTP specification—`204` responses are strictly forbidden from having a response body, so clients ignore or drop it. Using `200 OK` works only if you intentionally return a confirmation body, whereas `204` is the clean REST standard for deletions.

---

## 4. Quick Viva Q&A
* **Q1: Why did you use `/api/tasks` instead of `/api/getTasks` or `/api/createTask`?**
  * *Answer:* In RESTful design, URLs should represent **resources (nouns)**, and HTTP methods (`GET`, `POST`, `PUT`, `DELETE`) should represent the **actions (verbs)**.
* **Q2: What happens if you forget to call `next()` in a middleware?**
  * *Answer:* The request gets stuck inside that middleware and never reaches the route handler—the client will eventually time out.
* **Q3: Why do we commit `.env.example` to Git if `.env` is ignored?**
  * *Answer:* `.env` has real secrets so it stays in `.gitignore`. `.env.example` only has the variable names (e.g., `API_SECRET_KEY=`) so teammates know what to put in their own local `.env` file.
* **Q4: Why use a Feature Branch workflow instead of pushing directly to `main`?**
  * *Answer:* It keeps `main` always stable and deployable, allows code review via Pull Requests, and makes it easy to revert a broken feature cleanly via its merge commit.