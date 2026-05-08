# TẦM NHÌN DỰ ÁN

## 1. Tổng quan dự án

**AI Intelligent Surveillance System** là nền tảng giám sát video thời gian thực được hỗ trợ bởi AI được thiết kế để phát hiện track, nhận dạng và phân loại hành vi của con người trên nhiều nguồn cấp dữ liệu camera. Hệ thống kết hợp nhiều mô hình AI — object detection, multi-object tracking, face recognition, pose estimation và action recognition — vào một công cụ anomaly detection thống nhất tạo ra cảnh báo theo thời gian thực với tính năng phát lại bằng chứng.

Đây là một dự án luận văn tốt nghiệp đầy đủ được xây dựng bằng các phương pháp kỹ thuật cấp sản xuất: React dashboard, FastAPI backend, PostgreSQL, tính bền bỉ của Redis, giao tiếp thời gian thực WebSocket và một bộ nhớ đệm Docker deployment.

### Điểm khác biệt chính

Không giống như các hệ thống camera quan sát truyền thống yêu cầu sự giám sát của con người, hệ thống này tự động hiểu *ai* đang ở trong frame, *họ* đang làm gì và *liệu* điều đó có bất thường hay không — sau đó cảnh báo cho người vận hành trong thời gian thực bằng bằng chứng hữu ích.

---

## 2. Vấn đề được giải quyết

| Vấn đề | Cách chúng tôi giải quyết nó |
|---|---|
| Người vận hành không thể giám sát nhiều camera 24/7 | AI pipeline tự động xử lý tất cả các nguồn cấp dữ liệu |
| CCTV truyền thống chỉ ghi hình, không hiểu | YOLO + ByteTrack + action recognition cung cấp sự hiểu biết về ngữ nghĩa |
| Những kẻ xâm nhập không xác định sẽ không bị phát hiện | Face recognition phân loại người đã biết và người chưa biết |
| Sự cố bạo lực được nhận ra quá muộn | Action recognition phát hiện đánh nhau, té ngã, chạy theo thời gian thực |
| Không có dấu vết bằng chứng cho sự cố | Replay buffer tự động quay các clip event trước/sau |
| Alert mệt mỏi do dương tính giả | Công cụ chấm điểm bất thường với temporal smoothing giúp giảm tiếng ồn |
| Thiếu giám sát tập trung dashboard | React dashboard với nguồn cấp dữ liệu trực tiếp, cảnh báo và phân tích |

---

## 3. Mục tiêu hệ thống

### Mục tiêu chính (PHẢI CÓ)

1. **Phát hiện người theo thời gian thực** — Phát hiện tất cả những người trong nguồn cấp dữ liệu camera ở ≥15 FPS
2. **Multi-object tracking** — Gán ID liên tục cho những người được theo dõi trên các khung
3. **Face recognition** — Phân loại người là đã biết (đã đăng ký) hoặc chưa biết (người lạ)
4. **Cảnh báo người lạ** — Tạo cảnh báo theo thời gian thực khi phát hiện thấy người lạ
5. **Action recognition** — Phân loại hành động của con người (đánh nhau, ngã, chạy, đi)
6. **Anomaly detection** — Chấm điểm và phân loại hành vi bất thường
7. **dashboard thời gian thực** — Nguồn cấp dữ liệu camera trực tiếp với lớp phủ, Dashboard alert, số liệu thống kê
8. **Cảnh báo WebSocket** — Đẩy cảnh báo tới dashboard ngay lập tức
9. **Phát lại bằng chứng** — Tự động quay và lưu trữ các video clip xung quanh các sự kiện bất thường
10. **REST API** — CRUD đầy đủ dành cho máy ảnh, sự kiện, cảnh báo, con người

### Mục tiêu phụ (QUAN TRỌNG)

11. **Hỗ trợ Multi-camera** — Xử lý đồng thời 2-4 camera
12. **Phân tích bản đồ nhiệt** — Trực quan hóa mật độ người theo thời gian
13. **Báo cáo sự cố** — Tạo bản tóm tắt các điểm bất thường được phát hiện

### Mục tiêu kéo dài (WOW / TÙY CHỌN)14. **Hệ thống giải thích AI** — Mô tả bằng ngôn ngữ tự nhiên về lý do cảnh báo được kích hoạt
15. **Theo dõi Cross-camera** — Xác định lại người trên các camera khác nhau
16. **Trợ lý bảo mật AI** — Truy vấn ngôn ngữ tự nhiên được hỗ trợ bởi LLM trong lịch sử event

---

## 4. Khả năng của hệ thống

### 4.1 Khả năng AI

