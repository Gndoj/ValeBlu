# ValëBlu, Ksamil

A full-stack hotel booking website for a seaside accommodation in Ksamil, Albania. The project uses React and Vite for the frontend, Express and MongoDB for the backend, and Mongoose for data modeling.

## Features

- Browse hotel rooms and accommodation details
- View hotel facilities and location information
- Submit room bookings
- Read and submit guest reviews
- Send messages through the contact form
- Manage booking, review, and room data through the API

## Tech Stack

- React 18
- Vite
- React Router
- Axios
- Bootstrap 5
- Node.js
- Express
- MongoDB
- Mongoose

## Project Structure

```text
backend/
  config/       Database connection
  controllers/  API request handlers
  models/       Mongoose schemas
  routes/       Express routes
  seed.js       Demo room and review data

frontend/
  src/
    components/ Reusable UI components
    pages/      Application screens
    api.js      Axios API configuration
```

## Prerequisites

- Node.js 18 or newer
- npm
- MongoDB running locally or a MongoDB Atlas connection string

## Local Setup

### 1. Backend

```powershell
cd backend
Copy-Item .env.example .env
npm install
npm run seed
npm run dev
```

The API runs at `http://localhost:5000`.

Configure the backend through `backend/.env`:

```env
MONGO_URI=mongodb://127.0.0.1:27017/valeblu
PORT=5000
```

For MongoDB Atlas, replace `MONGO_URI` with your own Atlas connection string. Never commit a real username or password.

### 2. Frontend

Open a second terminal:

```powershell
cd frontend
Copy-Item .env.example .env
npm install
npm run dev
```

The website runs at `http://localhost:5173` by default.

The frontend uses `VITE_API_URL` to locate the API:

```env
VITE_API_URL=http://localhost:5000
```

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/rooms` | List rooms |
| `POST` | `/rooms` | Create a room |
| `GET` | `/bookings` | List bookings |
| `POST` | `/bookings` | Create a booking |
| `DELETE` | `/bookings/:id` | Remove a booking |
| `GET` | `/reviews` | List reviews |
| `POST` | `/reviews` | Create a review |
| `POST` | `/contact` | Submit a contact message |

## Production Build

```powershell
cd frontend
npm run build
npm run preview
```

## Before Publishing

- Rotate any database password that has previously been committed or shared.
- Keep real `.env` files out of Git.
- Add screenshots and a live demo link once the application is deployed.
