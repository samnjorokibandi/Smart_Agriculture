# 🌱SMART AGRICULTURE 
 
> For detailed system architecture and folder structure, refer to the [`docs/`](docs/) folder (see [`docs/structure.md`](docs/structure.md)).

# Project Overview

 **Smart Agriculture** (Smart Farm) is a full-stack, cloud-native livestock management and agricultural monitoring platform built with FastAPI, Next.js, Docker, and PostgreSQL. 

It helps dairy farmers digitize animal health, reproduction, and farm record-keeping—enabling them to track breeding cycles, health events, treatments, and expenses through real-time dashboards to improve productivity and reduce preventable losses.



---

## 🔄 Architecture & Data Flow (Modular Monolith)

Smart Agriculture uses a **Modular Monolith** architecture on the backend—keeping all domain logic inside a single deployable FastAPI service with strict internal module boundaries, paired with **Redis** and **Celery** for asynchronous background processing. This balances rapid deployment and simplicity with clear separation of concerns.

```mermaid
flowchart TB
    User([Farmer / Browser]) -->|HTTPS| Nginx[NGINX Reverse Proxy]
    Nginx --> Frontend[Next.js 16 PWA + Service Worker]
    Nginx --> API

    subgraph API [FastAPI Modular Monolith]
        Router[API Gateway / Routers & RBAC]
        Auth[Auth Module]
        Livestock[Livestock & Health Module]
        Finance[Expenses & Production Module]
        Alerts[Notifications / Advisory Module]

        Router --> Auth
        Router --> Livestock
        Router --> Finance
        Router --> Alerts
    end

    API <--> DB[(PostgreSQL - Neon)]
    API <--> Redis[(Redis Cache & Message Broker)]

    Redis --> Celery[Celery Worker]
    Celery -->|Queues: livestock_service, default| DB
    Celery -.->|Triggers| Alerts

```
---
---

# Feature
- **Smart Farm Data Collection & Visualization** – Track livestock health, breeding cycles, treatments, and farm expenses.
- **Real-Time Dashboards & Analytics** – Monitor farm performance and operational metrics.
- **Background Task Processing** – Asynchronous job handling via Celery and Redis.
- **Secure Authentication & RBAC** – Role-based access control to protect farm records.
- **Progressive Web App (PWA)** – Offline-ready capabilities powered by Service Workers.
- **Automated CI/CD & Containerization** – Streamlined testing, quality checks, and deployment with GitHub Actions and Docker.

---
 ## Tech Stack

### Backend
- **Python 3.11+** – Core backend language
- **FastAPI** – High-performance asynchronous API framework
- **Uvicorn & Gunicorn** – ASGI/WSGI servers for development and production
- **SQLAlchemy** – ORM for database operations
- **Alembic** – Database migrations
- **Pydantic** – Data validation and settings management
- **Celery & Redis** – Background task queue, caching, and real-time data handling
- **Node.js** – Supporting backend components

### Frontend
- **Next.js 14** – React framework for the web application
- **TypeScript** – Static typing for frontend code
- **Tailwind CSS** – Utility-first CSS framework
- **DaisyUI** – Component library for Tailwind CSS
- **Service Worker** – PWA support

### Infrastructure & Deployment
- **Docker & Docker Compose** – Containerization and local orchestration
- **NGINX** – Reverse proxy, load balancer, and static file serving
- **GitHub Actions** – CI/CD automation
- **PostgreSQL (Supabase / Neon)** – Managed relational databases
- **Render** – Backend hosting
- **Vercel / Firebase** – Frontend hosting

### Development Tools & Code Quality
- **uv** – Fast Python package and virtual environment manager
- **pnpm** – Fast Node.js package manager
- **Black** – Code formatting
- **isort** – Import organization
- **Ruff** – Fast Python linter
- **mypy** – Static type checking
- **Bandit** – Python security linter
- **pre-commit** – Automated pre-commit quality checks
- **pytest & Coverage.py** – Testing framework and code coverage analysis

---

## 🛠️ Getting Started

### Prerequisites
- [Docker](https://www.docker.com/) & Docker Compose
- [Git](https://git-scm.com/)
- [Redis](https://redis.io/) (if running Celery manually without Docker)
- *Optional (for manual local development):* Python 3.11+ (`uv`) and Node.js (`pnpm`)

### 🔧 Local Development Setup

```bash
  # Clone the repository
  git clone https://github.com/samnjoro30/Smart_Agriculture.git
  cd Smart_Agriculture

```

**Configure environment variables:**
```bash
   cp .env.example .env
```
 Or create a `.env` file in the project root with your connection string:

**Option 1: Run with Docker**

  ```bash
    docker-compose up --build
  ```

**option 2: Manual Development Setup for controlled development**
### Navigate to backend folder and activate the environment
```bash
# backend folder
  cd backend
# create virtual environment (if not already created)
  uv venv  --python 3.11
# activate environment
  source .venv/bin/activate
# install dependencies
  uv sync
# run backend server
  uvicorn API:app --reload
```

### frontend server
```bash
   cd frontend
   pnpm install
   pnpm run dev
```

### running celery worker 
```bash
   cd backend
# make sure redis is running before running celery worker
celery -A worker.celery_app worker \
  --loglevel=info \
  -Q livestock_service,default
```


## 🏗️ Backend Infrastructure
### System Architecture
> For the complete folder layout and architectural breakdown, see docs/structure.md.

### DevOps Ecosystem
- Containerization: Docker builds reproducible environments for both development and production.

- Reverse Proxy: NGINX handles routing, load balancing, and serving static assets.

- CI/CD Pipeline: GitHub Actions automates testing, linting, and deployment workflows.

- Database Migrations: Alembic manages schema versioning across PostgreSQL (Supabase / Neon) instances.

### Security Features
- Static Security Analysis: Bandit scans the Python codebase for common security vulnerabilities.

- Access Control: Secure authentication and role-based access control (RBAC) across API endpoints.

- Configuration Safety: Environment variables (.env) isolate sensitive credentials from version control.

### ✅ Code Quality & Testing
Run formatting, linting, type checks, security scans, and tests locally before pushing:

Bash


### Formatting & import sorting
black .
isort .

### Linting, type checking, and security scanning
ruff check .
mypy .
bandit -r .

### Tests with coverage
pytest --cov=.



## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Run quality checks (`black`, `ruff`, `mypy`, `bandit`, `pytest`) before committing.
4. Commit your changes (`git commit -m "Add your feature"`).
5. Push to the branch (`git push origin feature/your-feature`) and open a Pull Request.

---

## 📄 License

This project is licensed under the MIT License — see the [`LICENSE`](LICENSE) file for details. 
---

## 👤 Author

**Samuel Njoroge Kibandi**  
- GitHub: [@samnjorokibandi](https://github.com/samnjorokibandi)
- Live App: [Smart Agriculture](https://smart-agriculture-pied.vercel.app)
- Portfolio: [samnjorokibandi.me](https://samnjorokibandi.me)

## 🙌 Contributors

Special thanks to everyone who has contributed to this project:

- **[@timothykinyi ](https://github.com/timothykinyi )** — Timothy Kinyi
