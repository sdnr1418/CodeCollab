# CodeCollab

A **real-time collaborative code editor**: several people can write, edit, run and discuss code together in one shared workspace, like Google Docs for code. Built on the **MERN** stack, with **Yjs** for conflict-free live editing and **Judge0** for running code.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?logo=socketdotio&logoColor=white)
![Yjs](https://img.shields.io/badge/Yjs-CRDT-F7DF1E)

![CodeCollab demo](docs/preview.webp)

---

## Features

### Collaboration
- **Live multi-user editing** in the Monaco editor (the editor behind VS Code), synced with Yjs CRDTs so edits never conflict
- **Room chat** and a list of who is online right now
- **Shared output**: when anyone runs code, the whole room sees the result

### Rooms & files
- Create a room, or **join one with a room code**
- **Owner / Member roles**: owners can rename or delete the room and remove members
- **File explorer** with tabs: create, rename, edit and delete files
- **Dashboard** of the rooms you own and the rooms you've joined
- Files are **auto-saved** to MongoDB shortly after you stop typing

### Code execution
- Run **C++, Java, Python and JavaScript** through Judge0
- An `input.txt` file in the room is passed to the program as **stdin**

### Editor experience
- Light / dark theme and adjustable font size, saved per user
- Keyboard shortcuts: **Ctrl + S** saves all files, **Ctrl + Enter** runs the open file (Cmd on macOS)
- **Installable PWA**: the app still opens offline and shows a banner until the connection returns

### Security
- JWT authentication in httpOnly cookies, with passwords hashed using bcrypt
- **CSRF protection**, Helmet security headers and input validation/sanitization
- **Rate limiting**: 20 failed logins per 15 minutes, and 10 code runs per minute per user
- Room access checks that answer **404** to non-members, so outsiders can't tell which room codes exist

## Architecture

```
┌──────────────────────────────┐        REST /api          ┌──────────────────────────────┐
│  React 19 + Vite (client)    │ ────────────────────────► │  Express 5 (server)          │──► MongoDB (Mongoose)
│  Redux Toolkit, React Router │                           │  auth, rooms, files, chat    │
│  Monaco + y-monaco           │ ◄──── Socket.IO ────────► │  Socket.IO + y-socket.io     │──► Judge0 (code runner)
└──────────────────────────────┘   presence, chat, Yjs     └──────────────────────────────┘
```

- Each open file is a shared **Yjs document** synced through `y-socket.io`. The first person to open a file loads it from MongoDB. The server saves it 1.5 s after the last keystroke, and once more when the last person closes it.
- Chat, presence and run output travel over **Socket.IO** room events.

## Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) **20+**
- A **MongoDB** database: a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster or a local `mongod`

### 1. Clone and install

```bash
git clone https://github.com/sdnr1418/CodeCollab.git
cd CodeCollab
npm run install:all
```

### 2. Configure the server

```bash
cd server
cp .env.example .env
```

Edit `server/.env`:

| Variable | Description |
|---|---|
| `PORT` | API port (default `5000`) |
| `CLIENT_ORIGIN` | Frontend URL allowed by CORS (default `http://localhost:5173`) |
| `MONGODB_URI` | Your MongoDB connection string **(required)** |
| `JWT_SECRET` | Long random string for signing logins **(required)** |
| `JWT_EXPIRES_IN` | Login lifetime (default `7d`) |
| `CSRF_SECRET` | A different long random string for CSRF tokens |
| `JUDGE0_URL` / `JUDGE0_KEY` | Code runner. The free public `https://ce.judge0.com` needs no key |

### 3. (Optional) Load demo data

```bash
npm run seed   # inside server/
```

This creates demo users and rooms. You can then log in as `moiz@example.com` with the password `password123`.

### 4. Run

From the project root:

```bash
npm run dev
```

This starts the API (nodemon, port 5000) and the client (Vite, <http://localhost:5173>) together. Check the API with <http://localhost:5000/api/health>.

## API overview

All routes are under `/api`. Everything except auth and health requires login.

| Method | Route | Description |
|---|---|---|
| `GET` | `/health` | Server and database status |
| `GET` | `/csrf-token` | CSRF token for state-changing requests |
| `POST` | `/auth/register` · `/auth/login` · `/auth/logout` | Authentication |
| `GET` | `/auth/me` | Current user |
| `GET` / `POST` | `/rooms` | List your rooms / create a room |
| `POST` | `/rooms/join` | Join a room with its code |
| `GET` / `PATCH` / `DELETE` | `/rooms/:roomId` | View / rename / delete a room (owner only for changes) |
| `DELETE` | `/rooms/:roomId/members/:userId` | Remove a member (owner) or leave the room (yourself) |
| `GET` / `POST` / `PATCH` / `DELETE` | `/rooms/:roomId/files[/:fileId]` | Manage files |
| `GET` / `POST` | `/rooms/:roomId/messages` | Chat history / send a message |
| `POST` | `/rooms/:roomId/run` | Run code with Judge0 |

## Project structure

```
CodeCollab/
├── package.json            # root scripts: install:all, dev (runs both apps)
├── client/                 # React + Vite frontend (PWA)
│   └── src/
│       ├── features/       # auth, editor, files, chat, rooms (components + Redux slices)
│       ├── hooks/          # useCollabEditor, useRoomSocket, useRoomShortcuts...
│       ├── pages/          # Landing, Login, Register, Dashboard, Room, 404
│       ├── services/       # API calls (axios)
│       └── lib/            # api, socket and Monaco setup
└── server/                 # Express API + Socket.IO
    └── src/
        ├── controllers/    # auth, room, file, message, run
        ├── models/         # User, Room, File, Message (Mongoose)
        ├── routes/         # REST routes
        ├── sockets/        # realtime events + Yjs collaboration
        ├── middleware/     # auth, room roles, CSRF, rate limits, validation, errors
        ├── services/       # Judge0, JWT tokens
        └── seed/           # demo data
```

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite, Redux Toolkit, React Router 7, Monaco Editor, Tailwind CSS, react-resizable-panels, PWA |
| Backend | Node.js, Express 5, Socket.IO, Mongoose |
| Real-time | Yjs, y-socket.io, y-monaco |
| Database | MongoDB |
| Code execution | Judge0 CE |
| Security | JWT, bcrypt, csrf-csrf, Helmet, express-rate-limit, express-validator, sanitize-html |

## Team workflow

- `main`: stable code only
- `dev`: integration branch, where features are merged first
- `feature/<name>`: one branch per task, merged by pull request with one review

## Authors

- **Saad Nasir**: [@sdnr1418](https://github.com/sdnr1418)
- **Abdul Moiz**: [@Abdull-Moizz](https://github.com/Abdull-Moizz) · [LinkedIn](https://www.linkedin.com/in/abdul-moiz-333027374/)
