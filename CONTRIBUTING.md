# Contributing to MERN Task Manager (TaskFlow)

Thank you for your interest in contributing! Whether you're fixing a bug, adding a feature, or improving documentation, your help is welcome.

## Getting Started

1. **Fork** the repository on GitHub.
2. **Clone** your fork locally:
   ```bash
   git clone https://github.com/<your-username>/mern-task-manager.git
   cd mern-task-manager
   ```
3. **Create a new branch** for your changes:
   ```bash
   git checkout -b feat/your-feature-name
   ```

## Development Setup

### Backend (`backend/`)
- Requires **Node.js** and **PostgreSQL**.
- Copy `backend/.env.example` to `backend/.env` and set `DATABASE_URL` and `PORT`.
- Install dependencies, generate the Prisma client, and run migrations:
  ```bash
  cd backend
  npm install
  npm run prisma:generate
  npm run prisma:migrate
  npm run start:dev
  ```

### Frontend (`frontend/`)
- Install dependencies and start the Vite dev server:
  ```bash
  cd frontend
  npm install
  npm run dev
  ```

## Pull Request Guidelines

- Keep pull requests focused and concise.
- Use clear commit messages (e.g., `feat: ...`, `fix: ...`, `docs: ...`).
- Ensure both backend (`npm run build`) and frontend (`npm run build`) build without errors before submitting.
- Describe what your PR changes and why.
