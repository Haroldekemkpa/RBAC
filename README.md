# Team Task Manager

A full-stack, multi-role task management web application. Teams can create projects, assign tasks, track progress, and manage members through role-based dashboards. Built as a demonstration of full-stack development with authentication, role-based access control, and a REST API.

> **Note:** This is a portfolio/demo project. All data is generic sample data — it contains no real users, companies, or confidential information.

**Live demo:** _add your deployed URL here_
**Repository:** _add your GitHub repo URL here_

---

## Features

- **JWT authentication** — secure sign up, log in, and log out with hashed passwords (bcrypt).
- **Role-based access control (RBAC)** — three roles (Admin, Manager, Member), each with its own dashboard and permissions enforced on the API, not just the UI.
- **Projects** — create, view, edit, and delete projects based on role permissions.
- **Tasks** — full CRUD with title, description, status (To Do / In Progress / Done), priority, due date, and assignee.
- **Filtering & search** — filter tasks by status, assignee, and priority.
- **Role-aware dashboard** — Admins see overall stats (total users, tasks by status); Managers see their team's work; Members see tasks assigned to them.
- **Responsive design** — works across mobile and desktop.
- **Form validation & clear error handling** — with helpful empty states.

### Roles at a glance

| Capability | Admin | Manager | Member |
|---|:---:|:---:|:---:|
| Manage users & assign roles | ✅ | — | — |
| View all projects & tasks | ✅ | Team only | Assigned only |
| Create / edit / delete projects | ✅ | ✅ | — |
| Create & assign tasks | ✅ | ✅ | — |
| Update status of own tasks | ✅ | ✅ | ✅ |
| View dashboard stats | ✅ | Team scope | Personal scope |

---

## Tech Stack

**Frontend**
- Next.js (React) with TypeScript
- Tailwind CSS

**Backend**
- Node.js with Express
- REST API
- JWT authentication + bcrypt password hashing

**Database**
- PostgreSQL
- Prisma (ORM)

**Tooling & Deployment**
- Git & GitHub
- Frontend on Vercel
- Backend & database on Render or Railway

---

## Getting Started

### Prerequisites

- Node.js 18+ and npm
- PostgreSQL 14+ (local install or a hosted instance)
- Git

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd team-task-manager
```

### 2. Set up the backend

```bash
cd server
npm install
```

Create a `.env` file in the `server` directory:

```env
PORT=5000
DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/task_manager"
JWT_SECRET="your_long_random_secret"
CLIENT_URL="http://localhost:3000"
```

Run the database migration and seed sample data:

```bash
npx prisma migrate dev --name init
npm run seed
```

Start the backend:

```bash
npm run dev
```

The API runs at `http://localhost:5000`.

### 3. Set up the frontend

```bash
cd ../client
npm install
```

Create a `.env.local` file in the `client` directory:

```env
NEXT_PUBLIC_API_URL="http://localhost:5000/api"
```

Start the frontend:

```bash
npm run dev
```

The app runs at `http://localhost:3000`.

---

## Demo Login Credentials

The seed script creates the following sample accounts:

| Role | Email | Password |
|---|---|---|
| Admin | admin@example.com | Demo1234! |
| Manager | manager@example.com | Demo1234! |
| Member | member@example.com | Demo1234! |

> These are demo-only credentials for a portfolio app. Change or remove them before any real use.

---

## Project Structure

```
team-task-manager/
├── client/                 # Next.js frontend
│   ├── components/         # Reusable UI components
│   ├── pages/              # Routes and views
│   ├── lib/                # API helpers, auth utilities
│   └── styles/             # Tailwind config and global styles
│
├── server/                 # Express backend
│   ├── src/
│   │   ├── routes/         # API route definitions
│   │   ├── controllers/    # Request handlers
│   │   ├── middleware/     # Auth + RBAC checks
│   │   ├── models/         # Prisma schema access
│   │   └── index.js        # App entry point
│   ├── prisma/
│   │   ├── schema.prisma   # Database schema
│   │   └── seed.js         # Sample data seed script
│   └── .env                # Environment variables (not committed)
│
└── README.md
```

---

## API Overview

All protected routes require an `Authorization: Bearer <token>` header. Role checks are enforced in middleware on the server.

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/api/auth/register` | Create a new account | Public |
| POST | `/api/auth/login` | Log in and receive a JWT | Public |
| GET | `/api/users` | List users | Admin |
| PATCH | `/api/users/:id/role` | Update a user's role | Admin |
| GET | `/api/projects` | List projects (scoped by role) | Auth |
| POST | `/api/projects` | Create a project | Admin, Manager |
| PATCH | `/api/projects/:id` | Update a project | Admin, Manager |
| DELETE | `/api/projects/:id` | Delete a project | Admin, Manager |
| GET | `/api/tasks` | List tasks (filterable) | Auth |
| POST | `/api/tasks` | Create & assign a task | Admin, Manager |
| PATCH | `/api/tasks/:id` | Update a task | Role-dependent |
| DELETE | `/api/tasks/:id` | Delete a task | Admin, Manager |

---

## Deployment

1. **Database** — provision a PostgreSQL instance on Render or Railway and copy its connection string.
2. **Backend** — deploy the `server` directory to Render or Railway. Set `DATABASE_URL`, `JWT_SECRET`, and `CLIENT_URL` as environment variables. Run the migration and seed on first deploy.
3. **Frontend** — deploy the `client` directory to Vercel. Set `NEXT_PUBLIC_API_URL` to your live backend URL.

> **Security:** Never commit `.env` files. Keep all database URLs, JWT secrets, and API keys in environment variables on the hosting platform.

---

## Screenshots

_Add screenshots here once deployed — capturing each role's dashboard is a good way to show the role-based access in action._

- Admin dashboard
- Manager project & task view
- Member task list
- Login screen

---

## License

Released under the MIT License. Free to use as a learning and reference project.
