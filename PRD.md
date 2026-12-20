# Product Requirements Document (PRD) — TaskFlow

## 1. Overview
**TaskFlow** is a lightweight web application and REST API built with Python (Flask) and SQLite that enables users to create, view, update, and delete daily tasks. It is designed to demonstrate clean backend architecture, secure environment variable management, and structured Git workflows.

## 2. Problem Statement
Students and individual developers often need a minimal, distraction-free task tracker that runs locally without complex cloud setup, while still following production-grade engineering practices (secrets isolation, modular code, and clear documentation).

## 3. Target Users
- **Individual Users:** Anyone looking for a fast, local-first task manager.
- **Developers / Reviewers:** Engineers evaluating backend structure, API design, and configuration security.

## 4. Functional Requirements
| ID | Feature | Description | Priority |
|----|---------|-------------|----------|
| FR-1 | Create Task | Users can add a new task with a title and optional description. | High |
| FR-2 | View Tasks | Users can view all tasks with their completion status (`Pending` / `Completed`). | High |
| FR-3 | Toggle Status | Users can mark a task as completed or revert it to pending. | High |
| FR-4 | Delete Task | Users can permanently remove a task. | High |
| FR-5 | JSON REST API | All CRUD operations are exposed via `/api/tasks` endpoints for programmatic access. | Medium |

## 5. Non-Functional Requirements
- **Security:** Sensitive configuration (`SECRET_KEY`, `DATABASE_URL`) must be loaded via environment variables and excluded from version control.
- **Maintainability:** Modular Flask application factory pattern separating configuration, database models, and routes.
- **Performance:** Local API responses should complete in under 100ms.
- **Portability:** Easy setup on any machine using `requirements.txt` and `.env.example`.

## 6. Out of Scope (v1)
- User authentication / multi-user accounts.
- Cloud deployment or external PostgreSQL hosting.
- Email/push notifications.

## 7. Success Metrics
- 100% of CRUD operations function reliably via both the web UI and REST API.
- Zero secrets committed to Git history.
- Application fails fast with a clear error message if required environment variables are missing.
