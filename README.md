# Task API

A beginner FastAPI project for the Week 2 CRUD API assignment.

## Run locally

From this directory, install the dependencies and start the development server:

```powershell
python -m pip install -r requirements.txt
fastapi dev main.py
```

Open `http://localhost:8000/` for the hello response or `http://localhost:8000/docs` for the interactive API docs.

## Progress

Stages 0-4 are implemented. The final run instructions and project documentation are being completed in Stage 5.

## Stage 4: SQL explored

Ran this query against `tasks.db`:

```sql
SELECT COUNT(*) FROM tasks;
```

It returned `4` rows. I also ran a direct SQL update in the database; a subsequent API read showed the changed value without restarting the server.