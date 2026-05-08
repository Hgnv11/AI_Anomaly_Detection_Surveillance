# LỘ TRÌNH THỰC HIỆN

## 1. Tổng quan về các giai đoạn phát triển
```mermaid
gantt
    title AI Surveillance System - Implementation Roadmap
    dateFormat  YYYY-MM-DD
    
    section Phase 1 - Foundation
    Project setup & Docker          :p1a, 2026-05-07, 3d
    FastAPI skeleton + DB           :p1b, after p1a, 4d
    Camera capture system           :p1c, after p1a, 3d
    
    section Phase 2 - Core AI
    YOLO person detection           :p2a, after p1c, 3d
    ByteTrack tracking              :p2b, after p2a, 3d
    Face recognition pipeline       :p2c, after p2b, 5d
    
    section Phase 3 - Intelligence
    Anomaly scoring engine          :p3a, after p2c, 3d
    Replay buffer system            :p3b, after p3a, 3d
    WebSocket real-time alerts      :p3c, after p1b, 4d
    
    section Phase 4 - Frontend
    Dashboard layout                :p4a, after p3c, 3d
    Camera grid + live view         :p4b, after p4a, 4d
    Alert panel + management        :p4c, after p4b, 3d
    Person enrollment UI            :p4d, after p4c, 2d
    
    section Phase 5 - Advanced AI
    Pose estimation                 :p5a, after p3a, 3d
    Action recognition model        :p5b, after p5a, 7d
    Advanced anomaly rules          :p5c, after p5b, 3d
    
    section Phase 6 - Polish
    Multi-camera support            :p6a, after p5c, 4d
    Performance optimization        :p6b, after p6a, 3d
    Testing & documentation         :p6c, after p6b, 5d
    Demo preparation                :p6d, after p6c, 3d
```
---

## 2. Chi tiết giai đoạn

### Giai đoạn 1 — Nền tảng (Tuần 1-2)

**Mục tiêu:** Hoạt động chụp backend, database, camera, ngăn xếp Docker.

| Done | Nhiệm vụ | Ưu tiên | Nỗ lực | Mô tả |
|---|---|---|---|---|
| [x] | 1.1 Monorepo structure | MUST | 1 ngày | Tạo project directories, configs |
| [x] | 1.2 Docker Compose | MUST | 1 ngày | Thiết lập PostgreSQL, Redis, Nginx |
| [ ] | 1.3 FastAPI skeleton | MUST | 2 ngày | App structure, config, database connection |
| [ ] | 1.4 Database models | MUST | 2 ngày | Tất cả SQLAlchemy models, Alembic migration |
| [ ] | 1.5 Camera CRUD API | MUST | 1 ngày | REST endpoints để quản lý camera |
| [ ] | 1.6 Camera capture worker | MUST | 2 ngày | Webcam + RTSP reading, frame loop |
| [ ] | 1.7 Frame resize + FPS | MUST | 1 ngày | Performance baseline |

**Có thể phân phối:** Hệ thống khởi động với `docker compose up`. API phục vụ camera CRUD. Camera đọc khung.

### Giai đoạn 2 - Core AI Pipeline (Tuần 3-4)

**Mục tiêu:** Phát hiện người, track họ, face recognition.

| Nhiệm vụ | Ưu tiên | Nỗ lực | Mô tả |
|---|---|---|---|
| 2.1 Mô-đun phát hiện YOLO | PHẢI | 2 ngày | YOLOv11 phát hiện người với tính năng lọc tin cậy |
| 2.2 Bản vẽ Bounding box | PHẢI | 0,5 ngày | Chú thích khung bằng hộp phát hiện |
| 2.3 Tích hợp ByteTrack | PHẢI | 2 ngày | Multi-object tracking với ID liên tục |
| 2.4 Trực quan hóa Track | PHẢI | 1 ngày | Vẽ ID track, quỹ đạo trên khung |
| 2.5 Nhận diện khuôn mặt (RetinaFace) | PHẢI | 2 ngày | Face detection trong ảnh người |
| 2.6 Face embedding (ArcFace) | PHẢI | 2 ngày | Tạo các phần nhúng 512-d |
| 2.7 Logic khớp khuôn mặt | PHẢI | 1 ngày | Cosine similarity, phân loại đã biết/chưa biết |
| 2.8 Đăng ký người API | PHẢI | 1 ngày | Tải hình ảnh lên, tạo nội dung nhúng, lưu trữ trong DB |
| 2.9 Pipeline orchestrator | PHẢI | 2 ngày | Phối hợp tất cả các công đoạn, thực hiện có điều kiện |

