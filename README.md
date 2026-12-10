# EventEase

EventEase is a small event discovery and registration app built with the MERN stack. Visitors can explore upcoming events, check the details, and save a place. Administrators can publish events and see who has registered.

The project is intended as a practical college project: it brings event listings and sign-ups into one straightforward application, while demonstrating how a React frontend, an Express API, and a MongoDB database work together.

## What you can do

**As a visitor or attendee**
- Browse published events and search by title, category, or city.
- View an event’s time, venue, price, organizer, and remaining capacity.
- Create an account, register for an event, and manage or cancel your registrations.
- Update your profile details.

**As an administrator**
- View event, user, and registration totals.
- Create, edit, and cancel events.
- See the participant list for an event.

## How it works

The React app sends requests to the Express API using Axios. The API validates requests, checks the signed-in user’s permissions, and reads or updates MongoDB through Mongoose. Passwords are hashed before storage. Sign-in uses a JWT in an HTTP-only cookie so the browser can keep a session without exposing the token to page scripts.

For event registrations, the API checks that the event is published, has not started, has space available, and that the attendee is not already registered. A cancelled registration can be made active again later.

## Project structure

```text
EventEase/
├── backend/       Express API, MongoDB models, routes and seed script
├── frontend/      React application built with Vite
├── package.json   Root development scripts
└── README.md
```

## Requirements

- Node.js 20 or newer and npm
- A MongoDB database, either MongoDB Atlas or a local MongoDB server

## Set up the project

Open PowerShell in the project folder and install the dependencies:

```powershell
npm install
npm run install:all
Copy-Item backend/.env.example backend/.env
Copy-Item frontend/.env.example frontend/.env
```

The environment files are local configuration and are intentionally excluded from Git. Keep the example files as templates; put your own values in `.env` files on your machine.

### Configure MongoDB Atlas

In Atlas, create a database user and allow your current IP address under Network Access. Copy the connection string from **Connect → Drivers**, then set these values in `backend/.env`:

```env
MONGODB_URI=mongodb+srv://YOUR_USERNAME:YOUR_PASSWORD@YOUR_CLUSTER.mongodb.net/eventease?retryWrites=true&w=majority
JWT_SECRET=replace-this-with-a-long-random-secret
CLIENT_URL=http://localhost:5173
COOKIE_SECURE=false
```

Replace the example username, password, and cluster address with your Atlas values. URL-encode special characters in the password. Do not commit or share your actual connection string or JWT secret.

The frontend API address defaults to `http://localhost:5000/api`. If you need to change it, set `VITE_API_URL` in `frontend/.env`.

## Add sample data

With the backend environment configured and Atlas reachable, run:

```powershell
npm run seed --prefix backend
```

The seed script creates eight sample events and a development administrator account if the database does not already contain events. The sample credentials are `admin@eventease.local` and `ChangeMe123!`. They are for local development only. Set your own `ADMIN_EMAIL` and `ADMIN_PASSWORD` in `backend/.env` before seeding your own database. Public registration cannot create an administrator account.

## Run EventEase

Start the API and frontend in two separate PowerShell windows, both opened in the project folder:

```powershell
npm run dev --prefix backend
```

```powershell
npm run dev --prefix frontend
```

Then open [http://localhost:5173](http://localhost:5173). The API health endpoint is [http://localhost:5000/api/health](http://localhost:5000/api/health).

## Main API routes

| Method | Route | What it does | Access |
| --- | --- | --- | --- |
| `POST` | `/api/auth/register` | Create an attendee account | Public |
| `POST` | `/api/auth/login` | Sign in | Public |
| `POST` | `/api/auth/logout` | Sign out | Public |
| `GET`, `PUT` | `/api/auth/me` | Read or update the current profile | Signed in |
| `GET` | `/api/events` | Browse events (`search`, `category`, `city`, `page`, `limit`) | Public |
| `GET` | `/api/events/:id` | View event details | Public |
| `POST`, `PUT`, `DELETE` | `/api/events` and `/api/events/:id` | Create, edit, or cancel events | Admin |
| `POST` | `/api/registrations/:eventId` | Register for an event | Signed in |
| `GET` | `/api/registrations/my` | View the current attendee’s registrations | Signed in |
| `DELETE` | `/api/registrations/:id` | Cancel a registration | Owner or admin |
| `GET` | `/api/admin/stats` | Read dashboard totals | Admin |
| `GET` | `/api/admin/events/:eventId/participants` | View event participants | Admin |
| `GET` | `/api/admin/users` | List users | Admin |

## Screenshots

Add screenshots of the home page, event details, and admin dashboard here when available.

## Current project notes

- The API needs a reachable MongoDB database to start.
- Event images use publicly hosted image URLs.
- Online payments, email notifications, and event check-in are not included; they could be added in a future version.
