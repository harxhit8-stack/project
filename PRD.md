# Product Requirements Document (PRD)
**Project Name:** TaskVault API (Simple Task Manager Backend)  
**Tech Stack:** Node.js, Express.js, `dotenv` (In-Memory Storage — No Database)  
**Core Concepts:** RESTful Endpoint Design, HTTP Status Codes, Middleware, Environment Variables & Secrets Management, Git Workflow

---

## 1. Project Overview (Your 30-Second Viva Pitch)
**TaskVault API** is a lightweight, clean REST API that lets users view, create, update, and delete tasks. 

Instead of adding unnecessary database or frontend complexity, it uses a simple in-memory array so that every single file and function directly demonstrates **proper REST design**, **accurate HTTP status codes**, **Express middleware**, **secure environment variables**, and a **clean Git branching workflow**.

---

## 2. Core Features (Strictly Mapped to Your 5 Concepts)

### Feature 1: Task Management Endpoints *(RESTful Endpoint Design)*
* **What it does:** Exposes clean, predictable URLs using plural resource nouns (`/api/tasks`) and standard HTTP verbs (`GET`, `POST`, `PUT`, `DELETE`).
* **Why it's here:** Demonstrates stateless, resource-based API design (never using verbs in URLs like `/getTasks` or `/deleteTask`).

### Feature 2: Accurate API Responses *(HTTP Status Codes Used Correctly)*
* **What it does:** Every endpoint returns the exact HTTP status code that matches the outcome:
  * **`200 OK`** — Successfully fetched or updated a task.
  * **`201 Created`** — Successfully created a new task.
  * **`204 No Content`** — Successfully deleted a task (empty body).
  * **`400 Bad Request`** — Client forgot to send a required field (like `title`).
  * **`401 Unauthorized`** — Client sent a missing or invalid API key.
  * **`404 Not Found`** — Requested task ID does not exist.
  * **`500 Internal Server Error`** — Unexpected server crash caught safely.

### Feature 3: Request Pipeline *(Middleware)*
* **What it does:** Every incoming request passes through a chain of middleware before reaching the route handler:
  1. `express.json()` — Parses incoming JSON bodies.
  2. `requestLogger` — Logs the HTTP method, URL, and timestamp.
  3. `apiKeyAuth` — Protects write routes (`POST`, `PUT`, `DELETE`) by verifying the `x-api-key` header.
  4. `errorHandler` — Catches any unexpected errors globally at the end of the pipeline.

### Feature 4: Secure Configuration *(Environment Variables & Secrets Management)*
* **What it does:** Stores `PORT` and `API_SECRET_KEY` inside a `.env` file loaded via `dotenv`, instead of hardcoding them in `server.js`.
* **Security Rules:** `.env` is listed in `.gitignore` so secrets are never pushed to GitHub, while `.env.example` (with dummy values) is committed so other developers know which variables are required.

### Feature 5: Version Control Process *(Git Workflow)*
* **What it does:** Uses the **Feature Branch Workflow (GitHub Flow)**:
  * `main` branch always holds clean, working code.
  * Each feature is built on a dedicated branch (e.g., `feat/tasks-crud`, `feat/auth-middleware`).
  * Changes are reviewed via Pull Requests and merged into `main` using merge commits.

---

## 3. Scope & Constraints
* **No Database / No Frontend:** Data is stored in a simple JavaScript array in memory and tested via Postman, Thunder Client, or `curl`. This keeps the focus 100% on your 5 concepts.