**Có thể phân phối:** Nguồn cấp dữ liệu camera trực tiếp hiển thị những người được phát hiện với các bounding box, ID track và nhãn tên cho các khuôn mặt được nhận dạng.

### Giai đoạn 3 - Lớp thông minh (Tuần 5-6)

**Mục tiêu:** Anomaly detection, cảnh báo, phát lại, WebSocket.

| Nhiệm vụ | Ưu tiên | Nỗ lực | Mô tả |
|---|---|---|---|
| 3.1 Bất thường rule engine | PHẢI | 2 ngày | Hệ thống tính điểm dựa trên quy tắc |
| 3.2 Temporal smoothing | PHẢI | 1 ngày | Ngăn chặn nhấp nháy alert |
| 3.3 Tạo Alert service | PHẢI | 1 ngày | Tạo cảnh báo từ các sự kiện bất thường |
| 3.4 Event kiên trì | PHẢI | 1 ngày | Lưu trữ sự kiện trong PostgreSQL |
| 3.5 Tích hợp Redis pub/sub | PHẢI | 2 ngày | Giao tiếp AI worker → backend |
| 3.6 Máy chủ WebSocket | PHẢI | 2 ngày | Đẩy thời gian thực tới frontend |
| 3.7 Replay buffer | PHẢI | 2 ngày | frame buffer tròn, tiết kiệm clip |
| 3.8 Alert CRUD API | PHẢI | 1 ngày | Liệt kê, xác nhận, giải quyết cảnh báo |
| 3.9 Lịch sử Event API | PHẢI | 1 ngày | Truy vấn event được phân trang |

**Có thể phân phối:** Hệ thống phát hiện sự bất thường, tạo cảnh báo, lưu clip phát lại, đẩy thông báo qua WebSocket.

### Giai đoạn 4 — Frontend Dashboard (Tuần 7-8)

**Mục tiêu:** dashboard có thể sử dụng được với nguồn cấp dữ liệu trực tiếp, cảnh báo, quản lý.| Nhiệm vụ | Ưu tiên | Nỗ lực | Mô tả |
|---|---|---|---|
| 4.1 Cài đặt React + Vite + Tailwind | PHẢI | 0,5 ngày | Dự án ban đầu |
| 4.2 Bố cục (thanh bên + thanh trên cùng) | PHẢI | 1 ngày | Vỏ ứng dụng |
| 4.3 Trang Dashboard | PHẢI | 2 ngày | Thẻ thống kê, lưới camera, bảng alert |
| 4.4 Trình phát trực tiếp Camera | PHẢI | 2 ngày | Kết xuất khung WebSocket |
| Tấm nền 4.5 Alert | PHẢI | 1 ngày | Thẻ alert thời gian thực với các màu sắc nghiêm trọng |
| 4.6 Trang quản lý Alert | PHẢI | 1 ngày | Lịch sử alert đầy đủ với các hành động |
| 4.7 Trang lịch sử Event | PHẢI | 1 ngày | Nhật ký event có thể tìm kiếm |
| 4.8 Trang tuyển sinh cá nhân | PHẢI | 2 ngày | Tải lên khuôn mặt, quản lý người |
| 4.9 Trình phát lại | QUAN TRỌNG | 1 ngày | Phát clip bằng chứng |
| 4.10 Cửa hàng Zustand | PHẢI | 1 ngày | Quản lý nhà nước cho mọi dữ liệu |

**Có thể phân phối:** Hoàn thành dashboard hiển thị nguồn cấp dữ liệu camera trực tiếp, cảnh báo thời gian thực, lịch sử event, quản lý cá nhân.

### Giai đoạn 5 - AI nâng cao (Tuần 9-11)

**Mục tiêu:** Action recognition và anomaly detection nâng cao.

