# Test Report — FrontRow Event Ticket Booking System

**Date:** 2026-12-13  
**Runner:** Vitest v3.2.7 (Supertest for backend HTTP integration tests against real SQLite files; React Testing Library + jsdom for frontend SPA tests)

---

## Summary

| Suite | Command | Files | Passed | Failed | Duration |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Backend API (`backend/tests/*.test.ts`) | `npm --prefix backend run test:coverage` | 3 | **22** | 0 | 4.77s |
| Frontend SPA (`frontend/tests/app.test.tsx`) | `npm --prefix frontend test` | 1 | **3** | 0 | 7.80s |
| **Total** | `npm test` | **4** | **25** | **0** | **12.57s** |

---

## Backend Test Cases (22 / 22 Passed)

### 1. `backend/tests/auth.test.ts` (7 passed)
- Registers a new user and returns a signed JWT without leaking `passwordHash` (`201`)
- Ignores client-supplied `role: "admin"` during public registration (`201`, role forced to `user`)
- Rejects duplicate email registration case-insensitively (`409`)
- Rejects invalid registration payloads (`400`)
- Logs in an existing registered user and returns a valid JWT (`200`)
- Logs in the seeded admin user (`200`, `role: "admin"`)
- Rejects invalid credentials (`401`)

### 2. `backend/tests/events.test.ts` (8 passed)
- Rejects unauthenticated requests to protected `/api/events` (`401`)
- Prevents non-admin users from creating, updating, or deleting events (`403`)
- Allows admins to create events and rejects duplicate `eventCode` values case-insensitively (`201` / `409`)
- Rejects invalid event fields such as negative price or non-integer seats (`400`)
- Returns only upcoming events from `GET /api/events`, sorted chronologically (`200`)
- Filters events via `GET /api/events/search` by category, price range, venue, and date range (`200`)
- Updates events while allowing an event to retain its own `eventCode` and rejecting collisions with other events (`200` / `409`)
- Deletes events and returns `404` when an event does not exist (`200` / `404`)

### 3. `backend/tests/bookings.test.ts` (7 passed)
- Books tickets, snapshots `totalPrice` at the ticket price at booking time, and decrements `seatsAvailable` (`201`)
- Rejects zero, negative, non-integer (`400`), and over-capacity (`409`) ticket counts without altering `seatsAvailable`
- Rejects booking an event whose `dateTime` has already passed (`400`)
- Prevents overselling when concurrent booking requests race for remaining seats via `BEGIN IMMEDIATE` transactions (`201` + `409`)
- Allows admin to add seats via `POST /api/events/:id/add-seats` and rejects non-admin users (`200` / `403`)
- Lists only the authenticated user's bookings via `GET /api/bookings/me` and enforces owner-only cancellation (`403` for other users or admins) and double-cancellation prevention (`409`)
- Prevents cancelling a booking once the event has started (`400`)

---

## Backend Coverage (`v8`)

| Area | Statements | Branches | Functions | Lines |
| :--- | :---: | :---: | :---: | :---: |
| **All files** | **83.90%** | **83.33%** | **97.64%** | **83.90%** |
| `src/app.ts` | 98.11% | 50.00% | 100.00% | 98.11% |
| `src/controllers/*` | 93.75% | 84.00% | 100.00% | 93.75% |
| `src/services/*` | 95.00% | 91.17% | 100.00% | 95.00% |
| `src/repositories/*` | 92.33% | 81.66% | 95.45% | 92.33% |
| `src/routes/*` | 100.00% | 100.00% | 100.00% | 100.00% |
| `src/errors/AppError.ts` | 100.00% | 100.00% | 100.00% | 100.00% |
| `src/db/database.ts` | 100.00% | 100.00% | 100.00% | 100.00% |
| `src/middleware/*` | 84.74% | 76.47% | 100.00% | 84.74% |

*(Note: `src/db/seed.ts` demo catalog seeding runs only on live server startup in `src/server.ts` and is excluded from unit test runs, accounting for the lower percentage in `src/db`.)*

---

## Frontend Test Cases (3 / 3 Passed)

### `frontend/tests/app.test.tsx`
- Authenticates a user, renders upcoming events, disables `Book` buttons for sold-out and past events, submits a booking via the modal, and displays confirmation
- Navigates to **My Bookings**, cancels an eligible confirmed booking, and updates status to `Cancelled`
- Renders the **Admin** console for admin users and submits a new event creation request

---

## Build & Live Proxy Verification

- `npm --prefix backend run build` (`tsc`): exited with code `0`
- `npm --prefix frontend run build` (`tsc -b && vite build`): exited with code `0`
- Live local smoke check against running Express (`:4000`) and Vite proxy (`:5173`): `/api/health` (`200`), customer login, `GET /api/events` (6 seeded events), `POST /api/events/:id/book`, and `POST /api/bookings/:id/cancel` all succeeded end-to-end.

