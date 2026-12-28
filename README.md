Rental Management System

Admin Account Setup

-   Admin email: sabihasabnam07@gmail.com
-   Admin role: admin
-   Password: Set a strong password when registering the account. Do not
    write the password in this README or commit it to GitHub.
-   After registering, run the following command from the server
    directory to promote the account to admin:

    npm run make-admin -- sabihasabnam07@gmail.com

Keep passwords, JWT secrets, MongoDB credentials, and Cloudinary secrets
private. Store application secrets in local environment files such as
server/.env, and make sure .env files are included in .gitignore.

A full-stack web application for managing rental properties, tenants,
and bookings, with separate admin and user roles.

Project Structure

    Rental-management-system/
    ├── client/   # React + Vite frontend (Tailwind CSS)
    └── server/   # Express + MongoDB REST API

Features

-   Authentication: register, login, logout, JWT-based sessions, profile
    updates, and role-based access (admin / user).
-   Properties: create, list, search/filter, view details, edit, and
    delete rental listings with image uploads (Cloudinary).
-   Tenants: manage tenant records and profile photos.
-   Bookings: create and track rental requests (Pending, Approved,
    Rejected, Completed), update status, with a database constraint
    allowing at most one Approved booking per property.
-   Dashboard: property/booking statistics and recent activity. Admins
    see all records; users see only their own.
-   Users: admin-only user listing.

Tech Stack

-   Frontend: React 18, Vite, React Router, Axios, Tailwind CSS,
    lucide-react, react-hot-toast
-   Backend: Express 5, MongoDB (Mongoose), Zod validation, JWT,
    bcryptjs, Multer, Cloudinary, Helmet, express-rate-limit

Getting Started

Requirements: Node.js (server >=20.19, client >=22.12) and a MongoDB
connection.

1. Server

    cd Rental-management-system/server
    npm install
    cp .env.example .env

Fill in server/.env:

  -----------------------------------------------------------------------
  Variable                            Description
  ----------------------------------- -----------------------------------
  PORT                                Server port (default 3000)

  MONGODB_URI                         MongoDB connection string

  JWT_SECRET                          Secret used to sign JWTs

  JWT_EXPIRES_IN                      Token lifetime (e.g. 7d)

  CLIENT_URL                          Allowed frontend origin(s),
                                      comma-separated

  CLOUDINARY_CLOUD_NAME,              Cloudinary credentials for image
  CLOUDINARY_API_KEY,                 uploads
  CLOUDINARY_API_SECRET               
  -----------------------------------------------------------------------

    npm run dev      # start with auto-reload
    npm test         # run API tests
    npm run make-admin -- admin@example.com   # promote a registered user to admin

2. Client

    cd Rental-management-system/client
    npm install
    cp .env.example .env

Set VITE_API_URL in client/.env (default http://localhost:3000/api),
then:

    npm run dev      # http://localhost:5173
    npm run build    # production build

API Endpoints

Base URL: /api

  Route             Description
  ----------------- --------------------------------------------------
  /api/auth         Register, login, logout, get/update current user
  /api/users        List users (admin only)
  /api/properties   CRUD for properties
  /api/tenants      CRUD for tenants
  /api/bookings     CRUD for bookings and status updates
  /api/dashboard    Stats, recent properties, recent bookings

All routes except /api/auth/register and /api/auth/login require a
Bearer JWT.


