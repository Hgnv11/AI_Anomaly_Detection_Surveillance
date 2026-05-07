# DEPLOYMENT GUIDE

## 1. Docker Strategy

### Architecture

The entire system runs as a set of Docker containers orchestrated by Docker Compose.

```mermaid
graph TB
    subgraph "Docker Compose Stack"
        subgraph "Application"
            FE["frontend<br/>Node:18-alpine<br/>:5173"]
            BE["backend<br/>Python:3.11-slim<br/>:8000"]
            AI["ai-worker<br/>Python:3.11 + CUDA<br/>No port"]
        end
        
        subgraph "Infrastructure"
            PG["postgres<br/>PostgreSQL:16<br/>:5432"]
            RD["redis<br/>Redis:7-alpine<br/>:6379"]
        end
        
        subgraph "Proxy"
            NG["nginx<br/>Nginx:alpine<br/>:80"]
        end
    end
    
    NG --> FE
    NG --> BE
    BE --> PG
    BE --> RD
    AI --> RD
    AI --> PG
```

### docker-compose.yml

```yaml
version: "3.8"

services:
  # ─── Nginx Reverse Proxy ───
  nginx:
    image: nginx:alpine
    container_name: surveillance-nginx
    ports:
      - "80:80"
    volumes:
      - ./docker/nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./storage:/var/www/storage:ro
    depends_on:
      - frontend
      - backend
    restart: unless-stopped

  # ─── Frontend ───
  frontend:
    build:
      context: .
      dockerfile: docker/frontend.Dockerfile
    container_name: surveillance-frontend
    volumes:
      - ./frontend/src:/app/src
    environment:
      - VITE_API_URL=/api
      - VITE_WS_URL=/ws
    restart: unless-stopped

  # ─── Backend ───
  backend:
    build:
      context: .
      dockerfile: docker/backend.Dockerfile
    container_name: surveillance-backend
    env_file: .env
    volumes:
      - ./backend/app:/app/app
      - ./storage:/app/storage
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    restart: unless-stopped

  # ─── AI Worker ───
  ai-worker:
    build:
      context: .
      dockerfile: docker/ai.Dockerfile
    container_name: surveillance-ai
    env_file: .env
    volumes:
      - ./ai:/app/ai
      - ./storage:/app/storage
      - ./ai/models:/app/models
    depends_on:
      redis:
        condition: service_healthy
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
    restart: unless-stopped

  # ─── PostgreSQL ───
  postgres:
    image: postgres:16-alpine
    container_name: surveillance-postgres
    environment:
      POSTGRES_DB: surveillance
      POSTGRES_USER: ${DB_USER:-surveillance}
      POSTGRES_PASSWORD: ${DB_PASSWORD:-surveillance123}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U surveillance"]
      interval: 5s
      timeout: 5s
      retries: 5
    restart: unless-stopped

  # ─── Redis ───
  redis:
    image: redis:7-alpine
    container_name: surveillance-redis
    command: redis-server --maxmemory 256mb --maxmemory-policy allkeys-lru
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
    restart: unless-stopped

volumes:
  postgres_data:
```

---

## 2. Dockerfiles

### frontend.Dockerfile

```dockerfile
FROM node:18-alpine AS build

WORKDIR /app

COPY frontend/package.json frontend/package-lock.json* ./
RUN npm ci

COPY frontend/ .
RUN npm run build

# Production stage
FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY docker/nginx/frontend.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
```

### backend.Dockerfile

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    libgl1-mesa-glx \
    libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*

