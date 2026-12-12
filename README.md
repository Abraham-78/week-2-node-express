# Week 2 Backend Engineering — Express API

A Node.js and Express API built for the Week 2 **Build & Deploy Your API** assignment.

## Requirements Covered

- `GET /` — Serves the static HTML page (`public/index.html`) / **My Week 2 API!**
- `POST /user` — Accepts `{ name, email }`, validates both fields (`400` if missing), and responds with `Hello, [name]!`
- `GET /user/:id` — Returns `User [id] profile`
- `GET /api/health` & `/api/items` CRUD routes — Health check and in-memory item management
- JSON parsing (`express.json()`), `400` error handling for missing fields or invalid JSON, and configurable `PORT` via `.env`
- Custom middleware logging every incoming request

## Setup & Run

    npm install
    npm start

Server runs on `http://localhost:3000` by default.

## Test with `curl`

### Create a User

    curl -X POST http://localhost:3000/user \
      -H "Content-Type: application/json" \
      -d '{"name":"Abraham Okiki","email":"abatanabraham78@gmail.com"}'

### Get User Profile

    curl http://localhost:3000/user/1

## Author

- **Name:** Abraham Okiki
- **Email:** abatanabraham78@gmail.com
