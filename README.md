# AI Anomaly Detection Surveillance System

A production-grade AI-powered surveillance system with real-time anomaly detection.

## Features

- 🎥 Real-time camera streams (Webcam + RTSP)
- 🧠 YOLO-based person & dangerous object detection
- 🏃 Person tracking with ByteTrack
- 👤 Face detection & recognition (InsightFace)
- 🤸 Pose estimation & action recognition
- 🚨 Real-time alert system (WebSocket + Telegram)
- 📊 Heatmap & movement analytics
- 💬 AI Security Assistant (LLM-powered chat)

## Project Structure

```
project/
├── frontend/     # React + Vite dashboard
├── backend/      # FastAPI server
├── ai/           # AI models & pipelines
├── docker/       # Docker configs
├── datasets/     # Training datasets
├── docs/         # Documentation
└── scripts/      # Utility scripts
```

## Phase 1 Day 1 Status

Day 1 is complete: the monorepo folder structure and baseline config files are in place.
There is no backend/API/AI logic yet; those start in the next Phase 1 tasks.

## Phase 1 Task 1.2 Status

Docker Compose infrastructure is ready:

- PostgreSQL runs on `localhost:5432`
- Redis runs on `localhost:6379`
- Nginx runs on `http://localhost:8080`

Run it with:

```bash
docker compose up -d
```

Check Nginx:

```bash
curl http://localhost:8080/health
```

Read the project in this order:

1. `docs/12_IMPLEMENTATION_ROADMAP.md` - current phase and checklist.
2. `.env.example` - environment variables planned for backend, AI worker, and frontend.
3. `backend/app/` - backend package layout.
4. `ai/` - AI worker package layout.
5. `frontend/src/` - frontend app layout.
6. `docker/README.md` - Docker files planned for the next setup step.

## Tech Stack

- **Backend**: Python 3.11, FastAPI, PostgreSQL, SQLAlchemy
- **Frontend**: React, Vite, TailwindCSS
- **AI**: YOLOv11, ByteTrack, InsightFace, MediaPipe, PyTorch
- **Infra**: Docker, Nginx, PostgreSQL

## Getting Started

### Backend
```bash
cd project/backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

### Frontend
```bash
cd project/frontend
npm install
npm run dev
```