COPY backend/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY backend/ .

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### ai.Dockerfile

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install system dependencies for OpenCV + GPU
RUN apt-get update && apt-get install -y \
    libgl1-mesa-glx \
    libglib2.0-0 \
    ffmpeg \
    && rm -rf /var/lib/apt/lists/*

COPY ai/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY ai/ .

CMD ["python", "main.py"]
```

---

## 3. Nginx Configuration

### nginx.conf

```nginx
events {
    worker_connections 1024;
}

http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    # Logging
    access_log /var/log/nginx/access.log;
    error_log  /var/log/nginx/error.log;

    # Performance
    sendfile        on;
    keepalive_timeout 65;
    client_max_body_size 50M;  # For face image uploads

    # WebSocket upgrade map
    map $http_upgrade $connection_upgrade {
        default upgrade;
        ''      close;
    }

    upstream frontend {
        server frontend:5173;
    }

    upstream backend {
        server backend:8000;
    }

    server {
        listen 80;
        server_name localhost;

        # Frontend (SPA)
        location / {
            proxy_pass http://frontend;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection $connection_upgrade;
            proxy_set_header Host $host;
        }

        # Backend API
        location /api/ {
            proxy_pass http://backend/api/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        # WebSocket
        location /ws/ {
            proxy_pass http://backend/ws/;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection $connection_upgrade;
            proxy_set_header Host $host;
            proxy_read_timeout 86400;  # Keep WS alive for 24h
        }

        # Static storage (clips, snapshots)
        location /storage/ {
            alias /var/www/storage/;
            autoindex off;
            expires 1d;
            add_header Cache-Control "public, immutable";
        }
    }
}
```

---

## 4. Environment Variables

### .env.example

```bash
# ═══════════════════════════════════
# Database
# ═══════════════════════════════════
DB_USER=surveillance
DB_PASSWORD=surveillance123
DATABASE_URL=postgresql+asyncpg://surveillance:surveillance123@postgres:5432/surveillance

# ═══════════════════════════════════
# Redis
# ═══════════════════════════════════
REDIS_URL=redis://redis:6379/0

# ═══════════════════════════════════
# Backend
# ═══════════════════════════════════
BACKEND_HOST=0.0.0.0
BACKEND_PORT=8000
CORS_ORIGINS=http://localhost,http://localhost:80
SECRET_KEY=change-this-in-production
LOG_LEVEL=INFO

# ═══════════════════════════════════
# AI Worker
# ═══════════════════════════════════
AI_DEVICE=cuda:0
AI_YOLO_MODEL=models/yolov11n.pt
AI_CONFIDENCE_THRESHOLD=0.5
AI_FACE_THRESHOLD=0.5
AI_MAX_PERSONS_PER_FRAME=10
AI_TARGET_FPS=15

# ═══════════════════════════════════
# Storage
# ═══════════════════════════════════
STORAGE_PATH=/app/storage
STORAGE_MAX_GB=10
CLIP_RETENTION_DAYS=7
SNAPSHOT_RETENTION_DAYS=30
```

### Environment-Specific Overrides

| Variable | Development | Production |
|---|---|---|
| `LOG_LEVEL` | `DEBUG` | `INFO` |
| `DATABASE_URL` | `localhost:5432` | `postgres:5432` |
| `REDIS_URL` | `localhost:6379` | `redis:6379` |
| `CORS_ORIGINS` | `http://localhost:5173` | `https://yourdomain.com` |
| `AI_DEVICE` | `cuda:0` or `cpu` | `cuda:0` |
| `SECRET_KEY` | `dev-secret` | Random 64-char string |

---

## 5. Production Deployment

### 5.1 Single VPS Deployment

**Recommended VPS Specs (Thesis Demo):**

| Resource | Minimum | Recommended |
|---|---|---|
| CPU | 4 cores | 8 cores |
| RAM | 8 GB | 16 GB |
| GPU | NVIDIA GTX 1060 | NVIDIA RTX 3060+ |
| Storage | 50 GB SSD | 100 GB SSD |
| OS | Ubuntu 22.04 LTS | Ubuntu 22.04 LTS |

### 5.2 Deployment Steps

```bash
# 1. SSH into server
ssh user@your-server-ip

# 2. Install Docker
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER

# 3. Install NVIDIA Container Toolkit (for GPU)
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | \
  sudo tee /etc/apt/sources.list.d/nvidia-docker.list
sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit
sudo systemctl restart docker

# 4. Clone project
git clone <repo-url> /opt/surveillance
cd /opt/surveillance

# 5. Configure environment
cp .env.example .env
nano .env  # Edit production values

# 6. Download AI models
python scripts/download_models.py

# 7. Build and start
docker compose build
docker compose up -d

# 8. Run migrations
docker compose exec backend alembic upgrade head

# 9. Seed initial data
docker compose exec backend python /app/scripts/seed_db.py

# 10. Verify
docker compose ps
curl http://localhost/api/health
```

### 5.3 Useful Commands

```bash
# View logs
docker compose logs -f backend
docker compose logs -f ai-worker

# Restart a service
docker compose restart backend

# Rebuild after code changes
docker compose build backend
docker compose up -d backend

# Database shell
docker compose exec postgres psql -U surveillance -d surveillance

# Redis shell
docker compose exec redis redis-cli
```

---

## 6. HTTPS Setup (OPTIONAL)

For production deployment with a domain name:

```bash
# Install certbot
sudo apt install certbot python3-certbot-nginx

# Get certificate
sudo certbot --nginx -d yourdomain.com

# Auto-renewal
sudo certbot renew --dry-run
```

Update nginx.conf to redirect HTTP → HTTPS and use SSL certificates.

---

## 7. Health Monitoring

### Health Check Endpoint

```
GET /api/health → 200 OK
```

### Docker Health Checks

Already configured in docker-compose.yml for postgres and redis. Add for backend:

```yaml
backend:
  healthcheck:
    test: ["CMD", "curl", "-f", "http://localhost:8000/api/health"]
    interval: 30s
    timeout: 10s
    retries: 3
    start_period: 40s
```

### Simple Monitoring Script

```bash
#!/bin/bash
# scripts/health_check.sh

HEALTH_URL="http://localhost/api/health"
RESPONSE=$(curl -s -o /dev/null -w "%{http_code}" $HEALTH_URL)

if [ $RESPONSE -ne 200 ]; then
    echo "$(date): Health check failed (HTTP $RESPONSE)" >> /var/log/surveillance/health.log
    docker compose restart backend ai-worker
fi
```

Add to crontab: `*/5 * * * * /opt/surveillance/scripts/health_check.sh`

---

## 8. Scaling Recommendations

### For Thesis (Current)

Single instance of everything. No scaling needed.

### If Scaling Were Required

| Component | Strategy |
|---|---|
| AI Workers | One container per camera. Scale horizontally. |
| Backend | Multiple replicas behind Nginx load balancer |
| PostgreSQL | Read replicas for analytics queries |
| Redis | Redis Cluster or Sentinel for HA |
| Storage | Network-attached storage (NAS) or S3-compatible |

### Scaling docker-compose.yml

```yaml
# Scale AI workers (one per camera)
docker compose up -d --scale ai-worker=4
```

This would require a camera-assignment mechanism (e.g., each worker reads from Redis which camera to process).
