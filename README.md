# EventSphere — Event Management Platform

A full-stack MERN application for creating, managing, and booking events with role-based access control.

## Features

- **JWT Authentication** with bcrypt password hashing
- **Role-Based Access**: User (Attendee) vs Organizer
- **Full CRUD** for Users, Venues, Events, Bookings
- **Overbooking Prevention** with atomic seat deduction
- **Search & Filter** events by name, category, and date
- **Organizer Dashboard**: Revenue, ticket sales, upcoming events
- **User Dashboard**: Booking history, upcoming events
- **Booking Cancellation** with automatic seat restoration
- Responsive dark-gold UI with Playfair Display typography

## Tech Stack

- **Backend**: Node.js, Express.js, MongoDB, Mongoose
- **Frontend**: React 18, React Router v6, Axios, Context API
- **Auth**: JSON Web Tokens, bcryptjs
- **Styling**: Inline CSS with CSS variables, Google Fonts

## Folder Structure

```
event-management-platform/
├── backend/
│   ├── config/         # DB connection
│   ├── controllers/    # Route logic
│   ├── middleware/     # Auth, error handling
│   ├── models/         # Mongoose schemas
│   ├── routes/         # Express routers
│   └── server.js
└── frontend/
    └── src/
        ├── api/        # Axios instance
        ├── components/ # Shared UI components
        ├── context/    # Auth context
        ├── hooks/      # Custom hooks
        ├── pages/      # Route pages
        └── utils/      # Validation helpers
```

## Setup Instructions

### Prerequisites
- Node.js >= 16
- MongoDB running locally or MongoDB Atlas URI

### Backend Setup

```bash
cd backend
cp .env.example .env
# Edit .env and set your MONGO_URI and JWT_SECRET
npm install
npm run dev
```

Backend runs on `http://localhost:5000`

### Frontend Setup

```bash
cd frontend
cp .env.example .env
# Edit .env if your backend URL differs
npm install
npm start
```

Frontend runs on `http://localhost:3000`

## Environment Variables

### Backend (`backend/.env`)

| Variable    | Description                        | Example                           |
|-------------|------------------------------------|------------------------------------|
| MONGO_URI   | MongoDB connection string           | mongodb://localhost:27017/eventdb |
| JWT_SECRET  | Secret for signing JWTs            | change_me_in_production           |
| JWT_EXPIRE  | JWT expiry duration                | 7d                                |
| PORT        | Server port                        | 5000                              |

### Frontend (`frontend/.env`)

| Variable            | Description            | Example                         |
|---------------------|------------------------|---------------------------------|
| REACT_APP_API_URL   | Backend API base URL   | http://localhost:5000/api       |

## API Endpoints

### Auth
- `POST /api/auth/register` — Register
- `POST /api/auth/login` — Login
- `GET /api/auth/me` — Get current user (protected)

### Events
- `GET /api/events` — List with search/filter/pagination
- `GET /api/events/:id` — Single event
- `POST /api/events` — Create (organizer only)
- `PUT /api/events/:id` — Update (organizer/owner)
- `DELETE /api/events/:id` — Delete (organizer/owner)
- `GET /api/events/my` — My events (organizer)

### Venues
- `GET /api/venues` — List all
- `POST /api/venues` — Create (organizer only)
- `PUT /api/venues/:id` — Update (organizer/owner)
- `DELETE /api/venues/:id` — Delete (organizer/owner)

### Bookings
- `POST /api/bookings` — Create booking (checks availability atomically)
- `GET /api/bookings/my` — My bookings
- `PUT /api/bookings/:id/cancel` — Cancel + restore seats

### Dashboard
- `GET /api/dashboard/organizer` — Organizer stats
- `GET /api/dashboard/user` — User stats

## Sample Test Flow

1. Register as **Organizer** at `/register`
2. Create a **Venue** at `/venues`
3. Create an **Event** at `/events/create`
4. Register as **User** (or log out and register new account)
5. Browse events at `/events`
6. Open an event and **book tickets**
7. View booking at `/bookings`
8. **Cancel** the booking and verify seats are restored

## GitHub Upload

```bash
git init
git add .
git commit -m "Initial commit: EventSphere MERN Platform"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/event-management-platform.git
git push -u origin main
```
