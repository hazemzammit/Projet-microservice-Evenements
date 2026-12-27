# User Service

User management and authentication microservice for an **event booking system**, built with Node.js, Express and MongoDB.

> Academic project under development. It is not production ready.

## Features
- User registration with email verification
- Login with JWT authentication
- Password reset and password change
- User CRUD
- Request validation with Joi and password hashing with bcrypt
- Health check endpoint and Socket.IO server setup

## Tech stack
Node.js · Express · MongoDB (Mongoose) · JSON Web Tokens · bcrypt · Joi · Nodemailer · Socket.IO · Morgan

## Project structure
```
src
├── config/        # Database connection
├── controllers/   # Authentication and user logic
├── middlewares/   # JWT auth, roles, validation
├── models/        # Mongoose schemas
├── routes/        # API routes
├── services/      # Email service
├── utils/         # Helpers
├── app.js         # Express application
└── server.js      # Server entry point
```

## Getting started

### Prerequisites
- Node.js 18 or later
- MongoDB
- A Gmail account with an app password

### Installation
```bash
git clone <REPOSITORY_URL>
cd <REPOSITORY_FOLDER>
npm install
```

### Environment variables
Create a `.env` file at the project root. Never commit it.

```env
PORT=4000
MONGO_URI=mongodb://localhost:27017/user-service
JWT_SECRET=replace_with_a_long_random_string
JWT_EXPIRES_IN=1h
VERIFICATION_TOKEN_EXPIRES=7d
APP_URL=http://localhost:4000
FRONTEND_URL=http://localhost:3000
EMAIL_USER=your_address@gmail.com
EMAIL_PASS=your_app_password
```

### Run
```bash
npm run dev     # development, with auto reload
npm start       # standard start
```

## API reference

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| GET | `/health` | Service status | No |
| POST | `/users/register` | Create an account | No |
| GET | `/users/verify?token=` | Verify an email address | No |
| POST | `/users/login` | Log in and receive a JWT | No |
| POST | `/users/reset-password/request` | Request a password reset | No |
| POST | `/users/reset-password/confirm?token=` | Set a new password | Reset token |
| POST | `/users/change-password` | Change password | Bearer token |
| GET | `/users` | List users | No |
| POST | `/users` | Create a user | No |
| PUT / PATCH | `/users/:id` | Update a user | No |
| DELETE | `/users/:id` | Delete a user | No |

### Example
```bash
curl -X POST http://localhost:4000/users/register \
  -H "Content-Type: application/json" \
  -d '{"firstName":"Jane","lastName":"Doe","email":"jane@example.com","password":"Str0ng!Pass"}'
```

Passwords need at least 8 characters, with an uppercase letter, a lowercase letter, a number and a special character.

## Roadmap
- Protect user management routes with authentication and role checks
- Harden the registration and password reset flows
- Add a reset password page
- Add automated tests, Docker support and API documentation (Swagger)