| Năng lực | Model/Thuật toán | Đầu ra |
|---|---|---|
| Phát hiện người | YOLOv11 | Bounding box + confidence score |
| Multi-Object Tracking | ByteTrack | ID track liên tục cho mỗi người |
| Nhận diện khuôn mặt | InsightFace (RetinaFace) | Bounding box khuôn mặt |
| Face Recognition | InsightFace (ArcFace) | nhúng 512-d, khớp danh tính |
| Pose Estimation | MediaPipe Pose | 33 điểm cơ thể mỗi người |
| Action Recognition | CNN + LSTM (tùy chỉnh) | Lớp hành động + sự tự tin |
| Anomaly Detection | Rule engine + ghi điểm | Điểm bất thường 0-100, mức độ nghiêm trọng |

### 4.2 Khả năng của hệ thống

| Năng lực | Mô tả |
|---|---|
| Truyền phát thời gian thực | Truyền frame dựa trên WebSocket tới dashboard |
| Sự kiên trì của Event | Tất cả các sự kiện được lưu trữ trong PostgreSQL có dấu thời gian |
| Thu thập bằng chứng | Bộ đệm tròn ghi lại ±30 giây xung quanh các sự kiện |
| Quản lý Alert | Tạo, xác nhận, giải quyết vòng đời alert |
| Quản lý Camera | Thêm/xóa/cấu hình camera qua API |
| Người đăng ký | Tải hình ảnh khuôn mặt lên để đăng ký người đã biết |

---

## 5. Yêu cầu phi chức năng

### 5.1 Hiệu suất

| Số liệu | Mục tiêu | Cơ sở lý luận |
|---|---|---|
| Phát hiện FPS | ≥15 FPS mỗi camera | Mức tối thiểu để nhận biết thời gian thực mượt mà |
| Độ trễ Alert | <2 giây từ đầu đến cuối | Từ phát hiện đến thông báo dashboard |
| Thời gian phản hồi API | <200ms (tr95) | Hiệu suất API web tiêu chuẩn |
| Thời gian tải Dashboard | <3 giây | Sơn ý nghĩa đầu tiên |
| Camera đồng thời | 2-4 camera | Phạm vi luận án, ràng buộc GPU đơn |

### 5.2 Confidence

- Camera tự động kết nối lại khi mất kết nối (thử lại với thời gian chờ theo cấp số nhân)
- Suy thoái nhẹ nhàng: nếu face recognition chậm, việc phát hiện + theo dõi sẽ tiếp tục
- Loại bỏ trùng lặp Event: sự bất thường tương tự trong cửa sổ 30 giây → một alert

### 5.3 Khả năng bảo trì

- Kiến trúc sạch sẽ với sự tách biệt các mối quan tâm
- Python có chú thích kiểu (tương thích với mypy)
- TypeScript cho frontend
- Mô-đun AI pipeline (mỗi giai đoạn có thể thay thế độc lập)
- Ghi nhật ký toàn diện với đầu ra có cấu trúc

### 5.4 Bảo mật

- Xác thực API thông qua mã thông báo JWT (TÙY CHỌN cho luận án, nhưng kiến trúc hỗ trợ nó)
- Đã xác thực kết nối WebSocket
- Dữ liệu Face embedding được xử lý dưới dạng PII - không được hiển thị trong phản hồi API
- Cấu hình dựa trên môi trường (không có bí mật trong mã)

### 5.5 Khả năng triển khai

- Một `docker-compose up` để khởi động toàn bộ hệ thống
- Cấu hình dành riêng cho môi trường thông qua các tệp `.env`
- Proxy ngược Nginx để định tuyến sản xuất
- Điểm cuối Health check cho tất cả các dịch vụ

---

## 6. Ranh giới phạm vi

### Trong phạm vi- Máy chủ đơn deployment (môi trường demo luận văn)
- Webcam + nguồn RTSP camera
- Phát hiện tập trung vào con người (không phải phương tiện, động vật, v.v.)
- Các mẫu YOLO + InsightFace được đào tạo trước (không đào tạo tùy chỉnh để phát hiện/khuôn mặt)
- action recognition model được đào tạo tùy chỉnh (CNN+LSTM trên bộ dữ liệu công khai)

### Ngoài phạm vi

- Đám mây deployment (AWS/GCP)
- Ứng dụng di động
- Phân tích âm thanh
- Nhận dạng biển số xe
- Kiến trúc đa máy chủ phân tán
- Hệ thống xác thực/ủy quyền của người dùng cuối (chỉ dành cho quản trị viên cho luận án)

---

## 7. Tiêu chí thành công

| Tiêu chí | Đo lường |
|---|---|
| Độ chính xác phát hiện người | mAP ≥ 0,7 trên đoạn phim thử nghiệm |
| Độ chính xác của Face recognition | ≥90% số người đã đăng ký |
| Độ chính xác của Action recognition | ≥80% khi phân loại 4 lớp |
| Hiệu suất thời gian thực | ≥15 FPS được duy trì trên một GPU |
| Tính ổn định của hệ thống | Chạy liên tục 1 giờ không gặp sự cố |
| Demo luận văn | Bản demo trực tiếp với tất cả các tính năng cốt lõi đang hoạt động |
