# Low-Level Design (LLD) — TaskFlow

## 1. Directory Structure
```text
project/
├── app/
│   ├── __init__.py       # create_app() factory
│   ├── config.py         # Env loader & validator
│   ├── models.py         # SQLite CRUD functions
│   ├── routes.py         # Blueprint routes (UI + API)
│   └── templates/
│       └── index.html    # Frontend UI
├── .env                  # Local secrets (gitignored)
├── .env.example          # Env template (committed)
├── .gitignore            # Git exclusion rules
├── requirements.txt      # Pinned dependencies
└── run.py                # Application entry point
```

## 2. Database Schema
```mermaid
erDiagram
    TASKS {
        INTEGER id PK "AUTOINCREMENT"
        TEXT title "NOT NULL"
        TEXT description "DEFAULT ''"
        INTEGER is_completed "0 = Pending, 1 = Completed"
        TIMESTAMP created_at "DEFAULT CURRENT_TIMESTAMP"
    }
```

## 3. API Specification
| Method | Endpoint | Request Body | Success Response | Description |
|--------|----------|--------------|------------------|-------------|
| `GET` | `/` | None | `200 OK` (HTML) | Renders the main task dashboard |
| `GET` | `/api/tasks` | None | `200 OK` (JSON array) | Returns all tasks ordered by newest first |
| `POST` | `/api/tasks` | `{"title": "str", "description": "str"}` | `201 Created` (JSON) | Creates a new task |
| `PATCH` | `/api/tasks/<id>/toggle` | None | `200 OK` (JSON) | Toggles `is_completed` between `0` and `1` |
| `DELETE` | `/api/tasks/<id>` | None | `200 OK` (JSON) | Deletes a task by ID |

## 4. Request Lifecycle (Create Task)
```mermaid
sequenceDiagram
    participant U as User / Client
    participant R as routes.py
    participant M as models.py
    participant DB as SQLite (tasks.db)

    U->>R: POST /api/tasks {title, description}
    R->>R: Validate title is non-empty
    alt Title missing
        R-->>U: 400 Bad Request
    else Valid input
        R->>M: create_task(title, description)
        M->>DB: INSERT INTO tasks (...)
        DB-->>M: Return new task ID
        M-->>R: Return task dict
        R-->>U: 201 Created {id, title, is_completed}
    end
```

## 5. Configuration Validation Logic (`app/config.py`)
1. Call `load_dotenv()` to load local `.env` variables into `os.environ`.
2. Read `SECRET_KEY` and `DATABASE_URL`.
3. If `SECRET_KEY` is empty or unset, raise `RuntimeError("SECRET_KEY environment variable is required")`.
4. Parse the SQLite file path from `DATABASE_URL` (defaulting to `tasks.db`).
