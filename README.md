# MERN-Messaging-Hub

MERN-Messaging-Hub is a full-stack real-time messaging application built with MongoDB, Express, React, Node.js, and Socket.IO.

It includes authentication, guest access, group-based messaging, profile editing, and bug reporting.

## Features

- User signup and login with JWT-based authentication
- Guest login flow for quick access
- Real-time group messaging with Socket.IO
- Group/channel creation
- Profile editing with avatar upload to Cloudinary
- Bug report submission from the client

## Tech Stack

### Frontend
- React 17
- TypeScript 4
- Redux + React Redux + Redux Thunk
- Material UI (v4)
- Axios
- Socket.IO Client
- SCSS (node-sass)

### Backend
- Node.js
- Express 4
- MongoDB with Mongoose 5
- Socket.IO 3
- JSON Web Token (jsonwebtoken)
- bcryptjs
- express-validator

## Repository Layout

This repository contains two separate Node projects:

- `frontend`: React client application
- `backend`: Express API and Socket.IO server

There is no root-level `package.json`.

## Project Structure

### Frontend
- `frontend/public`: Static files and HTML template
- `frontend/src/index.tsx`: React app bootstrap and Redux provider
- `frontend/src/App.tsx`: Auth/app routing gate
- `frontend/src/views/AuthView`: Auth routes (`/`, `/login`, `/signup`)
- `frontend/src/views/AppView`: Main authenticated chat interface
- `frontend/src/components`: UI modules (`Auth`, `Main`, `Side`, `Shared`)
- `frontend/src/redux`: Application state (`auth-reducer`, `app-reducer`)

### Backend
- `backend/app.js`: Server entry point
- `backend/routes`: API route definitions
- `backend/controllers`: Route handlers and business logic
- `backend/models`: Mongoose schemas
- `backend/utils/token.js`: JWT sign/verify helpers

## Runtime Scripts

### Backend (`backend/package.json`)

- `npm start`: Run API/socket server with Node
- `npm test`: Placeholder test command

### Frontend (`frontend/package.json`)

- `npm start`: Run React dev server
- `npm run build`: Build production bundle
- `npm test`: Run CRA test runner
- `npm run eject`: Eject CRA config

## Environment Variables

Create these files before starting the app.

### `backend/.env` (required)

```env
DB_URL=<your_mongodb_connection_string>
JWT_SECRET=<your_jwt_secret>
PORT=5000
```

Notes:
- `PORT` is optional; backend defaults to `5000` if omitted.
- `DB_URL` and `JWT_SECRET` are required.

### `frontend/.env` (required)

```env
REACT_APP_SERVER_URL=http://localhost:5000/api
REACT_APP_SOCKET_URL=http://localhost:5000
REACT_APP_CLOUDINARY_API=<your_cloudinary_api_key>
REACT_APP_CLOUDINARY_SECRET=<your_cloudinary_secret>
```

Notes:
- `REACT_APP_SERVER_URL` is used for REST API requests.
- `REACT_APP_SOCKET_URL` is used for Socket.IO connection.
- Cloudinary values are used during profile image upload.

## Local Setup

### 1) Clone and install dependencies

```bash
git clone https://github.com/srikar2077/MERN-Messaging-Hub.git
cd MERN-Messaging-Hub/frontend && npm install
cd ../backend && npm install
```

### 2) Add environment variables

Create `backend/.env` and `frontend/.env` using the examples above.

### 3) Run the app

Start backend in one terminal:

```bash
cd backend
npm start
```

Start frontend in another terminal:

```bash
cd frontend
npm start
```

The frontend runs on `http://localhost:3000` (default CRA port) and talks to backend at `http://localhost:5000`.

## API Reference

Base URL: `http://localhost:5000/api`

### Users
- `POST /users/login`
- `POST /users/signup`
- `PUT /users/edit`
- `POST /users/guest`
- `POST /users/verify`

### Groups
- `GET /groups`
- `GET /groups/:gid`
- `POST /groups`

### Messages
- `GET /messages/:gid`
- `POST /messages`

### Bugs
- `GET /bugs` (currently not implemented in controller)
- `POST /bugs`

## Socket Events

### Client emits
- `new user`
- `join group`
- `create group`
- `message`

### Server emits
- `fetch group`
- `fetch messages`

## Main User Flows

- Open app and verify existing session (`/users/verify`).
- Login/signup or continue as guest.
- Load groups and join a selected group.
- Send and receive messages in real time.
- Create new groups/channels.
- Edit profile and upload avatar.
- Submit bug reports from the UI.

## Deployment Notes

- Frontend includes Firebase hosting config (`frontend/firebase.json`) and serves from `frontend/build`.
- Build frontend before deployment:

```bash
cd frontend
npm run build
```

## Important Security Notes

- Current backend CORS setup is open (`cors()` without origin restrictions). Restrict allowed origins in production.
- `REACT_APP_CLOUDINARY_SECRET` is currently used in frontend code. This is not secure for production. Move signature generation to backend for a safer architecture.

## Troubleshooting

- If frontend cannot connect to backend, verify:
  - backend is running on the expected port
  - `REACT_APP_SERVER_URL` and `REACT_APP_SOCKET_URL` match backend URL
- If auth fails unexpectedly, check `JWT_SECRET` consistency and token expiry/format.
- If uploads fail, verify Cloudinary env vars and network access.
