# High-Level Design (HLD)
**Project Name:** TaskVault API  
**Architecture Type:** Layered REST API (Request → Middleware Pipeline → Route Handler → Response)

---

## 1. System Architecture (Request Lifecycle)
Every HTTP request travels through Express in a strict top-to-bottom pipeline:

```text
+-------------------------------------------------------------------+
|               CLIENT (Postman / Thunder Client / curl)            |
+---------------------------------+---------------------------------+
                                  | HTTP Request (e.g., POST /api/tasks)
                                  | Header: x-api-key: <secret>
                                  v
+-------------------------------------------------------------------+
|                      MIDDLEWARE PIPELINE                          |
|  1. express.json()   --> Parses JSON request body                 |
|  2. requestLogger    --> Logs "[POST] /api/tasks" & calls next()  |
|  3. apiKeyAuth       --> Compares header vs process.env.API_KEY   |
|                          (If wrong -> immediately returns 401)    |
+---------------------------------+---------------------------------+
                                  | Passes Auth (calls next())
                                  v
+-------------------------------------------------------------------+
|                  RESTful ROUTE HANDLERS (/api/tasks)              |
|  - GET    /api/tasks      --> 200 OK (Returns all tasks)          |
|  - GET    /api/tasks/:id  --> 200 OK or 404 Not Found             |
|  - POST   /api/tasks      --> 201 Created or 400 Bad Request      |
|  - PUT    /api/tasks/:id  --> 200 OK or 404 Not Found             |
|  - DELETE /api/tasks/:id  --> 204 No Content or 404 Not Found     |
+---------------------------------+---------------------------------+
                                  | If any unhandled error occurs
                                  v
+-------------------------------------------------------------------+
|                 GLOBAL ERROR MIDDLEWARE (errorHandler)            |
|        Catches error & returns 500 Internal Server Error          |
+-------------------------------------------------------------------+
```

---

## 2. RESTful API Contract
| HTTP Method | Endpoint | Auth Required? | Success Status | Error Statuses |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/tasks` | No | `200 OK` | `500` |
| `GET` | `/api/tasks/:id` | No | `200 OK` | `404 Not Found` |
| `POST` | `/api/tasks` | Yes (`apiKeyAuth`) | `201 Created` | `400`, `401` |
| `PUT` | `/api/tasks/:id` | Yes (`apiKeyAuth`) | `200 OK` | `400`, `401`, `404` |
| `DELETE` | `/api/tasks/:id` | Yes (`apiKeyAuth`) | `204 No Content` | `401`, `404` |

---

## 3. Secrets & Environment Architecture
* **`.env` (Local Only — Ignored by Git):** Stores real values (`PORT=3000`, `API_SECRET_KEY=vault_secret_99`).
* **`.env.example` (Committed to Git):** Stores only the variable names (`PORT=`, `API_SECRET_KEY=`) as a template.
* **`.gitignore`:** Explicitly blocks `.env` and `node_modules/` from ever entering Git history.

---

## 4. Git Branching Strategy (GitHub Flow)
```text
main       ●-----------------------●-----------------------● (Always stable)
            \                     / \                     /
feat/crud    ●---● (PR & Merge) -'   \                   /
                                      \                 /
feat/auth                              ●---● (PR) -----'
```
1. Create a branch from `main` for one focused task (`git checkout -b feat/auth-middleware`).
2. Commit small, clear changes.
3. Push branch and open a Pull Request to `main`.
4. Review and merge via a merge commit so history stays traceable and easy to revert.