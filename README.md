# ProjectFlow AI

An AI-powered project management and team collaboration platform built with the MERN stack (MongoDB, Express, React, Node.js) and TypeScript. ProjectFlow AI combines project tracking, Kanban task boards, sprint planning, team workload visibility, real-time notifications, workflow automation, and a context-aware Google Gemini AI assistant with user-approved actions.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Folder Structure](#folder-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Environment Variables](#environment-variables)
- [Database Setup & Demo Data](#database-setup--demo-data)
- [Running Locally](#running-locally)
- [Testing](#testing)
- [Production Build](#production-build)
- [Deployment](#deployment)
- [API Overview](#api-overview)
- [Security](#security)
- [Known Limitations](#known-limitations)
- [Future Improvements](#future-improvements)

---

## Overview

ProjectFlow AI is a full-stack, database-driven SaaS platform for managing projects, tasks, sprints, and teams. It features:

- **Role-based multi-tenant access** — organizations isolate all data; roles (`owner`, `admin`, `project_manager`, `team_lead`, `member`, `viewer`) are enforced server-side.
- **Real data everywhere** — every dashboard metric, chart, and report is computed live from MongoDB aggregations; nothing is hardcoded.
- **AI assistant with safe actions** — the Gemini assistant reads only authorized workspace context, answers project questions, and proposes actions (such as creating a task) that require explicit user approval before execution.
- **Real-time updates** — Socket.IO pushes notifications and task changes to authorized users within organization-scoped rooms.

---

## Features

### Project & Task Management
- Create, edit, archive, and delete projects with statuses (`planning`, `active`, `on_hold`, `completed`, `archived`), priorities, dates, goals, and team members
- Project health score computed from completion rate and overdue ratio
- 6-column Kanban board (`Backlog`, `To Do`, `In Progress`, `In Review`, `Blocked`, `Completed`) with native drag-and-drop and persisted status/position
- List/table view with search, project filter, and pagination
- Task detail drawer with edit, delete, priority, status, due date, estimated hours, tags, and assignee
- Subtasks, dependencies, and milestone/sprint linking in the schema

### Sprints, Timeline & Milestones
- Create, start, complete, and delete sprints (only one active sprint per project)
- Sprint stats: total/completed/overdue tasks and days remaining
- Gantt-style timeline with project bars, sprint overlays (active/planned/completed), and a "today" marker
- Milestones tracked with due dates and completion

### Team & Collaboration
- Organization membership management: add by email, change roles, remove members
- Owner protection: the organization owner cannot be removed and the last owner cannot be demoted
- Member profiles with assigned tasks, projects, and workload
- Workload balance across team members (open tasks + estimated hours)

### Analytics & Reports
- KPI summary: total tasks, completed, overdue, active projects, completion rate
- Daily completion trend line chart
- Task status distribution doughnut chart
- Team performance bar chart
- Project comparison table
- Milestone completion rate
- Date-range filter (7/14/30/90 days) and project filter
- CSV export of tasks

### AI Assistant (Google Gemini)
- Context-aware chat grounded in authorized workspace data (projects, tasks, sprints, milestones, workload)
- Refuses off-topic questions and never invents data
- Action proposal flow: AI proposes actions → user sees a preview → approves → backend validates and executes
- Conversation history with multiple conversations
- Server-side API key only; rate-limited (30 requests / 15 min)
- Graceful fallback to a clearly labelled **DEMO MODE** when no API key is configured
- Provider abstraction (`ai.provider.ts`) so other LLM providers can be added later

### Workflow Automation
- Rules with trigger (`task_created`, `task_status_changed`, `task_assigned`, `task_overdue`), conditions (`priority`, `status`, `projectId`), and actions (`create_notification`, `log_activity`)
- Enable/disable toggle, delete, and execution history
- Loop prevention via unique `(ruleId, entityId)` index
- Periodic overdue scan (every 5 minutes)

### Notifications & Real-time
- In-app notification bell with unread badge and dropdown
- Mark read, mark all read, delete
- Live push via Socket.IO (`notification:new`, `task:updated`)
- Organization-scoped rooms and JWT-authenticated socket handshake

### Authentication & Security
- Registration, login, logout, password reset (dev logs reset link)
- JWT access tokens (15 min, in memory) + rotating refresh tokens (7 days, HttpOnly cookie, SHA-256 hashed in DB)
- Automatic token refresh on 401
- NoSQL injection guard, Helmet, CORS allow-list, rate limiting (global 300/15min, auth 20/15min, AI 30/15min)
- Organization isolation enforced on every query

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React, TypeScript, Vite, Tailwind CSS v4, shadcn/ui (Base UI), Lucide React, React Router, TanStack Query, Axios, React Hook Form, Zod, Recharts, Socket.IO Client, date-fns |
| Backend | Node.js, Express 5, TypeScript, Mongoose, Socket.IO, JWT, bcryptjs, Zod, Helmet, CORS, express-rate-limit, Winston, Morgan |
| Database | MongoDB Atlas (M0 free tier for development) |
| AI | Google Gemini (`gemini-2.5-flash` by default) |
| Testing | Vitest, Supertest, React Testing Library, Playwright (configured) |
| Deployment | Vercel (frontend), Render (backend), MongoDB Atlas |

---

## Architecture

```mermaid
flowchart TB
    subgraph Client["Frontend (React + Vite + TypeScript)"]
        UI[Pages & Components]
        State[TanStack Query]
        SocketC[Socket.IO Client]
        API[Axios API Layer]
    end

    subgraph Server["Backend (Node.js + Express + TypeScript)"]
        Auth[Auth Module]
        Projects[Projects Module]
        Tasks[Tasks Module]
        Teams[Teams Module]
        Analytics[Analytics Module]
        AI[AI Assistant Module]
        Automation[Automation Module]
        Notify[Notifications Module]
        SocketS[Socket.IO Server]
    end

    subgraph Data["Data Layer"]
        MongoDB[(MongoDB Atlas)]
    end

    subgraph External["External Services"]
        Gemini[Google Gemini API]
    end

    UI --> State --> API --> Server
    SocketC <--> SocketS
    Auth --> MongoDB
    Projects --> MongoDB
    Tasks --> MongoDB
    Teams --> MongoDB
    Analytics --> MongoDB
    AI --> Gemini
    AI --> MongoDB
    Automation --> MongoDB
    Notify --> MongoDB
    Notify --> SocketS
```

### Authentication Flow

1. Client sends credentials to `POST /api/auth/login`.
2. Server verifies password, issues a 15-minute access JWT (returned in JSON, stored in memory) and a 7-day refresh token (HttpOnly, `SameSite=Lax` cookie; SHA-256 hash stored in `refreshtokens`).
3. Client attaches `Authorization: Bearer <accessToken>` and `x-org-id: <orgId>` to every request.
4. On 401, the Axios interceptor calls `POST /api/auth/refresh`, rotates the refresh token, and retries the original request once.
5. On page reload, the app calls `/api/auth/refresh` to restore the session.

### AI Request Flow

1. Client sends a message to `POST /api/ai/conversations/:id/messages`.
2. Server builds a permission-scoped context snapshot for the caller's organization (capped sizes).
3. Server calls the configured provider (Gemini or labelled demo fallback).
4. Server persists the assistant reply and any deterministic action proposals (e.g., "create task").
5. Nothing executes until the user clicks **Approve**; the approve endpoint re-validates permissions and input before executing.

---

## Folder Structure

```text
projectflow-ai/
├── client/                        # React + Vite frontend
│   ├── src/
│   │   ├── components/
│   │   │   ├── ui/                # shadcn/ui components
│   │   │   ├── layout/            # AppShell, NotificationBell
│   │   │   ├── auth/              # AuthLayout, ProtectedRoute
│   │   │   ├── dashboard/         # MetricCard, BurndownChart, widgets
│   │   │   └── tasks/             # TaskCard, TaskDetailDrawer
│   │   ├── pages/                 # Auth, Dashboard, Projects, Tasks,
│   │   │                          # Team, Timeline, Sprints, Reports,
│   │   │                          # AI Assistant, Automations
│   │   ├── context/               # AuthContext
│   │   ├── lib/                   # api client, socket, utils
│   │   ├── types/                 # Shared frontend types
│   │   └── App.tsx
│   ├── .env
│   └── package.json
├── server/                        # Node.js + Express backend
│   ├── src/
│   │   ├── config/                # env, db, logger
│   │   ├── middleware/            # auth, errorHandler, sanitize
│   │   ├── models/                # Mongoose schemas
│   │   ├── modules/
│   │   │   ├── auth/
│   │   │   ├── projects/
│   │   │   ├── tasks/
│   │   │   ├── team/
│   │   │   ├── sprints/
│   │   │   ├── dashboard/
│   │   │   ├── analytics/
│   │   │   ├── ai/
│   │   │   ├── automation/
│   │   │   └── notifications/
│   │   ├── sockets/               # Socket.IO setup
│   │   ├── utils/                 # tokens, pagination, AppError
│   │   └── index.ts
│   ├── scripts/seed.ts            # Demo data seed
│   ├── tests/                     # Vitest + Supertest specs
│   ├── .env
│   ├── .env.example
│   └── package.json
├── docs/                          # Architecture, API, security docs
├── e2e/                           # Playwright specs
├── .gitignore
├── README.md
└── package.json
```

---

## Prerequisites

- **Node.js** 20.19+ or 22.12+ (tested on Node.js 26.x)
- **npm** 11+
- **Git**
- **MongoDB Atlas** account (free M0 tier is sufficient) — or a local MongoDB instance
- **Google Gemini API key** (optional — the app runs in labelled demo mode without one)

---

## Installation

```bash
git clone https://github.com/<your-username>/projectflow-ai.git
cd projectflow-ai

# Backend
cd server
npm install

# Frontend
cd ../client
npm install
```

---

## Environment Variables

### Backend — `server/.env`

Copy `server/.env.example` to `server/.env` and fill in the values:

```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/projectflow?retryWrites=true&w=majority
JWT_SECRET=<at-least-32-random-characters>
JWT_REFRESH_SECRET=<at-least-32-random-characters>
GEMINI_API_KEY=<optional-gemini-api-key>
GEMINI_MODEL=gemini-2.5-flash
CLIENT_URL=http://localhost:5173
```

> `JWT_SECRET` and `JWT_REFRESH_SECRET` are validated at startup and must be at least 32 characters. Never commit `.env` — it is excluded by `.gitignore`.

### Frontend — `client/.env`

```env
VITE_API_URL=http://localhost:5000
```

---

## Database Setup & Demo Data

1. Create a free **M0 cluster** on [MongoDB Atlas](https://cloud.mongodb.com).
2. Create a database user (**Database Access**).
3. Add your IP or `0.0.0.0/0` for local development (**Network Access**).
4. Copy the Node.js connection string and append `/projectflow` as the database name.
5. Put it in `server/.env` as `MONGODB_URI`.

### Seed demo data

The seed script creates clearly labelled **sample data** for `test@example.com` / `password123`: a workspace, 4 team members, 3 projects, 12 tasks, 3 sprints, 4 milestones, and activity logs.

```bash
cd server
npm run seed
```

> Demo data is for development only. The seeded user can be used to explore all features locally.

---

## Running Locally

Open two terminals:

**Terminal 1 — backend**
```bash
cd server
npm run dev
```

Expected:
```
[info]: MongoDB connected: <host>
[info]: Server running on http://localhost:5000 (development)
```

**Terminal 2 — frontend**
```bash
cd client
npm run dev
```

Open `http://localhost:5173`.

Log in with the seeded demo account (`test@example.com` / `password123`) or register a new account.

---

## Testing

Test suites are written for backend (Vitest + Supertest), frontend (Vitest + React Testing Library), and end-to-end (Playwright).

```bash
# Backend tests
cd server
npm run test

# Frontend tests
cd client
npm run test

# E2E (requires both dev servers running)
cd projectflow-ai
npx playwright test
```

Coverage includes:
- Auth: register, duplicate email 409, login, wrong password 401, `/me` auth guard, invalid token
- Organization isolation: cross-org project/task access returns 404; spoofed `x-org-id` returns 403
- RBAC: viewer cannot create projects; owner/last-owner protections
- Projects & tasks: CRUD, Kanban move, pagination
- Analytics: overview payload shape

> **Honest status:** the backend suite is written and configured to run against an in-memory MongoDB (`mongodb-memory-server`). If you encounter environment issues on Windows (e.g., native binding errors from npm optional dependencies), ensure `vitest@^3` and a clean `npm install` are in place. Do not report tests as passing unless they have actually been executed.

---

## Production Build

```bash
# Backend
cd server
npm run build
npm start

# Frontend
cd client
npm run build
npm run preview
```

The frontend uses route-level code splitting (`React.lazy` + `Suspense`) to keep initial bundles small.

---

## Deployment

### MongoDB Atlas
1. Create an M0 cluster and a database user.
2. Under **Network Access**, allow your backend host (Render) IP or use `0.0.0.0/0` (note the security trade-off).
3. Copy the connection string and set `MONGODB_URI` in the backend host's environment variables.

### Backend (Render)
1. Create a new **Web Service** and connect the GitHub repo.
2. Root directory: `server`
3. Build command: `npm install && npm run build`
4. Start command: `npm start`
5. Add environment variables: `NODE_ENV=production`, `PORT`, `MONGODB_URI`, `JWT_SECRET`, `JWT_REFRESH_SECRET`, `GEMINI_API_KEY`, `GEMINI_MODEL`, `CLIENT_URL` (your Vercel URL).
6. Deploy and verify `GET https://<your-backend>/api/health` returns `{"success":true,...}`.

### Frontend (Vercel)
1. Import the GitHub repo, set **Root Directory** to `client`.
2. Framework preset: **Vite**.
3. Build command: `npm run build`; output directory: `dist`.
4. Add environment variable `VITE_API_URL=https://<your-backend-url>`.
5. Deploy and test all routes.

> CORS is restricted to `CLIENT_URL`; make sure it matches the deployed frontend URL exactly. Authentication cookies require `NODE_ENV=production` and HTTPS, which Vercel/Render provide.

---

## API Overview

All endpoints are prefixed with `/api`. Protected routes require `Authorization: Bearer <accessToken>` and `x-org-id: <orgId>`.

| Area | Endpoints |
|------|-----------|
| Health | `GET /api/health` |
| Auth | `POST /api/auth/register`, `/login`, `/refresh`, `/logout`, `/forgot-password`, `/reset-password`; `GET /api/auth/me` |
| Dashboard | `GET /api/dashboard` |
| Projects | `GET/POST /api/projects`; `GET/PATCH/DELETE /api/projects/:id` |
| Tasks | `GET/POST /api/tasks`; `GET/PATCH/DELETE /api/tasks/:id`; `PATCH /api/tasks/:id/move` |
| Team | `GET/POST /api/team`; `GET /api/team/:userId`; `PATCH /api/team/:userId/role`; `DELETE /api/team/:userId` |
| Sprints | `GET/POST /api/sprints`; `GET/PATCH/DELETE /api/sprints/:id`; `POST /api/sprints/:id/tasks` |
| Analytics | `GET /api/analytics/overview?range=30&projectId=...`; `GET /api/analytics/export` |
| AI | `GET/POST /api/ai/conversations`; `GET/DELETE /api/ai/conversations/:id`; `POST /api/ai/conversations/:id/messages`; `POST /api/ai/conversations/:id/actions/:actionId/approve` |
| Automations | `GET/POST /api/automations/rules`; `PATCH/DELETE /api/automations/rules/:id`; `GET /api/automations/executions` |
| Notifications | `GET /api/notifications`; `GET /api/notifications/unread-count`; `PATCH /api/notifications/:id/read`; `POST /api/notifications/read-all`; `DELETE /api/notifications/:id` |

Responses use a consistent envelope: `{ "success": true, "data": ... }` or `{ "success": false, "message": "..." }`.

---

## Security

- Passwords hashed with bcryptjs (12 rounds)
- Access tokens in memory; refresh tokens HttpOnly, `SameSite=Lax`, `Secure` in production, rotated on every refresh
- Organization isolation enforced server-side on every query (`orgId` filter + membership check)
- RBAC ranks: `owner > admin > project_manager > team_lead > member > viewer`
- Input validation with Zod on all mutating endpoints
- NoSQL injection guard rejects `$`-prefixed and dotted keys in body/query/params
- Helmet security headers; explicit CORS allow-list
- Rate limits: global 300/15min, auth 20/15min, AI 30/15min
- AI API key stored server-side only; context is capped and permission-scoped; AI actions require user approval
- Error responses never leak stack traces in production
- `.env` excluded from version control

See [docs/SECURITY.md](docs/SECURITY.md) for the full checklist.

---

## Known Limitations

- **Email delivery is not wired** — password reset and invitations log to the server console in development. Integrate Resend/SendGrid/Nodemailer for production.
- **Email verification** is modelled on the user schema but not enforced yet.
- **File attachments** are in the schema but upload handling is not implemented.
- **Comments, mentions, and search** modules are planned; the schemas and UI hooks are partially prepared.
- **AI action proposals** use a deterministic heuristic for phrasing like "create a task: ..." — full LLM tool-calling is a future enhancement.
- **MongoDB Atlas M0** free tier is suitable for development/demo; production should use a paid tier with backups.
- **Test suite execution** on Windows can be affected by npm optional-dependency issues with native bindings; see the Testing section.

---

## Future Improvements

- Full LLM tool/function calling for richer AI actions with approval
- Real-time collaborative Kanban (live cursors, presence)
- File attachments via S3-compatible storage
- Email verification and transactional email (invitations, digests)
- Global search across projects, tasks, users, comments, milestones
- Calendar view for tasks and milestones
- PDF report export
- GitHub Actions CI running lint, typecheck, unit tests, and Playwright
- Docker Compose for one-command local setup
- Audit log export and organization-level settings

---

## License

This project is provided for educational and portfolio purposes.

---

## Acknowledgments

- [shadcn/ui](https://ui.shadcn.com/) and [Base UI](https://base-ui.com/) for accessible components
- [Recharts](https://recharts.org/) for charts
- [Google Gemini](https://ai.google.dev/) for the AI assistant
- [MongoDB Atlas](https://www.mongodb.com/atlas) for managed database hosting
