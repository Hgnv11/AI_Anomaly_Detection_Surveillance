# QUY TRÌNH PHÁT TRIỂN

## 1. Quy trình làm việc Git

### Chiến lược phân nhánh: GitHub Flow (Đơn giản hóa)

Đối với một dự án luận án có 1-2 nhà phát triển, chúng tôi sử dụng GitHub Flow đơn giản hóa:
```mermaid
gitgraph
    commit id: "Initial setup"
    branch feature/camera-capture
    commit id: "Add camera worker"
    commit id: "Add RTSP support"
    checkout main
    merge feature/camera-capture id: "Merge camera"
    branch feature/yolo-detection
    commit id: "Add YOLO detector"
    commit id: "Add bounding box drawing"
    checkout main
    merge feature/yolo-detection id: "Merge YOLO"
    branch feature/dashboard-layout
    commit id: "Add sidebar layout"
    commit id: "Add camera grid"
    checkout main
    merge feature/dashboard-layout id: "Merge dashboard"
```
### Đặt tên chi nhánh

```
feature/<stage>-<description>    # New feature
fix/<description>                # Bug fix
refactor/<description>           # Code refactoring
docs/<description>               # Documentation
```
**Ví dụ:**

```
feature/stage1-camera-capture
feature/stage2-fastapi-setup
feature/stage5-yolo-detection
fix/websocket-reconnect
refactor/pipeline-orchestrator
docs/api-specification
```
---

## 2. Luồng phát triển tính năng

### Quy trình từng bước
```mermaid
graph TD
    A[1. Create branch from main] --> B[2. Implement feature]
    B --> C[3. Write/update tests]
    C --> D[4. Test locally]
    D --> E{Tests pass?}
    E -->|No| B
    E -->|Yes| F[5. Self-review code]
    F --> G[6. Commit with conventional message]
    G --> H[7. Push to remote]
    H --> I[8. Create Pull Request]
    I --> J[9. Review checklist]
    J --> K[10. Merge to main]
    K --> L[11. Delete branch]
```
### Các bước chi tiết

#### 1. Tạo chi nhánh
```bash
git checkout main
git pull origin main
git checkout -b feature/stage5-yolo-detection
```
#### 2. Tính năng triển khai
- Thực hiện theo các nhiệm vụ sân khấu từ `docs/stage_X.txt`
- Tuân theo tiêu chuẩn mã hóa từ `docs/08_CODING_STANDARDS.md`
- Cam kết thường xuyên với những thông điệp ý nghĩa

#### 3. Quy ước cam kết
```bash
# Atomic commits — each commit is one logical change
git add ai/detector/yolo_detector.py
git commit -m "feat(ai): implement YOLOv11 person detector"

git add ai/utils/drawing.py
git commit -m "feat(ai): add bounding box drawing utility"

# Don't do this:
git add .
git commit -m "added stuff"
```
#### 4. Đẩy và Hợp nhất
```bash
git push origin feature/stage5-yolo-detection

# If solo developer, merge directly:
git checkout main
git merge feature/stage5-yolo-detection
git push origin main
git branch -d feature/stage5-yolo-detection
```
---

## 3. Danh sách kiểm tra yêu cầu kéo

Khi tạo PR (kể cả để tự đánh giá), hãy xác minh:

### Chất lượng mã
- [ ] Mã tuân theo quy ước đặt tên
- [ ] Gõ gợi ý trên tất cả các hàm Python
- [] Không có mã nhận xét
- [ ] Không có câu lệnh `print()` (sử dụng `logger`)
- [] Không có giá trị được mã hóa cứng (sử dụng cấu hình/hằng số)
- [ ] Xử lý lỗi đối với các hoạt động bên ngoài (DB, mạng, tệp I/O)

### Chức năng
- [ ] Tính năng hoạt động như được chỉ định trong tài liệu nhiệm vụ
- [ ] Các trường hợp biên được xử lý (dữ liệu trống, thiếu camera, v.v.)
- [ ] Không có hồi quy trong các tính năng hiện có
- [ ] Tin nhắn WebSocket theo event schema

### Kiến trúc
- [ ] Router → Service → Model duy trì sự phân tách
- [ ] Các mô-đun AI có hợp đồng đầu vào/đầu ra được xác định
- [ ] Không nhập khẩu tuần hoàn
- [] Cấu hình thông qua biến môi trường

