# Project Pulse

A full-stack project and task management app built for an assessment checklist: authentication, RBAC, REST APIs, relational data, dashboard metrics, validation states, and responsive UI polish.

The backend is written in Python with the standard library HTTP server and SQLite.

## Run

```bash
npm install
npm run dev
```

- Frontend: http://localhost:5173
- Backend: http://localhost:4000

You only need Node dependencies for the React/Vite frontend tooling. The Python backend uses standard-library modules, so no pip install is required.

## Demo Accounts

All demo passwords are `password123`.

- `admin@pulse.test` - Admin
- `manager@pulse.test` - Manager
- `member@pulse.test` - Member

## API Coverage

- `POST /api/auth/login`
- `POST /api/auth/register`
- `GET /api/auth/me`
- `GET /api/dashboard`
- `GET /api/users`
- `GET /api/projects`
- `POST /api/projects`
- `GET /api/projects/:id`
- `PUT /api/projects/:id`
- `DELETE /api/projects/:id`
- `GET /api/projects/:id/tasks`
- `POST /api/projects/:id/tasks`
- `PATCH /api/tasks/:id`
