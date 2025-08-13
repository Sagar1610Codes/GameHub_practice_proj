# 🎯 GameHub – Multiplayer Real‑Time Game Platform (Microservices Architecture)

## 📜 Overview
*GameHub* is a *real-time, multiplayer game platform* where players collaborate or compete in different browser-based games — starting with puzzle-based escape‑room style challenges but supporting *multiple game types* like trivia, word games, and more.  

It’s built using a *microservices architecture*, with each game running as its own independent service and shared services for authentication, leaderboards, chat, and collaborative tools.  

*GameHub* is designed for *scalability, modularity, and portfolio showcase* — demonstrating strong skills in *React, Redux Toolkit, WebSockets, WebRTC, microservices, and cloud-native deployments*.

---

## 🚀 Features
- *Real-Time Multiplayer Games*
  - Interactive puzzle boards, trivia, word scrambles (each as a separate microservice)
  - *Shared whiteboard* (Excalidraw / Y.js) for real-time sketching and idea sharing
  - Live state sync via *Redux Toolkit + Socket.io*
- *Role-Based Gameplay*
  - Unique roles (e.g., “Decoder”, “Researcher”) with role-specific clues and permissions
- *Voice & Video Communication*
  - WebRTC peer-to-peer calls for team coordination
- *Leaderboards & Achievements*
  - Per-game and global rankings powered by PostgreSQL
- *Cross-Game Player Profiles*
  - Accounts & avatars with persistent progress
- *Future-Ready*
  - Easily add new games as independent microservices.

---

## 🛠 Tech Stack

### *Frontend*
- *React + TypeScript* – Scalable, type-safe UI
- *Redux Toolkit* – Multiplayer state management
- *React DnD / Konva.js* – Drag-and-drop and interactive UIs
- *Excalidraw* – Collaborative whiteboard
- *TailwindCSS + Framer Motion* – Styling & animations
- *WebRTC* – Voice and video chat

### *Backend & Microservices*
- *Node.js + Express* – APIs and Socket handlers
- *Per-Game Microservices* – Puzzle service, trivia service, word game service, etc.
- *Auth Service* – JWT/Firebase Auth + PostgreSQL for profiles
- *Room/Session Service* – Redis for room state + matchmaking
- *Leaderboard Service* – PostgreSQL for scores
- *Chat Service* – Socket.io + WebRTC messaging
- *Whiteboard Service* – State sync with Y.js or Firebase Realtime DB

### *Databases & Realtime*
- *PostgreSQL* – Structured player data, leaderboards
- *MongoDB* – Flexible game configurations and content
- *Redis Pub/Sub* – Multi-server socket coordination

### *Infra & DevOps*
- *API Gateway* – Kong / NGINX / AWS API Gateway
- *Docker* – Containerized services
- *Kubernetes* – Orchestration and scaling
- *GitHub Actions* – CI/CD pipelines
- *Sentry / PostHog* – Observability and analytics

---
### *FileTree*
gamehub/\
│\
├── frontend/                # React + TypeScript client\
├── services/\
│   ├── api-gateway/         # Kong/Nginx config\
│   ├── auth-service/        # JWT + Firebase Auth\
│   ├── room-service/        # Room/session management\
│   ├── leaderboard-service/ # Scores & rankings\
│   ├── chat-service/        # Socket.io + WebRTC\
│   ├── whiteboard-service/  # Y.js or Firebase RTDB sync\
│   └── games/\
│       ├── puzzle-service/\
│       ├── trivia-service/\
│       └── wordgame-service/\
│\
├── infra/                   # Docker, Kubernetes manifests\
├── docs/                    # Architecture diagrams, API docs\
└── package.json\



---

## 📂 Microservice Architecture

### *Shared Core Services*
- Auth Service
- Room/Session Service
- Leaderboard Service
- Chat Service
- Whiteboard Service

### *Independent Game Services*
- Puzzle Service
- Trivia Service
- Word Game Service
- (Easily extendable with new game services)

### *Support Infrastructure*
- API Gateway
- Event bus (Redis or Kafka)

---

## 📦 Installation & Setup

### 1️⃣ Clone Repository
git clone https://github.com/yourusername/gamehub.git \
cd gamehub


### 2️⃣ Environment Variables
.env example:

PORT=3000\
MONGO_URI=mongodb://localhost:27017/gamehub\
POSTGRES_URI=postgres://user:pass@localhost:5432/gamehub\
JWT_SECRET=changeme\
REDIS_URL=redis://localhost:6379\
FIREBASE_CONFIG=...



### 3️⃣ Start Services
docker-compose up --build


### 4️⃣ Start Frontend
cd frontend\
npm install\
npm start



---

## 🗺 Roadmap
- ✅ Puzzle microservice MVP
- 🚧 Add Trivia & Word Games
- 🔜 AI GameMaster Service
- 🔜 Theming & Customization Service

---

## 📜 License
MIT License

---

## 🤝 Contributing
PRs welcome! Please fork, create a branch, and submit a pull request.