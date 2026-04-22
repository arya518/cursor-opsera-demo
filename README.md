# Full Stack Starter (Frontend + Backend + Postgres + Docker)

## What you get
- **frontend**: React + Vite dev server on `http://localhost:5173`
- **backend**: Node + Express API on `http://localhost:3000`
- **database**: Postgres 16 with an init script + persisted volume
- **docker-compose**: one command to run the full stack

## Run it

```bash
docker compose up --build
```

Then open:
- Frontend: `http://localhost:5173`
- API health: `http://localhost:3000/health`
- API todos: `http://localhost:3000/api/todos`

## Structure
```text
.
?? docker-compose.yml
?? database/
?  ?? init.sql
?? backend/
?  ?? Dockerfile
?  ?? package.json
?  ?? src/
?     ?? db.js
?     ?? index.js
?? frontend/
   ?? Dockerfile
   ?? index.html
   ?? package.json
   ?? vite.config.js
   ?? src/
      ?? App.jsx
      ?? main.jsx
```

