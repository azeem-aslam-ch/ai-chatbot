<div align="center">

# 🤖 Azeem Aslam AI Agent

**A production-style LLM customer-support chatbot: FastAPI backend, OpenAI API, Nginx and Docker.**

![Python](https://img.shields.io/badge/Python_3.11-1e293b?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-1e293b?style=for-the-badge&logo=fastapi&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI_API-1e293b?style=for-the-badge&logo=openai&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-1e293b?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-1e293b?style=for-the-badge&logo=nginx&logoColor=white)
![CI](https://img.shields.io/badge/GitHub_Actions-1e293b?style=for-the-badge&logo=githubactions&logoColor=white)

[![Live Demo](https://img.shields.io/badge/▶_Live_Demo-0284c7?style=for-the-badge)](https://azeembot.netlify.app)

<img src="docs/screenshot.png" alt="Chatbot screenshot" width="80%"/>

</div>

---

## ✨ Features

| | |
|---|---|
| 💬 **Chat UI** | Responsive HTML/CSS/JS interface with typing indicators and error handling |
| ⚡ **Async backend** | FastAPI endpoints (`/api/chat`, `/health`) with Pydantic validation and structured logging |
| 🧠 **LLM integration** | OpenAI Chat Completions with a custom support-agent persona |
| 🐳 **Containerized** | Multi-container Docker Compose setup, same in dev and production |
| 🔀 **Reverse proxy** | Nginx serves the frontend and routes `/api/` to the backend (no CORS issues) |
| ✅ **CI** | GitHub Actions builds the containers and tests `/health` on every push and PR |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    U["👤 User<br/>browser"] --> N["🔀 Nginx<br/>frontend :3000"]
    N -- "/api/*" --> B["⚡ FastAPI<br/>backend :8000"]
    B --> O["🧠 OpenAI<br/>Chat Completions"]
```

| Service | Port | Role |
|---|---|---|
| `frontend` | 3000 | Nginx: serves the UI and proxies `/api/` to the backend |
| `backend` | 8000 | FastAPI: validates input, builds the prompt, calls the LLM asynchronously, handles errors |

---

## 🚀 Quick Start

**Prerequisites:** Docker + Docker Compose, and an OpenAI API key.

```bash
git clone https://github.com/azeem-aslam-ch/ai-chatbot.git
cd ai-chatbot

cp .env.example .env          # then put your OPENAI_API_KEY in .env
docker compose up --build
```

Open **http://localhost:3000**.

---

## 📁 Project Structure

```text
ai-chatbot/
├── backend/            FastAPI app (main.py), Dockerfile, requirements
├── frontend/           index.html, style.css, app.js, nginx.conf, Dockerfile
├── docs/               design, architecture, deployment, QA and security docs
├── .github/workflows/  CI pipeline
└── docker-compose.yml
```

## 📚 Documentation

| Doc | Contents |
|---|---|
| [Product Design](docs/product_design.md) | User persona, use cases, functional requirements |
| [Architecture](docs/architecture.md) | High-level architecture and components |
| [AWS Deployment](docs/aws_deployment.md) | ECS Fargate vs. serverless, steps, cost optimization |
| [QA Automation](docs/qa_automation.md) | Test strategy, API and UI test scenarios |
| [Security Plan](docs/security_plan.md) | Secrets, network security, input sanitization |

---

<div align="center">

**Built by [Azeem Aslam](https://azeemaslam.com)** · [LinkedIn](https://linkedin.com/in/azeemaslam1)

</div>
