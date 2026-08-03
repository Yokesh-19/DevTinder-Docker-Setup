# 💘 DevTinder — Full Stack Developer Networking App

> A Tinder-inspired networking platform built exclusively for developers. Swipe, connect, and collaborate with fellow devs.

---

## 🚀 Tech Stack

### Frontend
| Tech | Purpose |
|------|---------|
| React 19 | UI Library |
| Vite | Build Tool & Dev Server |
| Redux Toolkit | Global State Management |
| React Redux | React-Redux Bindings |
| React Router DOM v7 | Client-Side Routing |
| Axios | HTTP Client |
| Tailwind CSS v3 | Utility-First Styling |
| DaisyUI | Component Library |

### Backend
| Tech | Purpose |
|------|---------|
| Node.js + Express 5 | REST API Server |
| MongoDB + Mongoose | Database & ODM |
| JWT (jsonwebtoken) | Authentication Tokens |
| bcrypt | Password Hashing |
| cookie-parser | Cookie Handling |
| cors | Cross-Origin Resource Sharing |
| validator | Input Validation |

### DevOps
| Tech | Purpose |
|------|---------|
| Docker | Containerization |
| Docker Compose | Multi-Container Orchestration |

---

## 📁 Folder Structure

```
DevTinder-FullStack-Setup-main/
│
├── docker-compose.yml              # Orchestrates all 3 services (MongoDB, Backend, Frontend)
│
├── DevTinder/                      # ── BACKEND ──
│   ├── src/
│   │   ├── app.js                  # Entry point — Express setup, DB connection, middleware registration
│   │   ├── config/
│   │   │   └── database.js         # MongoDB connection logic
│   │   ├── Models/
│   │   │   ├── user.js             # User schema with JWT & bcrypt instance methods
│   │   │   └── connectionRequest.js# Connection request schema with pre-save validation
│   │   ├── routes/
│   │   │   ├── auth.js             # Signup / Login / Logout
│   │   │   ├── profile.js          # View & Edit profile
│   │   │   ├── requests.js         # Send & Review connection requests
│   │   │   └── user.js             # Feed, Connections, Received Requests
│   │   ├── middlewares/
│   │   │   └── auth.js             # JWT cookie verification middleware
│   │   └── utils/
│   │       └── validation.js       # Request body validators
│   ├── Dockerfile
│   └── package.json
│
└── devTinder-web/                  # ── FRONTEND ──
    ├── src/
    │   ├── main.jsx                # React DOM entry point
    │   ├── App.jsx                 # Root component — Redux Provider + Router setup
    │   ├── components/
    │   │   ├── Body.jsx            # Layout shell — fetches auth user, renders Outlet
    │   │   ├── NavBar.jsx          # Top navigation with user avatar dropdown
    │   │   ├── Footer.jsx          # App footer
    │   │   ├── Login.jsx           # Login / Signup form
    │   │   ├── Feed.jsx            # Developer cards feed (swipe/ignore/interested)
    │   │   ├── UserCard.jsx        # Individual developer card component
    │   │   ├── Profile.jsx         # View logged-in user profile
    │   │   ├── EditProfile.jsx     # Edit profile form with live preview
    │   │   ├── Connections.jsx     # List of accepted connections
    │   │   └── Requests.jsx        # Pending connection requests with accept/reject
    │   └── utils/
    │       ├── appStore.js         # Redux store — combines all slices
    │       ├── useSlice.js         # User slice (addUser / removeUser)
    │       ├── feedSlice.js        # Feed slice (addFeed / removeFeed)
    │       ├── connectionSlice.js  # Connections slice (addConnections / removeConnections)
    │       ├── requestSlice.js     # Requests slice (addRequests / removeRequests)
    │       └── constants.js        # BASE_URL and shared constants
    ├── Dockerfile
    ├── tailwind.config.js
    ├── vite.config.js
    └── package.json
```

---

## 🧠 State Management — Redux Toolkit

The app uses **Redux Toolkit** with 4 dedicated slices, all combined in a central store.

```
appStore
├── user          →  logged-in user data         (useSlice.js)
├── feed          →  developer cards for swiping  (feedSlice.js)
├── connections   →  accepted connections list    (connectionSlice.js)
└── requests      →  pending incoming requests    (requestSlice.js)
```

Each slice is created with `createSlice()` and exports typed actions. Components consume state via `useSelector` and dispatch actions via `useDispatch`.

---

## 🔐 Authentication Flow

```
User Login → JWT generated → Stored in HTTP-only Cookie
     ↓
Every protected request → auth middleware reads cookie
     ↓
JWT verified → User attached to req.user → Route handler executes
```

- Passwords are hashed with **bcrypt** (10 salt rounds)
- JWT is signed with a secret and expires in **1 day**
- `getJWT()` and `validatePassword()` are Mongoose **instance methods** on the User model

---

## 🌐 API Endpoints

### Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/signup` | Register new user |
| POST | `/login` | Login and receive JWT cookie |
| POST | `/logout` | Clear auth cookie |

### Profile
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/profile/view` | Get logged-in user's profile |
| PATCH | `/profile/edit` | Update profile fields |

### Connections
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/request/send/:status/:toUserId` | Send `interested` or `ignored` request |
| POST | `/request/review/:status/:requestId` | Accept or reject a received request |

### User Feed
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/user/feed` | Paginated feed (excludes already-connected users) |
| GET | `/user/connections` | All accepted connections |
| GET | `/user/requests/received` | All pending incoming requests |

---

## 🗄️ Database Models

### User
- `firstName`, `lastName`, `emailId` (unique), `password` (hashed)
- `age` (min: 18), `gender` (enum), `photourl`, `skills[]`
- Compound index on `firstName + lastName` for faster queries
- Instance methods: `getJWT()`, `validatePassword()`

### ConnectionRequest
- `fromUserId` → `toUserId` (both ref: User)
- `status`: `ignored` | `interested` | `accepted` | `rejected`
- Compound index on `fromUserId + toUserId`
- Pre-save hook prevents self-connection requests

---

## 🐳 Docker Setup

The app is fully containerized with 3 services:

```yaml
services:
  mongodb    → port 27017  (persistent volume)
  backend    → port 3000   (depends on mongodb)
  frontend   → port 5173   (depends on backend)
```

### Run with Docker Compose

```bash
docker-compose up --build
```

---

## ⚙️ Local Development Setup

### Backend

```bash
cd DevTinder
npm install
npm run dev        # nodemon src/app.js
```

> Runs on `http://localhost:3000`

### Frontend

```bash
cd devTinder-web
npm install
npm run dev        # vite
```

> Runs on `http://localhost:5173`

### Prerequisites
- Node.js >= 18
- MongoDB running locally or via Docker
- Set MongoDB URI in backend environment

---

## 🔄 Frontend Routing

```
/               → Body (layout shell)
├── /feed       → Developer feed cards
├── /login      → Login / Signup
├── /profile    → View profile
├── /connections→ Accepted connections
└── /requests   → Pending requests
```

Body component acts as the layout wrapper — it auto-fetches the logged-in user on mount and redirects to `/login` if unauthenticated (401).

---

## ✨ Key Features

- 🔐 JWT-based auth with secure cookie storage
- 🃏 Swipeable developer feed with pagination
- 🤝 Send, accept, and reject connection requests
- ✏️ Edit profile with live preview
- 🧩 Modular Redux slices for clean state isolation
- 🐳 One-command Docker deployment
- 📱 Responsive UI with Tailwind CSS + DaisyUI

---

## 👨‍💻 Author

**Yokesh**  
Full Stack Developer — Node.js · React · MongoDB · Docker
