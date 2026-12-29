# TaskBoard

A lightweight full-stack productivity/task manager built with Node.js core modules (no third-party runtime dependencies).

## Features
- User registration and login with salted scrypt password hashing
- Persistent JSON data store (`data/db.json`, created automatically)
- Create, edit status, and delete tasks
- Task descriptions, priority, due date, and comments
- Filter by To do / In progress / Done
- Responsive browser UI

## Run
Requires Node.js 18 or newer.
```powershell
npm.cmd install
npm.cmd start
```
Open http://localhost:3002. To use another port:
```powershell
$env:PORT=3012
npm.cmd start
```

## Notes
This is an educational/demo application. Sessions are held in memory and reset when the server restarts. The JSON store is suitable for local demos, not production multi-user deployment. Use HTTPS, a production database, CSRF protection, rate limiting, and hardened session storage before public deployment.


## Deploy to Render

1. Push this folder to a GitHub repository and create a Render Web Service from it.
2. Runtime: Node; Build command: `npm install`; Start command: `npm start`; Health check path: `/health`.
3. Set `STORAGE_DIR=/var/data`.
4. Attach a persistent disk mounted at `/var/data`. Persistent disks require a paid Render service.
5. Deploy. Render provides the public URL.

The app uses Render's `PORT` automatically. The JSON database is stored under `STORAGE_DIR/data`. For production use, replace JSON storage and in-memory sessions with a managed database and durable session store, and add rate limiting, CSRF protection and secure cookies.
