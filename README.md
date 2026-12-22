# TrackFit

A full-stack calorie, macro and water tracking app. Users register with their body stats and activity level, get personalised daily calorie and macro goals, and log what they eat against a shared food database.

## Tech stack

| Layer    | Technology                                   |
| -------- | -------------------------------------------- |
| Frontend | React (Vite), Context API                    |
| Backend  | Node.js, Express                             |
| Database | MySQL (tables are created automatically on first start) |
| Auth     | JWT                                          |

## Project structure

```
trackfit/
├── backend/
│   ├── config/         # App and database configuration
│   ├── controllers/    # Request handlers
│   ├── db/             # schema.sql (reference schema / ER diagram)
│   ├── middleware/     # Auth and other middleware
│   ├── models/         # Database models
│   ├── routes/         # API routes
│   ├── seed/           # Seed script for starter data
│   ├── utils/          # Helpers
│   ├── .env.example
│   └── server.js       # Entry point
└── frontend/
    ├── src/
    │   ├── api/        # API client
    │   ├── components/
    │   ├── context/
    │   ├── pages/
    │   ├── styles/
    │   ├── App.jsx
    │   └── main.jsx
    ├── .env.example
    └── index.html
```

## Prerequisites

- [Node.js](https://nodejs.org/) 18 or newer
- [MySQL](https://dev.mysql.com/downloads/) 8 or newer, running locally
- [Git](https://git-scm.com/)

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/trackfit.git
cd trackfit
```

### 2. Create the database

Log in to MySQL (MySQL Workbench or the `mysql` command line) and run:

```sql
CREATE DATABASE IF NOT EXISTS trackfit;
```

### 3. Set up the backend

```bash
cd backend
npm install
cp .env.example .env
```

Open `backend/.env` and fill in your values:

```
# MySQL connection
DB_HOST=localhost
DB_PORT=3306
DB_NAME=trackfit
DB_USER=root
DB_PASSWORD=your_mysql_password

# JWT
JWT_SECRET=a_long_random_string
JWT_EXPIRES_IN=7d

# Server
PORT=5000
```

Start the API:

```bash
npm run dev
```

You should see:

```
MySQL connection established.
Models synced.
TrackFit API running on port 5000
```

Leave this terminal open.

### 4. Seed the database (optional)

In a second terminal:

```bash
cd backend
npm run seed
```

### 5. Set up the frontend

In a third terminal:

```bash
cd frontend
npm install
cp .env.example .env
```

Open `frontend/.env` and make sure the API URL matches the backend port, for example:

```
VITE_API_URL=http://localhost:5000/api
```

Start the app:

```bash
npm run dev
```

Open the URL Vite prints (usually http://localhost:5173) and create an account.

## Available scripts

### Backend (`backend/`)

| Command        | What it does                             |
| -------------- | ---------------------------------------- |
| `npm start`    | Runs the server with Node                |
| `npm run dev`  | Runs the server with nodemon (auto-restart) |
| `npm run seed` | Inserts starter data into the database   |

### Frontend (`frontend/`)

| Command         | What it does                  |
| --------------- | ----------------------------- |
| `npm run dev`   | Starts the Vite dev server    |
| `npm run build` | Creates a production build    |

## Environment variables

Real `.env` files are never committed. Copy each `.env.example` to `.env` and fill it in.

| Variable         | Where     | Description                          |
| ---------------- | --------- | ------------------------------------ |
| `DB_HOST`        | backend   | MySQL host (usually `localhost`)     |
| `DB_PORT`        | backend   | MySQL port (usually `3306`)          |
| `DB_NAME`        | backend   | Database name (`trackfit`)           |
| `DB_USER`        | backend   | MySQL username                       |
| `DB_PASSWORD`    | backend   | MySQL password                       |
| `JWT_SECRET`     | backend   | Secret used to sign login tokens     |
| `JWT_EXPIRES_IN` | backend   | Token lifetime, e.g. `7d`            |
| `PORT`           | backend   | Port the API listens on              |
| `VITE_API_URL`   | frontend  | Base URL of the backend API          |

## Troubleshooting

See [TROUBLESHOOTING.md](TROUBLESHOOTING.md) for fixes to common setup problems, such as `Access denied for user 'root'` and "Registration failed".

## License

Released under the [MIT License](LICENSE).
