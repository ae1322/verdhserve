# VERDASERVE – Simple Project Guide

**VERDASERVE** is a web app for **waste paper pickup and recycling**.  
Customers can schedule paper pickups, workers can accept and complete pickups on a map, and admins can manage bookings and workers.

---

## How It Works (The Big Picture)

1. **Customers** sign up or log in on the main page (`/`), enter their address on a map, and book a paper pickup (weight, paper type, date, and time).
2. **Admins** log in to the Admin Panel (`/admin.html`), view all bookings, and assign a worker to each pending pickup.
3. **Workers** log in to the Worker Panel (`/worker.html`), accept assigned pickups, update the status (`Accepted` → `On the Way` → `Completed`), and view pickup locations on a map.

---

## Tech Stack

- **Backend**: Node.js + Express (`server.js`)
- **Database**: SQLite stored in `verdaserve.db` (using `sql.js`)
- **Login & Security**: Passwords hashed with `bcryptjs`, sessions handled with JWT tokens (`jsonwebtoken`)
- **Frontend**: Plain HTML, CSS, and JavaScript (`public/`), with OpenStreetMap + Leaflet for maps

---

## Project Files Explained

### Backend (Server & Database)
- **`server.js`** – Starts the web server (default port `3000`), connects the API routes, and serves the `public/` folder.
- **`db.js`** – Sets up the database (`verdaserve.db`) with 3 tables (`users`, `workers`, `bookings`) and creates default demo accounts if the database is empty.
- **`middleware/auth.js`** – Checks that incoming API requests include a valid login token (`Authorization: Bearer <token>`).
- **`routes/auth.js`** – Handles signup, login (customer, worker, admin), and customer profile updates.
- **`routes/bookings.js`** – Handles creating, viewing, editing, deleting, assigning, and updating pickup bookings.
- **`routes/workers.js`** – Handles worker pickups, worker creation/editing/deletion, vehicle choice, and location updates.
- **`routes/admin.js`** – Provides summary numbers (total bookings, pending, completed, users, workers, total paper kg) for the admin dashboard.

### Frontend (Web Pages)
- **`public/index.html`** – **Customer Panel**: login/signup, dashboard, book a pickup, pin address on map, edit/delete pending bookings, and track pickup progress.
- **`public/portal.html`** – **Staff Portal**: simple chooser page linking to Worker Login and Admin Login.
- **`public/worker.html`** – **Worker Panel**: login, view assigned pickups, accept/reject/complete jobs, view pickup map, pick vehicle type, and edit profile.
- **`public/admin.html`** – **Admin Panel**: login, view stats, assign workers to bookings, add/edit/delete workers, and edit/delete bookings.
- **`public/css/style.css`** – Shared styles for all pages.
- **`public/js/app.js`** – Old/unused script file (not loaded by any HTML page).

---

## Database Tables (`db.js`)

| Table | What It Stores |
| :--- | :--- |
| **`users`** | Customers and admins (`name`, `email`, `password`, `phone`, `address`, `lat`, `lng`, `role`). |
| **`workers`** | Pickup staff (`name`, `email`, `password`, `phone`, `address`, `vehicle_type`, `is_available`, `lat`, `lng`). |
| **`bookings`** | Pickup requests (`user_id`, `worker_id`, `paper_qty`, `paper_type`, `preferred_date`, `preferred_time`, `status`, `address`, `lat`, `lng`). |

### Default Demo Logins
- **Admin**: `admin@verdaserve.com` / `admin123`
- **Workers** (password `worker123`): `ravi@verdaserve.com`, `priya@verdaserve.com`, `amit@verdaserve.com`, `deepak@verdaserve.com`

---

## Things to Fix / Improve

1. **Anyone logged in can access admin APIs** – `middleware/auth.js` checks if a user is logged in, but doesn't check whether their role is `admin`, `worker`, or `user`.
2. **Worker profile save bug** – `PUT /api/workers/profile` in `routes/workers.js` tries to read a `role` column from `workers`, which does not exist in `db.js`.
3. **Hardcoded secrets & passwords** – The JWT secret (`verdaserve_secret_key_2024`) and demo passwords (`admin123`, `worker123`) are hardcoded in the code.
4. **Booking location not saved on creation** – `public/index.html` does not send the customer's `lat`/`lng` when creating a booking, so map coordinates default to `0, 0`.
5. **Worker map shows a fixed location** – `public/worker.html` places the worker marker at a hardcoded point (`28.62, 77.21`) instead of real GPS coordinates.
6. **Unused file** – `public/js/app.js` is not used anywhere and can be removed to keep the project clean.
