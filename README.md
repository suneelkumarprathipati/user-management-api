# User Management API

A simple Node.js + Express API for managing users.  
Includes:
- CRUD operations (GET, POST, PUT, DELETE)
- Joi validation
- Middleware (logging + authentication)

## Setup

```bash
npm install
npm run dev   # for dev mode with nodemon
npm start     # for production mode
```

## Authentication

Protected routes (POST, PUT, DELETE) require:

```
Authorization: Bearer secret-token-123
```

You can also set your own token with `DEMO_TOKEN` env variable.

## Endpoints

- GET /api/users → list all users
- GET /api/users/:id → get user by ID
- POST /api/users → create user (requires token)
- PUT /api/users/:id → update user (requires token)
- DELETE /api/users/:id → delete user (requires token)

