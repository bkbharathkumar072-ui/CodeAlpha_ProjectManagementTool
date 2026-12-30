# TaskBoard

> Lightweight task manager built with only Node.js core modules.

**Live demo:** (https://taskboard-71m4.onrender.com)

## Features
- Register and log in (salted `scrypt` password hashes)
- Create and delete tasks, change status
- Description, priority, due date and comments
- Filter by To do, In progress, Done
- Completion counter
- Each user sees only their own tasks

## Tech stack
Node.js (`http`, `fs`, `crypto`) · HTML/CSS/JavaScript · JSON file storage · Render

## Project structure
```text
├── server.js      # API and static files
├── public/        # index.html, app.js, style.css
├── render.yaml
├── package.json
└── data/db.json   # created at runtime
```

## Run locally
Requires Node.js 22.
```bash
git clone https://github.com/bharath71000-max/TaskBoard.git
cd TaskBoard
npm install
npm start            # http://localhost:3002
```

## Environment variables

| Name | Purpose | Default |
|---|---|---|
| `PORT` | Server port | 3002 |
| `STORAGE_DIR` | Folder that holds `data/` | Project folder |

## Deployment (Render)
- Runtime: Node · Build: `npm install` · Start: `npm start` · Health check: `/health`
- For permanent data, use a paid instance with a disk at `/var/data` and set `STORAGE_DIR=/var/data` (as in `render.yaml`).
- On a free instance, leave `STORAGE_DIR` unset. Data is lost on restart, redeploy or spin-down.

## Author
Bharath Kumar · [GitHub](https://github.com/bharath71000-max) · [LinkedIn](https://linkedin.com/in/bharath-kumar-833471391)
