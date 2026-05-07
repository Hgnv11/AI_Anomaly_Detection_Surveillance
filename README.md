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
