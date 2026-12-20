# High-Level Design (HLD) — TaskFlow

## 1. System Architecture
TaskFlow follows a **3-tier monolithic architecture** using Flask's application factory pattern. The client interacts with the Flask routing layer, which delegates data persistence to a lightweight SQLite database layer while loading runtime secrets from environment variables.

```mermaid
flowchart LR
    Client["Web Browser / API Client"] -->|HTTP Requests| FlaskApp["Flask Web Server (routes.py)"]
    Env[".env File (Local Secrets)"] -->|python-dotenv| Config["Config Layer (config.py)"]
    Config -->|Injects Settings| FlaskApp
    FlaskApp -->|SQL Queries| DBLayer["Database Layer (models.py)"]
    DBLayer -->|Read / Write| SQLite[("SQLite Database (tasks.db)")]
```

## 2. Core Components
1. **Configuration Layer (`app/config.py`):** Loads `.env` using `python-dotenv` and validates that critical variables (`SECRET_KEY`, `DATABASE_URL`) exist at startup.
2. **Routing & Controller Layer (`app/routes.py`):** Handles HTTP requests for both HTML templates (Jinja2) and JSON REST endpoints (`/api/tasks`).
3. **Data Access Layer (`app/models.py`):** Manages SQLite connections, table initialization, and parameterized SQL queries to prevent SQL injection.
4. **Presentation Layer (`app/templates/index.html`):** Minimal HTML/CSS interface for managing tasks in the browser.

## 3. Technology Stack
- **Backend Framework:** Python 3, Flask
- **Database:** SQLite3 (built-in Python module)
- **Secrets Management:** `python-dotenv`, `.env` (gitignored), `.env.example` (committed)
- **Version Control:** Git & GitHub (feature-branch workflow)

## 4. Security & Secrets Management Strategy
- **Zero Hardcoded Secrets:** No API keys, secret keys, or database paths are hardcoded in source files.
- **Git Isolation:** `.env` and `*.db` are strictly ignored in `.gitignore`.
- **Onboarding Template:** `.env.example` documents all required keys with safe placeholder values.
- **Startup Validation:** The app raises a `RuntimeError` on boot if `SECRET_KEY` is missing.