### Tài liệu
- [ ] Tài liệu về chức năng công cộng
- [] README được cập nhật nếu cần các bước thiết lập mới
- [] Tài liệu API được cập nhật nếu điểm cuối thay đổi

### Hiệu suất
- [ ] Không chặn I/O trong trình xử lý không đồng bộ
- [ ] Suy luận AI không chặn vòng lặp API event
- [ ] Danh sách lớn sử dụng phân trang
- [ ] Đăng ký WebSocket đã được dọn sạch khi ngắt kết nối

---

## 4. Thiết lập môi trường phát triển

### Điều kiện tiên quyết
```bash
# Python 3.11+
python --version

# Node.js 18+
node --version

# Docker + Docker Compose
docker --version
docker compose version

# Git
git --version
```
### Thiết lập ban đầu
```bash
# Clone repository
git clone <repo-url>
cd AI_Anomaly_Detection_Surveillance

# Backend setup
cd backend
python -m venv venv
source venv/bin/activate        # Linux/Mac
# venv\Scripts\activate         # Windows
pip install -r requirements.txt

# Frontend setup
cd ../frontend
npm install

# Start infrastructure
docker compose up -d postgres redis

# Run migrations
cd ../backend
alembic upgrade head

# Seed data
python ../scripts/seed_db.py
```
### Chạy cục bộ
```bash
# Terminal 1: Backend
cd backend
uvicorn app.main:app --reload --port 8000

# Terminal 2: AI Worker
cd ai
python main.py

# Terminal 3: Frontend
cd frontend
npm run dev

# Or use the Makefile:
make dev        # Starts all services
make backend    # Backend only
make frontend   # Frontend only
make ai         # AI worker only
```
### Makefile
```makefile
.PHONY: dev backend frontend ai infra migrate seed clean

dev: infra backend frontend ai

infra:
	docker compose up -d postgres redis

backend:
	cd backend && uvicorn app.main:app --reload --port 8000

frontend:
	cd frontend && npm run dev

ai:
	cd ai && python main.py

migrate:
	cd backend && alembic upgrade head

seed:
	python scripts/seed_db.py

clean:
	docker compose down -v
	find . -type d -name __pycache__ -exec rm -rf {} +
```
---

## 5. Quy trình phát triển hàng ngày

```
Morning:
1. git pull origin main
2. Review any overnight issues
3. Check current stage/task in docs

Development:
4. Pick next task from stage document
5. Create feature branch
6. Implement → test → commit loop
7. Mark task as complete (x) in stage doc

End of day:
8. Push all branches
9. Update stage document with progress
10. Note blockers or decisions needed
```
---

## 6. Quy tắc kiểm soát phiên bản

### Hãy cam kết
- Thay đổi mã nguồn
- Tệp cấu hình (`.env.example`, không phải `.env`)
- Cập nhật tài liệu
- Tập tin thử nghiệm
- Tệp Migration

### KHÔNG cam kết
- Tệp `.env` (bí mật)
- `node_modules/`
- `venv/` hoặc `__pycache__/`
- Trọng lượng AI model (`ai/models/*.pt`)
- `storage/clips/` và `storage/snapshots/`
- Nội dung `datasets/`
- Các tệp dành riêng cho IDE (`.idea/`, `.vscode/`)
- Tệp hệ điều hành (`.DS_Store`, `Thumbs.db`)

### Chiến lược tệp lớn

AI model có trọng lượng lớn (50-200MB). KHÔNG cam kết chúng với git.

Tùy chọn:
1. **Tải xuống khi thiết lập**: Tải xuống tập lệnh từ Ultralytics/InsightFace
2. **Git LFS**: Nếu model được đào tạo tùy chỉnh
3. **Ổ đĩa chung**: URL tải xuống tài liệu trong README
```python
# scripts/download_models.py
"""Download pre-trained model weights."""

def download_models():
    models = {
        "yolov11n.pt": "https://github.com/ultralytics/assets/releases/download/...",
        "buffalo_l.zip": "https://github.com/deepinsight/insightface/releases/...",
    }
    for name, url in models.items():
        output = f"ai/models/{name}"
        if not os.path.exists(output):
            print(f"Downloading {name}...")
            urllib.request.urlretrieve(url, output)
```
