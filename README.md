# Task API

A FastAPI task CRUD API backed by SQLite. The API keeps its task endpoints while SQLite makes data persist across server restarts.

## Why SQLite

SQLite stores the database in a single file and needs no separate database server or setup. The app creates `tasks.db` and its `tasks` table automatically when it starts, then inserts three example tasks only when the table is empty. The database is git-ignored so a fresh clone creates its own database and seed data.

## Run locally

From this repository directory:

```powershell
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload
```

The API is available at `http://localhost:8000`; interactive API documentation is at `http://localhost:8000/docs`.

## Endpoints

| Method | Path | Behavior |
| --- | --- | --- |
| GET | `/tasks` | Return all tasks |
| GET | `/tasks/{id}` | Return one task or `404` |
| POST | `/tasks` | Create a task; requires a non-empty `title`; returns `201` |
| PUT | `/tasks/{id}` | Replace `title` and `done`; invalid body returns `400` |
| DELETE | `/tasks/{id}` | Delete a task; returns an empty `204` response |

Task responses use `id`, `title`, and `done`. Requests that reference an unknown task return `404` with `{"error":"Task not found"}`. SQL statements bind input values with `?` placeholders.

Example create request:

```json
{"title": "Review the database"}
```

Example update request:

```json
{"title": "Review the database", "done": true}
```

## Stage 4: SQL explored

I ran this query against `tasks.db` in SQLite:

```sql
SELECT COUNT(*) FROM tasks;
```

It returned `4` rows at the time I ran it. I also updated a task directly in SQLite and confirmed the API returned the changed value without a server restart.

## Verify

Run the API tests with:

```powershell
python -m unittest discover -s tests -v
```

## Database screenshot

The assignment submission requires a screenshot of `tasks.db` open in DB Browser for SQLite. Capture it and add it to this repository before publishing the submission.
