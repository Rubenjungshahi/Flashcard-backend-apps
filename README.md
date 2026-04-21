# Flashcard Backend (Intermediate)

Node.js + Express + MongoDB backend for a flashcard app with:
- JWT authentication (`register` and `login`)
- Protected flashcard CRUD endpoints
- User-specific flashcard ownership

## 1) Folder Structure

```text
flashcard-backend-apps/
  src/
    config/
      db.js
    controllers/
      authController.js
      flashcardController.js
    middleware/
      authMiddleware.js
    models/
      User.js
      Flashcard.js
    routes/
      authRoutes.js
      flashcardRoutes.js
    app.js
    server.js
  .env.example
  .gitignore
  package.json
  README.md
```

## 2) Setup

1. Install dependencies:
   ```bash
   npm install
   ```
2. Copy environment file:
   ```bash
   cp .env.example .env
   ```
3. Update `.env` values if needed.
4. Start dev server:
   ```bash
   npm run dev
   ```

## 3) Authentication API

Base URL: `http://localhost:5000/api/auth`

### Register
`POST /register`

```json
{
  "username": "Ruben jung shahi",
  "password": "1234"
}
```

### Login
`POST /login`

```json
{
  "username": "Ruben jung shahi",
  "password": "1234"
}
```

Response returns JWT token:

```json
{
  "message": "Login successful.",
  "token": "JWT_TOKEN_HERE",
  "user": {
    "id": "USER_ID",
    "username": "Ruben jung shahi"
  }
}
```

## 4) Flashcard CRUD (Protected)

Base URL: `http://localhost:5000/api/flashcards`

Pass JWT in header:

`Authorization: Bearer JWT_TOKEN_HERE`

- `POST /` create flashcard
- `GET /` list your flashcards
- `GET /:id` get single flashcard
- `PUT /:id` update flashcard
- `DELETE /:id` delete flashcard

Create request body example:

```json
{
  "question": "What is JWT?",
  "answer": "A compact token format for authentication and authorization.",
  "category": "Backend"
}
```
