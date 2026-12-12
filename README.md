<div align="center">

# 🗓️ Smart Schedule

### AI-powered course scheduling for the KSU Software Engineering Department

![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI_API-412991?style=flat&logo=openai&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

</div>

---

## The problem

Every semester, building the department's course schedule means juggling student elective preferences, instructor teaching loads, irregular student cases and a long list of scheduling rules — usually through spreadsheets and email chains.

**Smart Schedule** brings everyone into one system: it generates preliminary schedules with AI, lets committees collaborate on them in real time, and keeps a clear history of every change until the schedule is approved.

## Who uses it

```mermaid
flowchart LR
    ST[🎓 Students] -->|Elective preferences · feedback| SC
    SC[🧩 Scheduling Committee] -->|AI-generated draft| TLC[📚 Teaching Load Committee]
    TLC -->|Load review · edits · approval| SC
    R[🗂️ Registrar] -->|Irregular student requests| SC
    SC -->|Final schedule| ST
```

| Role | What they can do |
|---|---|
| **Students** | Submit elective preferences, view AI-generated schedules, give feedback, receive notifications |
| **Scheduling Committee (SC)** | Generate preliminary schedules with AI, manage scheduling rules, handle irregular students, share drafts with TLC, finalize |
| **Teaching Load Committee (TLC)** | Review shared schedules, check instructor load overlaps, suggest edits or approve |
| **Registrar** | Submit and track requests for irregular students |

## Highlights

- 🤖 **AI schedule generation** with the OpenAI API (`gpt-4o-mini`), guided by department rules and committee input
- 👥 **Real-time collaboration** on schedules using Yjs over WebSockets
- 🔐 **Role-based access** with JWT authentication and bcrypt-hashed passwords
- 🕓 **Version history** — every edit is tracked with a "last edited" record
- 🔔 **Notifications** for each role, plus email via EmailJS
- 📊 **Dashboards** with Chart.js
- 🐳 **Dockerized** development environment

## Architecture

```mermaid
flowchart LR
    C[React + Vite client<br/>served by Nginx] -->|REST| S[Express API]
    C <-->|WebSocket · Yjs| RT[Realtime server]
    S --> DB[(PostgreSQL<br/>Supabase)]
    S --> AI[OpenAI API]
```

| Layer | Tools |
|---|---|
| Frontend | React, Vite, React Router, React Bootstrap, Chart.js, Supabase JS, Yjs |
| Backend | Node.js, Express, `pg`, JWT, bcrypt, jsondiffpatch |
| Realtime | Node.js, `ws`, `y-websocket`, Yjs |
| AI | OpenAI API |
| Database | PostgreSQL (hosted on Supabase) |
| DevOps | Docker, Docker Compose, Nginx, Vercel |

## Getting started

### Prerequisites
- Docker and Docker Compose

### 1. Environment variables

Create a `.env` file in the project root:

```env
JWT_SECRET=any_random_secret
OPENAI_API_KEY=your_openai_key
DATABASE_URL=your_postgres_connection_string
```

> 🔒 Never commit `.env` files or API keys — committed OpenAI keys are disabled automatically.

### 2. Run with Docker

```bash
git clone https://github.com/RaghadQi1/SmartSchedule.git
cd SmartSchedule

docker-compose up --build                      # client + API
docker-compose --profile collab up --build     # also start the realtime collaboration server

docker-compose down                            # stop everything
```

| Service | URL |
|---|---|
| Client | http://localhost:3000 |
| API | http://localhost:5000 |
| Realtime | http://localhost:3001 (with `--profile collab`) |

To try the system, register a new account from the sign-up page.

## Project structure

```text
SmartSchedule/
├── client/                 # React + Vite frontend (Nginx in Docker)
│   └── src/
│       ├── components/     # Student, SC, TLC, Registrar, Irregular students, Rules, ...
│       └── collab/         # Yjs realtime provider
├── server/                 # Express API
│   └── src/
│       ├── controllers/    # Schedules, electives, rules, requests, notifications, history
│       ├── routes/
│       └── middleware/
├── realtime-server/        # WebSocket server for live collaboration
├── docker-compose.yml
├── project_initiation.pdf  # Project initiation document
└── Infrastructure_Setup.pdf
```

## License

MIT License.

---

<div align="center">
Built at King Saud University · <a href="https://github.com/RaghadQi1">Raghad Alqahtani</a> and team
</div>
