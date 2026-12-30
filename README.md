# TaskBoard

> Lightweight task manager built with only Node.js core modules.

**Live Demo:** https://taskboard-71m4.onrender.com

## Features

- Register and log in (salted `scrypt` password hashes)
- Create and delete tasks, change task status
- Task descriptions, priorities, due dates, and comments
- Filter tasks by To Do, In Progress, and Done
- Task completion counter
- Each user sees only their own tasks

## Screenshots

![Home Page](screenshots/home-page.png)

![Login Page](screenshots/login-page.png)

![Task Dashboard](screenshots/task-dashboard.png)

![Task List](screenshots/task-list.png)

![Task Management](screenshots/task-management.png)

![Task Dashboard - Additional View](screenshots/task-dashboard-2.png)

## Tech Stack

Node.js (`http`, `fs`, `crypto`) · HTML · CSS · JavaScript · JSON file storage · Render

## Project Structure

```text
├── server.js
├── public/
│   ├── index.html
│   ├── app.js
│   └── style.css
├── render.yaml
├── package.json
└── data/
    └── db.json  # Created at runtime
```

## Run Locally

**Requirements:** Node.js 22 or later.

Clone the repository:

```bash
git clone https://github.com/bharath71000-max/TaskBoard.git
cd TaskBoard
```

Install dependencies:

```bash
npm install
```

Start the application:

```bash
npm start
```

Open your browser:

http://localhost:3002

### Windows Users – Alternative Commands

If `npm install` or `npm start` does not work in Windows PowerShell, try:

Install dependencies:

```bash
npm.cmd install
```

Start the application:

```bash
npm.cmd start
```

Then open http://localhost:3002 in your browser.

## Environment Variables

| Name | Purpose | Default |
|---|---|---|
| `PORT` | Server port | `3002` |
| `STORAGE_DIR` | Folder that holds `data/` | Project folder |

## Deployment (Render)

- Runtime: Node.js
- Build command: `npm install`
- Start command: `npm start`
- Health check: `/health`
- For permanent data storage, use a paid instance with a persistent disk mounted at `/var/data` and set `STORAGE_DIR=/var/data` (as configured in `render.yaml`).
- On a free instance, data may be lost on restart, redeploy, or spin-down.

## Author

**Bharath Kumar**

- [GitHub]: (https://github.com/bharath71000-max)
- [LinkedIn]: (https://linkedin.com/in/bharath-kumar-833471391)
