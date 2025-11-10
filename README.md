# LifeDrop — Blood Bank Management System

A full-stack web application for managing blood donors, requests, donations and appointments.

## Project overview

LifeDrop (aka BloodBank) helps users register as donors, search donors by blood group and location, create urgent blood requests, notify matching donors via email, and track donation history and appointments.

This README is tailored to the repository code (frontend in `client/` and backend in `server/`). It includes verified endpoints, environment variables and run instructions for Windows PowerShell.

## Features

- User registration and JWT authentication
- Find donors by blood group and city
- Create blood requests and notify matching donors by email
- Donation history and donation record creation
- Appointment scheduling and cancellation
- Admin-capable user updates (role-aware)

## Tech stack

Frontend (client/):

- React (v19) + Vite
- React Router
- Bootstrap
- Axios
- React Toastify
- React Icons
- date-fns

Backend (server/):

- Node.js + Express
- MongoDB with Mongoose
- JWT for auth
- bcryptjs for password hashing
- Nodemailer for email notifications

## What I inspected (high level)

- Frontend: `client/package.json` (dev scripts: `dev`, `build`, `preview`).
- Backend: `server/server.js` (Express app, DB connect, mounted API routers) and `server/APIs/*` route files.
- API routes exist under `/user-api`, `/request-api`, `/donation-api`. There is also a top-level `/request-blood` POST endpoint defined in `server/server.js`.

Notable: `server/APIs/requestBloodApi.js` exists but is not mounted in `server.js` (the server file handles `/request-blood` itself). Consider removing or mounting it to avoid duplication.

## Environment variables

Create a `.env` file in the `server/` folder with at least the following:

```
PORT=3001
MONGO_URI=mongodb://localhost:27017/bloodbank
JWT_SECRET=your-jwt-secret
GMAIL_USER=your-email@gmail.com
GMAIL_PASS=your-gmail-app-password-or-app-specific-pass
```

Notes:

- The server defaults to port `3001` if `PORT` is not provided.
- `GMAIL_PASS` is read in server code as `process.env.GMAIL_PASS` (not `GMAIL_APP_PASSWORD`).
- The JWT secret defaults to `abcdef` in code if not provided — set a strong secret for production.

Client environment (optional): you can set a Vite env variable for the API base URL (used by the client). Example in root of `client/`:

```
VITE_API_URL=http://localhost:3001
```

## API Endpoints (verified from code)

Base: http://localhost:3001 (default)

User routes (mounted at `/user-api`):

- POST `/user-api/user` — Register a new user (body: user details)
- POST `/user-api/login` — User login (body: email, password). Returns JWT token.
- GET `/user-api/users` — Get all users
- GET `/user-api/users/:bloodGroup` — Get users by blood group
- GET `/user-api/profile` — Get current user profile (requires Authorization: Bearer <token>)
- PUT `/user-api/user` — Update user profile (requires token; users can update only their own profile unless role is admin)

Request routes (mounted at `/request-api`):

- POST `/request-api/create` — Create a blood request (requires token). Server will find matching donors and attempt to email them.
- GET `/request-api/all` — Get all blood requests
- GET `/request-api/byBloodGroup/:bloodGroup` — Get active requests for a blood group
- GET `/request-api/myRequests` — Get requests created by the logged-in user (requires token)
- PUT `/request-api/updateStatus/:requestId` — Update status of a request (requires token; authorized if owner or admin)

Donation routes (mounted at `/donation-api`):

- GET `/donation-api/history` — Get donation history for logged-in user (requires token)
- POST `/donation-api/record` — Record a new donation for logged-in user
- GET `/donation-api/appointments` — Get upcoming appointments for logged-in user
- POST `/donation-api/appointments` — Schedule a new appointment (requires token)
- DELETE `/donation-api/appointments/:id` — Cancel an appointment (requires token)

Other endpoints:

- POST `/request-blood` — Top-level quick endpoint in `server.js` for sending urgent request emails (expects body fields `bloodType`, `city`, `message`, etc.). This endpoint finds donors and emails admin + donors. (Note: `server/APIs/requestBloodApi.js` also defines a `POST /request-blood` route, but it is not mounted; that file contains hard-coded email credentials — clean up is recommended.)

## Install & run (Windows PowerShell)

Open two PowerShell windows/tabs. In the first (server):

```powershell
# from repo root
cd "c:\Users\anjit\Desktop\Projects\blood bank project\BloodBank-client\server"
npm install
# create your .env file (see variables above), then start
npm start
```

In the second (client):

```powershell
cd "c:\Users\anjit\Desktop\Projects\blood bank project\BloodBank-client\client"
npm install
npm run dev
```

- The client uses Vite (default dev server port 5173) — open http://localhost:5173 (or the address Vite prints).
- The server will print the port (default `3001`) and DB connection status.

## Development notes & suggestions

- Email configuration: use Gmail App Passwords or a dedicated SMTP account. Do NOT commit credentials to source control.
- The server contains two implementations for `/request-blood` (one in `server.js`, another file in `server/APIs/requestBloodApi.js` that is not mounted). Consider consolidating.
- The JWT default fallback is `abcdef` — set `JWT_SECRET` in production.
- Add a `.env.example` in `server/` listing required variables (without values) so contributors know what's needed.

## Tests & linting

- Client has an `lint` script: `npm run lint` in `client/`.
- There are no automated tests configured currently. Consider adding basic unit tests for server APIs (e.g., with Jest + supertest) and a couple of client integration tests.

## Possible follow-ups (I can help with these)

- Add `.env.example` and a `README` snippet with required env values.
- Mount or remove the unused `requestBloodApi.js` file to avoid duplication.
- Add a basic Postman collection or `http` (REST Client) file with the endpoints for quick testing.
- Add a small test suite for critical endpoints (auth, create request).

## License

MIT

---

If you'd like, I can now:

- add a `server/.env.example` file and commit it,
- remove or mount the unused `requestBloodApi.js`,
- or create a Postman/HTTP collection for quick API testing.

Tell me which follow-up you'd like and I'll implement it next.