| Nhiệm vụ | Ưu tiên | Nỗ lực | Mô tả |
|---|---|---|---|
| 5.1 MediaPipe pose estimation | QUAN TRỌNG | 2 ngày | Trích xuất các điểm chính của bộ xương |
| 5.2 Hình dung tư thế | QUAN TRỌNG | 1 ngày | Vẽ lớp phủ bộ xương |
| 5.3 Thu thập dữ liệu hành động | QUAN TRỌNG | 2 ngày | Tổng hợp các clip đánh nhau/ngã/chạy/đi |
| 5.4 Tập dữ liệu tiền xử lý | QUAN TRỌNG | 2 ngày | Trích xuất trình tự tư thế |
| 5.5 Tàu CNN+LSTM model | QUAN TRỌNG | 3 ngày | Phân loại hành động đào tạo |
| 5.6 Suy luận thời gian thực | QUAN TRỌNG | 2 ngày | Tích hợp vào Pipeline |
| 5.7 Quy tắc bất thường nâng cao | QUAN TRỌNG | 1 ngày | Quy tắc dựa trên khu vực, dựa trên thời gian |
| 5.8 Điều chỉnh dương tính giả | QUAN TRỌNG | 1 ngày | Tối ưu hóa ngưỡng |

**Có thể phân phối:** Hệ thống nhận dạng các hành động (đánh nhau, ngã, chạy) và tạo ra các cảnh báo bất thường chính xác.

### Giai đoạn 6 - Tiếng Ba Lan & Demo (Tuần 12-14)

**Mục tiêu:** Multi-camera, tối ưu hóa, testing, chuẩn bị luận án.

| Nhiệm vụ | Ưu tiên | Nỗ lực | Mô tả |
|---|---|---|---|
| 6.1 Trình quản lý Multi-camera | QUAN TRỌNG | 2 ngày | Xử lý camera đồng thời |
| 6.2 Tối ưu hóa GPU | QUAN TRỌNG | 2 ngày | FP16, trộn, frame skipping |
| 6.3 Tối ưu hóa bộ nhớ | QUAN TRỌNG | 1 ngày | Giới hạn bộ đệm, dọn dẹp |
| 6.4 Kiểm tra Backend | QUAN TRỌNG | 2 ngày | Các bài kiểm tra API và service |
| 6.5 Bài kiểm tra AI pipeline | QUAN TRỌNG | 1 ngày | Bài kiểm tra đơn vị cho từng mô-đun |
| 6.6 Điểm chuẩn FPS | PHẢI | 1 ngày | Số liệu hiệu suất tài liệu |
| 6.7 Sơ đồ kiến ​​trúc hệ thống | PHẢI | 1 ngày | Đối với bài luận văn |
| 6.8 Kịch bản demo | PHẢI | 2 ngày | Chuẩn bị video test, script demo |
| 6.9 Slide thuyết trình | PHẢI | 2 ngày | Slide bảo vệ luận văn |
| 6.10 testing cuối cùng | PHẢI | 2 ngày | Xác thực từ đầu đến cuối |

**Có thể bàn giao:** Hệ thống chất lượng sản xuất đã sẵn sàng để bảo vệ luận án.

---

## 3. Phạm vi MVP

### Sản phẩm khả thi tối thiểu là gì?

MVP là bộ tính năng nhỏ nhất thể hiện sự đóng góp cốt lõi của luận điểm: **anomaly detection được hỗ trợ bởi AI trong video giám sát**.

```
MVP = Camera Capture + YOLO Detection + ByteTrack Tracking 
    + Face Recognition + Anomaly Alerts + Dashboard
```
### Ma trận tính năng MVP

| Tính năng | Trong MVP? | Biện minh |
|---|---|---|
| Chụp Camera (webcam) | ✅ CÓ | Đầu vào cốt lõi |
| YOLO phát hiện người | ✅ CÓ | AI cốt lõi |
| Theo dõi ByteTrack | ✅ CÓ | AI cốt lõi |
| Face recognition (đã biết/chưa biết) | ✅ CÓ | Sự khác biệt cốt lõi |
| Sự bất thường rule engine | ✅ CÓ | Trí tuệ cốt lõi |
| Cảnh báo WebSocket theo thời gian thực | ✅ CÓ | Kinh nghiệm cốt lõi |
| Dashboard với nguồn cấp dữ liệu trực tiếp | ✅ CÓ | Giao diện người dùng cốt lõi |
| Dashboard Alert | ✅ CÓ | Đầu ra cốt lõi |
| REST API (CRUD) | ✅ CÓ | Lõi backend |
| Hỗ trợ RTSP camera | ✅ CÓ | Dễ dàng thêm |
| Phát lại clip | ⚠️ MỘT PHẦN | Chỉ trước event, không có giao diện người dùng |
| Pose estimation | ❌ KHÔNG | Thêm sau MVP |
| Action recognition | ❌ KHÔNG | Thêm sau MVP |
| Đa-camera | ❌ KHÔNG | Thêm sau MVP |
| Phân tích bản đồ nhiệt | ❌ KHÔNG | Tính năng tùy chọn |
| Trợ lý AI | ❌ KHÔNG | Kéo dài mục tiêu |

