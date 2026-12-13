# FrontRow — Event Ticket Booking System

FrontRow is a full-stack Event Ticket Booking System built with **TypeScript**, **Express**, **SQLite** (`node:sqlite`), **React**, and **Tailwind CSS**, following a **Test-Driven Development (Red-Green-Refactor)** workflow.

## Key Features

- **JWT Authentication & Role-Based Access Control**
  - User registration and login (`scrypt` salted password hashing + JWT bearer tokens).
  - Clear separation between regular customers (`user`) and administrators (`admin`).
- **Event Management & Search**
  - Upcoming events listing sorted chronologically (`GET /api/events`).
  - Multi-criteria search across event name, venue, event code, category, date range, and price range (`GET /api/events/search`).
  - Admin-only creation, updates, deletion, and seat replenishment with case-insensitive unique `eventCode` enforcement.
- **Transactional Ticket Booking & Cancellation**
  - Atomic seat reservation using SQLite `BEGIN IMMEDIATE` write transactions so concurrent requests cannot oversell remaining seats.
  - Rejects invalid ticket counts, past/started events, and over-capacity requests without altering seat inventory.
  - Locks `totalPrice` to the event's ticket price at the time of booking.
  - Owner-only cancellation before event start time, returning seats to inventory and preventing double cancellation.
- **Editorial Box-Office SPA**
  - Clean responsive React + Tailwind CSS interface for browsing upcoming events, filtering, booking seats, managing personal bookings, and administering events.

---

## Project Structure

```text
├── backend/
│   ├── src/
│   │   ├── app.ts                 # Express app composition
│   │   ├── server.ts              # HTTP entrypoint & demo catalog seed
│   │   ├── db/                    # SQLite connection, schema, transaction helper, seed
│   │   ├── errors/                # Typed HTTP AppError hierarchy
│   │   ├── middleware/            # JWT auth, admin guard, error handler
│   │   ├── models/                # Shared domain types
│   │   ├── repositories/          # SQLite persistence layer
│   │   ├── services/              # Business rules & validation coordination
│   │   ├── controllers/           # HTTP request parsing & Zod validation
│   │   └── routes/                # Express routers
│   └── tests/                     # Vitest + Supertest integration test suites
├── frontend/
│   ├── src/
│   │   ├── api/                   # Typed fetch client
│   │   ├── components/            # Navbar, EventCard, BookingModal
│   │   ├── context/               # Auth session provider
│   │   ├── pages/                 # AuthPage, EventsPage, MyBookingsPage, AdminPage
│   │   └── utils/                 # Formatting and date helpers
│   └── tests/                     # React Testing Library SPA tests
├── prompts/                       # Raw exported AI session history
├── docs/screenshots/              # Application screenshots
├── TEST_REPORT.md                 # Detailed test and coverage report
└── package.json                   # Workspace-level convenience scripts
```

---

## Local Setup & Running

### Prerequisites

- **Node.js 22.13+ / 24+** (uses built-in `node:sqlite` for zero-dependency disk SQLite persistence)
- **npm 10+**

### 1. Install Dependencies

```bash
npm --prefix backend install
npm --prefix frontend install
```

### 2. Configure Environment (Optional)

Defaults work out of the box, or copy `backend/.env.example` to `backend/.env`:

```env
PORT=4000
JWT_SECRET=change-this-in-production
DATABASE_PATH=./data/frontrow.db
ADMIN_EMAIL=admin@frontrow.local
ADMIN_PASSWORD=AdminPass123!
```

### 3. Run Locally

Start the backend API (`http://localhost:4000`) and Vite frontend (`http://localhost:5173`) in two terminals:

```bash
npm run dev:backend
```

```bash
npm run dev:frontend
```

The Vite dev server proxies `/api/*` requests directly to `http://localhost:4000`.

### Demo Accounts (Auto-Seeded on First Server Start)

| Role | Email | Password |
| :--- | :--- | :--- |
| **Admin** | `admin@frontrow.local` | `AdminPass123!` |
| **Customer** | `alex@frontrow.local` | `UserPass123!` |

*(You can also register any new customer account directly from the sign-in screen.)*

---

## Running Tests & Production Builds

```bash
# Run all backend and frontend tests
npm test

# Run backend tests with v8 coverage report
npm --prefix backend run test:coverage

# Type-check and build both packages
npm run build
```

See [TEST_REPORT.md](./TEST_REPORT.md) for the full breakdown of the 25 passing tests and coverage metrics.

---

## API Reference

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Public | Register a new customer account |
| `POST` | `/api/auth/login` | Public | Authenticate and receive a JWT |
| `GET` | `/api/events` | Protected | List upcoming events sorted by date |
| `GET` | `/api/events/search` | Protected | Filter by `q`, `name`, `venue`, `category`, `startDate`, `endDate`, `minPrice`, `maxPrice` |
| `POST` | `/api/events` | Admin | Create a new event (enforces unique `eventCode`) |
| `PUT` | `/api/events/:id` | Admin | Update event details |
| `DELETE` | `/api/events/:id` | Admin | Delete an event |
| `POST` | `/api/events/:id/add-seats` | Admin | Add `{ "seats": number }` to an event |
| `POST` | `/api/events/:id/book` | Protected | Book `{ "tickets": number }` for an upcoming event |
| `GET` | `/api/bookings/me` | Protected | List the logged-in user's bookings |
| `POST` | `/api/bookings/:id/cancel` | Owner | Cancel a booking before the event starts and restore seats |

---

## Screenshots

> **Note:** Automated headless browser capture was unavailable during setup because Chrome remote debugging was not active in the local environment. After starting the app (`npm run dev:backend` & `npm run dev:frontend`) and opening `http://localhost:5173`, add screenshots of the Upcoming Events, Booking Modal, My Bookings, and Admin Console views into `docs/screenshots/` and link them below:
>
> - `docs/screenshots/events-dashboard.png`
> - `docs/screenshots/booking-modal.png`
> - `docs/screenshots/my-bookings.png`
> - `docs/screenshots/admin-console.png`

---

## My AI Usage

### Tools Used
- **Google Antigravity (Gemini)**: Used as an interactive engineering pair directly inside the project workspace for architecture planning, TDD test authoring, backend/frontend implementation, and build troubleshooting.

### How I Used AI
- **TDD Scaffolding & Edge-Case Design**: Drafted Supertest integration test suites (`auth.test.ts`, `events.test.ts`, `bookings.test.ts`) first, verified failing **Red** states before writing route/service/repository code, and added concurrency tests (`Promise.all`) to verify SQLite `BEGIN IMMEDIATE` transaction locking prevents overselling.
- **Layered Backend & Frontend Implementation**: Built a clean separation between HTTP controllers, Zod schemas, business-rule services, and SQLite repositories, along with a Tailwind + React SPA and React Testing Library tests.
- **Environment Debugging**: Diagnosed a Windows Application Control block on Rollup's native `.node` binary during Vitest/Vite runs and resolved it cleanly by pinning `rollup` to `@rollup/wasm-node`, plus fixed a controlled numeric input bug caught by the frontend BookingModal test.

### Reflection on Workflow Impact
- Working in explicit Red-Green-Refactor slices kept AI generation tightly bounded: every endpoint and business rule had a failing test contract first, which surfaced subtle requirements early (such as snapshotting `totalPrice` at booking time, blocking admins from cancelling another user's booking, and handling controlled number inputs in React).
- Every commit includes AI co-authorship attribution, and the unedited session transcript is preserved in [`prompts/`](./prompts/).

