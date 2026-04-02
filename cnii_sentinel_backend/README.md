# 🛡️ CNII Sentinel Eye - Backend Integration

**CNII Sentinel Eye Backend** serves as the intelligence core for monitoring fiber optic infrastructure risks in Nigeria. Built with FastAPI and powered by an advanced Agentic AI workflow, this system autonomously scans for, assesses, and reports physical and cyber threats to critical network infrastructure. 

## ✨ Key Features

* **Agentic Threat Analysis:** Utilizes a custom LangGraph ReAct agent (`create_react_agent`) powered by OpenAI's `gpt-4o-mini` to perform intelligent "Patrol Sweeps" and evaluate infrastructure risks.
* **Automated Surveillance:** Integrates `AsyncIOScheduler` to automatically execute patrol tasks. In production environments, this is strictly configured to run daily at 7:00 AM WAT (Africa/Lagos timezone) to ensure consistent morning threat intelligence.
* **Real-Time AI Chat:** Features a Server-Sent Events (SSE) `/chat` endpoint, allowing operators to interact directly with the Sentinel AI via streamed messages to query specific threats or historical reports.
* **Structured Intelligence Feed:** The API automatically sorts and prioritizes risks (High, Medium, Low) before serving them to the frontend, ensuring stakeholders see critical threats first.

## 🏗️ System Architecture

The backend operates as a highly modular REST API containing:
* **`app/main.py`:** The entry point defining FastAPI routes, background task scheduling, and database session management.
* **`app/agent.py`:** The brain of the application, configuring the LangChain/LangGraph agent with its specialized system prompt and toolset (e.g., `perform_patrol_sweep`).
* **Database Management:** Uses SQLAlchemy ORM to persist `PatrolReport` and `InfrastructureRisk` models to a relational database.

## 🛠️ Tech Stack

* **Core Framework:** Python, FastAPI, Uvicorn
* **AI & Orchestration:** LangChain, LangGraph, OpenAI (`gpt-4o-mini`)
* **Task Scheduling:** APScheduler (`AsyncIOScheduler`)
* **Data Persistence:** SQLAlchemy, PyMySQL
* **External Tools:** Tavily (for search capabilities), Geopy (for location mapping)

## 📡 API Endpoints

* `GET /health` - Confirms the Sentinel Brain is active and online.
* `POST /patrol` - Manually triggers an infrastructure sweep via the AI agent.
* `GET /patrol/trigger-7am` - A tactical trigger intended for external cron jobs to initialize a background sweep via `BackgroundTasks`.
* `GET /patrol/latest` - Retrieves the most recent intelligence report, sorting identified risks from High to Low priority.
* `POST /chat` - Streams iterative AI agent responses to user queries regarding network intelligence.

---
## 👨‍💻 About the Project
Engineered by **Ajijolaoluwa Adesoji**, Full-Stack & AI Engineer and AI Fellow at the Nigerian Communications Commission (NCC), this backend highlights the powerful intersection of modern web frameworks and LLM orchestration to proactively secure national infrastructure.
