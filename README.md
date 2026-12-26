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
## 📸 Screenshots

### Homepage
<img width="944" height="417" alt="Screenshot 2026-12-25 222754" src="https://github.com/user-attachments/assets/0c7a3441-831e-40f0-bd71-b9cde5d70f26" />

### Facilities
<img width="929" height="412" alt="image" src="https://github.com/user-attachments/assets/d57dee70-7974-4b14-a268-0d2123aa54b3" />

### Location

<img width="940" height="423" alt="image" src="https://github.com/user-attachments/assets/5211bd60-826b-48e2-9dd0-13136a585f8f" />

### Contact Us page

<img width="932" height="404" alt="image" src="https://github.com/user-attachments/assets/a3184590-b5f9-4b58-b6b4-c093961bdcc6" />

### Booking
<img width="935" height="416" alt="image" src="https://github.com/user-attachments/assets/330f53ec-e3aa-478c-9e58-989279276bd4" />


### Admin's page
<img width="956" height="330" alt="image" src="https://github.com/user-attachments/assets/ba1c9667-bb10-4e30-a235-f4b86ac45eab" />




