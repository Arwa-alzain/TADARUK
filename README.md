 <div align="center">

<img src="artifacts/tadaruk/public/brand-logo.png" alt="TADARUK logo" width="220" />

# TADARUK | تدارك

### Report. Track. Resolve.

**An intelligent maintenance management platform, from reporting an issue to confirming its resolution.**

</div>

TADARUK brings maintenance reports into one place. It uses AI-assisted analysis to turn written or spoken issue descriptions into structured tickets, route them to the appropriate technician, and track repairs through completion.

The platform connects three roles: **Reporters** submit and track issues, **Technicians** manage assigned tasks and document repairs, and **Operations Managers** oversee tickets, branches, and teams. Completed repairs also contribute to a shared knowledge base for future reference.

---

## Table of Contents

- [Key Features](#key-features)
- [User Roles](#user-roles)
- [Technology Stack](#technology-stack)
- [Project Requirements](#project-requirements)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Running the Application](#running-the-application)
- [Available Scripts](#available-scripts)
- [Database](#database)
- [Project Structure](#project-structure)
- [Demo](#demo)
- [Testing and Validation](#testing-and-validation)
- [My Contribution](#my-contribution)
- [License](#license)

---

## Key Features

- **AI-Assisted Reporting:** Analyze written or spoken maintenance descriptions and help transform them into structured maintenance tickets.
- **Ticket Management:** Create, track, assign, and update maintenance requests throughout their lifecycle.
- **Role-Based Access Control:** Provide different workspaces and permissions based on user roles.
- **Technician Assignment:** Organize maintenance requests and route them to the appropriate technicians.
- **Branch Management:** Manage maintenance operations across multiple branches.
- **Repair Documentation:** Allow technicians to document repair progress and completed work.
- **Ticket History and Notifications:** Keep track of ticket updates, events, and related notifications.
- **Knowledge Base:** Retain completed repair information to support future maintenance operations.
- **AI Integration:** Support AI-powered functionality through the backend.

## User Roles

| Role | Responsibilities |
|---|---|
| **Reporter** | Submit maintenance requests, provide issue details, and track ticket progress. |
| **Technician** | View assigned tickets, manage repair tasks, and document completed work. |
| **Operations Manager** | Oversee maintenance tickets, manage branches and teams, and monitor operations. |

---

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React 19.1.0, TypeScript 5.9 |
| Build Tool | Vite 7.3 |
| Styling | Tailwind CSS 4 |
| UI Components | Radix UI, Lucide React |
| Backend | Node.js, Express 5 |
| Database | PostgreSQL |
| ORM | Drizzle ORM 0.45 |
| Validation | Zod |
| Data Fetching | TanStack Query |
| AI Integration | Anthropic SDK |
| Package Manager | pnpm 12 |

---

## Project Requirements

Before running the project, make sure you have the following installed:

- **Node.js:** Version 24 or compatible.
- **pnpm:** Version 12.
- **Git:** For cloning the repository.
- **PostgreSQL:** A configured database instance.

The project uses a pnpm workspace structure to manage the frontend, backend, and shared packages.

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Arwa-alzain/TADARUK.git
cd TADARUK
```

### 2. Install Dependencies

```bash
pnpm install
```

### 3. Configure Environment Variables

Configure the required backend environment variables before starting the API server.

See the [Environment Variables](#environment-variables) section below.

---

## Environment Variables

The backend uses environment variables to configure the database connection, session management, and optional AI integration.

| Variable | Required | Description |
|---|---|---|
| `DATABASE_URL` | Yes | PostgreSQL database connection string. |
| `SESSION_SECRET` | Yes | Secret used to sign demo session cookies. |
| `PORT` | Yes | Port used by the backend API server. |
| `ANTHROPIC_API_KEY` | Optional | API key for Anthropic AI integration. |
| `ANTHROPIC_AUTH_TOKEN` | Optional | Alternative Anthropic authentication method. |
| `TADARUK_AI_MODEL` | Optional | AI model configuration. |
| `LOG_LEVEL` | Optional | Backend logging level. |
| `NODE_ENV` | Optional | Runtime environment, such as development or production. |
| `TADARUK_ALLOW_DEMO_SEED` | Optional | Controls demo data seeding in Vercel environments. |

Example configuration:

```env
DATABASE_URL=your_postgresql_connection_string
SESSION_SECRET=your_generated_random_secret
PORT=3001
ANTHROPIC_API_KEY=your_anthropic_api_key
LOG_LEVEL=info
NODE_ENV=development
```

**Important:**

- Replace the example values with your own configuration.
- Never commit real database credentials, API keys, or session secrets.
- Environment variables must be available to the backend process before it starts.
- The application reads these values through `process.env`; configure them in your shell or deployment environment.

---

## Running the Application

The project contains separate frontend and backend packages.

### 1. Start the Backend

Configure the required environment variables, including `DATABASE_URL` and `SESSION_SECRET`, then run:

```bash
PORT=3001 pnpm --filter @workspace/api-server dev
```

### 2. Start the Frontend

Open a separate terminal in the project root and run:

```bash
pnpm --filter @workspace/tadaruk dev
```

The Vite development server uses port `5173` by default.

**Note:** The current Vite configuration does not define a development proxy for `/api`. Local frontend-to-backend API routing may therefore require additional configuration.

---

## Available Scripts

### Root Workspace

| Command | Description |
|---|---|
| `pnpm install` | Install project dependencies. |
| `pnpm build` | Run type checking and build available workspace packages. |
| `pnpm typecheck` | Run TypeScript checks across configured packages. |

### Frontend

| Command | Description |
|---|---|
| `pnpm --filter @workspace/tadaruk dev` | Start the frontend development server. |
| `pnpm --filter @workspace/tadaruk build` | Build the frontend for production. |
| `pnpm --filter @workspace/tadaruk serve` | Preview the production frontend build. |

### Backend

| Command | Description |
|---|---|
| `pnpm --filter @workspace/api-server dev` | Build and start the backend server. |
| `pnpm --filter @workspace/api-server build` | Build the API server. |
| `pnpm --filter @workspace/api-server start` | Start the built backend server. |
| `pnpm --filter @workspace/api-server typecheck` | Run backend TypeScript checks. |

---

## Database

TADARUK uses **PostgreSQL** as its relational database and **Drizzle ORM** for database access and schema management.

The database layer is maintained in the `lib/db` workspace package.

The database connection is configured through the `DATABASE_URL` environment variable.

To apply the database schema using Drizzle Kit, run:

```bash
pnpm --filter @workspace/db push
```

Make sure the database connection is configured correctly before running database commands.

---

## Project Structure

```text
TADARUK/
│
├── artifacts/
│   ├── tadaruk/
│   │   ├── public/
│   │   └── src/                  # React frontend
│   │
│   └── api-server/
│       └── src/                  # Express backend and API routes
│
├── lib/
│   ├── db/                        # Database connection and schema
│   ├── api-client-react/          # Frontend API client
│   ├── api-zod/                   # API validation schemas
│   └── ticket-linking/            # Ticket-related shared logic
│
├── scripts/                       # Project scripts
├── attached_assets/                # Shared project assets
│
├── package.json
├── pnpm-lock.yaml
├── pnpm-workspace.yaml
└── README.md
```

---

## Demo

**Live Demo:** [TADARUK](https://tadarukk.vercel.app/).

---

## Testing and Validation

The project includes TypeScript validation and production build checks.

Run the following commands from the project root:

### Type Checking

```bash
pnpm typecheck
```

### Production Build

```bash
pnpm build
```

These commands help verify TypeScript correctness and ensure that the configured workspace packages can be built.

**Note:** No dedicated automated test script was identified in the inspected package configurations.

---

## My Contribution

### Database Setup and Backend Integration

I contributed to preparing and organizing the project database and verifying its integration with the backend.

My responsibilities included:

- Reviewing database tables and relationships between tickets and users.
- Organizing demo reporter accounts and assigning tickets to their corresponding owners.
- Verifying that ticket data was correctly retrieved from the database and displayed in the application interface.
- Checking data consistency and ticket-related behavior according to user roles and permissions.
- Configuring and testing the database connection locally using Supabase.
- Validating that the backend could retrieve the expected database records before the deployment stage.

### Supabase and Vercel Integration

I configured and verified the Supabase database connection in the local development environment and checked that the application retrieved and displayed the expected data.

The final integration of the prototype with Vercel and its deployment configuration were handled by my teammate, Fatimah.

---

## License

This project is licensed under the MIT License.