### Mốc thời gian MVP: 6-8 tuần

---

## 4. Tính năng tùy chọn (Post-MVP)

| Tính năng | Nỗ lực | Tác động | Ưu tiên |
|---|---|---|---|
| Action recognition (chiến đấu/ngã) | 2 tuần | CAO - ấn tượng cho luận án | P1 |
| Hỗ trợ Multi-camera | 1 tuần | TRUNG BÌNH - hiển thị khả năng mở rộng | P2 |
| Phát lại bằng chứng chơi | 3 ngày | TRUNG BÌNH — hệ thống bằng chứng hoàn chỉnh | P2 |
| Trực quan hóa bản đồ nhiệt | 3 ngày | Tác động thị giác CAO | P3 |
| Nhận dạng lại camera chéo | 2 tuần | WOW - rất tiên tiến | P4 |
| Trợ lý bảo mật AI (LLM) | 1 tuần | WOW — bản demo ấn tượng | P4 |
| Thông báo Telegram | 1 ngày | THẤP — tiện ích bổ sung dễ dàng | P5 |
| Báo cáo sự cố PDF | 2 ngày | TRUNG BÌNH — đầu ra chuyên nghiệp | P5 |

---

## 5. Các mốc quan trọng của Luận văn

| Cột mốc | Ngày mục tiêu | Sản phẩm bàn giao |
|---|---|---|
| M1: Đã hoàn thiện phần móng | Tuần 2 | Ngăn xếp Docker, bộ xương API, chụp camera |
| M2: AI cốt lõi đang hoạt động | Tuần 4 | YOLO + theo dõi + face recognition trên video trực tiếp |
| M3: Lớp thông minh | Tuần 6 | Anomaly detection, cảnh báo, phát lại clip |
| M4: Dashboard hoàn thành | Tuần 8 | Giao diện người dùng đầy đủ với nguồn cấp dữ liệu trực tiếp và quản lý alert |
| M5: AI nâng cao | Tuần 11 | Action recognition, quy tắc bất thường nâng cao |
| M6: Sẵn sàng làm luận văn | Tuần 14 | Testing, tài liệu, chuẩn bị demo |

### Đường quan trọng

```
Camera → YOLO → ByteTrack → Face Recognition → Anomaly Engine → WebSocket → Dashboard
```
**Mọi thứ trên đường dẫn này đều chặn mọi thứ xuôi dòng.** Nếu face recognition mất thêm 1 tuần thì anomaly engine, cảnh báo và dashboard đều thay đổi trong 1 tuần.

### Giảm thiểu rủi ro

| Rủi ro | Giảm nhẹ |
|---|---|
| GPU không có sẵn | Kiểm tra với chế độ CPU (FPS thấp hơn nhưng vẫn hoạt động) |
| Độ chính xác của Face recognition quá thấp | Sử dụng nhiều hình ảnh được đăng ký hơn cho mỗi người, điều chỉnh ngưỡng |
| Đào tạo Action recognition không thành công | Quay lại phát hiện hành động dựa trên quy tắc (tốc độ + hướng) |
| Vấn đề về hiệu suất của WebSocket | Giảm tốc độ frame, nén frame |
| Sự cố chuyển tiếp Docker GPU | Chạy AI worker bên ngoài Docker, chỉ DB/Redis trong vùng chứa |

---

## 6. Định nghĩa Hoàn thành

Một nhiệm vụ được coi là "Hoàn thành" khi:

1. ✅ Tính năng hoạt động như mô tả trong tài liệu nhiệm vụ
2. ✅ Mã tuân theo tiêu chuẩn mã hóa
3. ✅ Không có sự hồi quy trong các tính năng hiện có
4. ✅ Các chức năng chính có chuỗi tài liệu
5. ✅ Code cam kết đúng thông điệp
6. ✅ Nhiệm vụ được đánh dấu là `(x)` trong tài liệu giai đoạn
