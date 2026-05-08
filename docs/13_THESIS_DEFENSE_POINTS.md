# ĐIỂM BẢO VỆ LUẬN ÁN

## 1. Quyết định về mặt kỹ thuật

### 1.1 Tại sao nguyên khối mô-đun thay vì microservice?

**Quyết định:** Cơ sở mã đơn với các quy trình riêng biệt (backend + AI worker), không phải vi dịch vụ.

**Điểm phòng thủ:**
- Microservices giải quyết vấn đề mở rộng quy mô tổ chức (nhiều nhóm), chứ không phải mở rộng quy mô kỹ thuật. Đây là một luận án của một nhà phát triển.
- Chi phí mạng giữa các vi dịch vụ thực sự sẽ *giảm* hiệu suất cho quy trình thời gian thực của chúng tôi.
- Việc gỡ lỗi đơn giản hơn đáng kể với cơ sở mã được chia sẻ.
- Docker Compose giúp chúng tôi cách ly quy trình mà không gây phức tạp cho vi dịch vụ.
- Kiến trúc *hỗ trợ* phân rã trong tương lai: ranh giới mô-đun rõ ràng, giao tiếp Redis pub/sub, khả năng triển khai độc lập.

**Chuẩn bị phản biện:**
> "Tại sao không sử dụng hàng đợi tin nhắn như RabbitMQ?"  
> Redis pub/sub cung cấp đủ ngữ nghĩa thông điệp cho trường hợp sử dụng của chúng tôi. Chúng tôi không cần tính liên tục của tin nhắn hoặc định tuyến phức tạp — các sự kiện được backend sử dụng ngay lập tức. Redis cũng đóng vai trò kép như bộ đệm khung của chúng tôi, giảm thiểu các thành phần cơ sở hạ tầng.

### 1.2 Tại sao FastAPI thay vì Django/Flask?

**Quyết định:** FastAPI dành cho backend.

**Điểm phòng thủ:**
- Không đồng bộ/chờ đợi gốc — rất quan trọng đối với việc xử lý WebSocket và I/O không chặn
- Xác thực Pydantic tích hợp — xác thực yêu cầu/phản hồi tự động schema
- Tài liệu OpenAPI được tạo tự động
- Gợi ý kiểu Python hiện đại xuyên suốt
- Hỗ trợ WebSocket là hạng nhất, không phải tiện ích mở rộng của bên thứ ba
- Hiệu suất: FastAPI là một trong những web framework Python nhanh nhất (ngang bằng với Node.js Express)

### 1.3 Tại sao PostgreSQL thay vì MongoDB?

**Quyết định:** PostgreSQL quan hệ database.

**Điểm phòng thủ:**
- Dữ liệu của chúng tôi vốn có tính chất quan hệ: camera → sự kiện → cảnh báo → con người
- Đảm bảo tính nhất quán mạnh mẽ (ACID) — quan trọng đối với việc quản lý trạng thái alert
- Các cột JSONB mang lại cho chúng tôi sự linh hoạt giống như tài liệu khi cần thiết (trường event `data`)
- Công cụ hoàn thiện: di chuyển Alembic, SQLAlchemy ORM
- Tốt hơn cho các truy vấn phức tạp (tham gia sự kiện với mọi người, lọc theo phạm vi thời gian)

**Khi nào MongoDB sẽ tốt hơn?**
- Nếu chúng tôi lưu trữ các đầu ra AI model thô (mục nhúng, chuỗi điểm chính) làm dữ liệu chính
- Nếu schema thay đổi thường xuyên trong quá trình phát triển
- Đối với trường hợp của chúng ta: schema đã được xác định rõ ràng nên quan hệ là lựa chọn đúng đắn

### 1.4 Tại sao Zustand lại thay thế Redux?

**Quyết định:** Zustand để quản lý trạng thái frontend.

**Điểm phòng thủ:**
- Redux yêu cầu nhiều bản tóm tắt hơn gấp 3 lần: hành động, người tạo hành động, bộ rút gọn, bộ chọn
- Cửa hàng Zustand đơn giản là JavaScript — không có đường cong học tập cho các thành viên trong nhóm
- Hỗ trợ đăng ký tích hợp (lý tưởng cho các bản cập nhật WebSocket)
- Không cần trình bao bọc Nhà cung cấp - giảm độ sâu của cây thành phần
- Đối với ứng dụng quy mô luận án (6 trang, ~10 cửa hàng), Redux đang sử dụng kỹ thuật quá mức

---

## 2. Quyết định về kiến trúc AI

### 2.1 Tại sao YOLOv11 lại tốt hơn R-CNN hoặc SSD nhanh hơn?

**Quyết định:** YOLOv11 để phát hiện người.**Điểm phòng thủ:**
- **Tốc độ:** YOLOv11n đạt ~25 FPS trên GPU dành cho người tiêu dùng — cần thiết cho thời gian thực
- **Độ chính xác:** mAP có thể so sánh với máy dò hai giai đoạn trên lớp người
- **Đơn giản:** Phát hiện một lần, không có mạng đề xuất khu vực
- **Cộng đồng:** Thư viện Ultralytics cung cấp các trọng số được đào tạo trước, API dễ dàng, xuất sang TensorRT

**Bảng so sánh khả năng phòng thủ:**

| Máy dò | FPS (GPU) | mAP (người) | Độ phức tạp |
|---|---|---|---|
| YOLOv11n | ~25 | 0,71 | Thấp |
| YOLOv11s | ~18 | 0,75 | Thấp |
| R-CNN nhanh hơn | ~5 | 0,78 | Cao |
| SSD MobileNet | ~30 | 0,65 | Thấp |

**Đánh đổi:** Chúng tôi hy sinh ~3% mAP để cải thiện tốc độ gấp 5 lần. Đối với giám sát, tốc độ quan trọng hơn độ chính xác cận biên.

### 2.2 Tại sao ByteTrack lại thay thế DeepSORT?

**Quyết định:** ByteTrack dành cho multi-object tracking.

**Điểm phòng thủ:**
- DeepSORT yêu cầu trình trích xuất tính năng ngoại hình riêng biệt (bổ sung model, bổ sung độ trễ)
- ByteTrack chỉ sử dụng confidence phát hiện để liên kết - không cần trích xuất tính năng
- ByteTrack khôi phục các phát hiện "bị mất" bằng cách sử dụng các hộp có confidence thấp mà DeepSORT loại bỏ
- Kết quả được công bố cho thấy ByteTrack vượt trội hơn DeepSORT trên điểm chuẩn của Bộ GTVT
- Đơn giản hơn để thực hiện và duy trì

**Thông tin chi tiết quan trọng để phòng thủ:**
> "Đổi mới quan trọng của ByteTrack là liên kết *tất cả* các hộp phát hiện, bao gồm cả các hộp phát hiện có confidence thấp, với các dấu vết hiện có. Điều này làm giảm việc chuyển đổi ID trong các cảnh đông người vì những người bị che khuất thường có các phát hiện có confidence thấp mà ByteTrack vẫn có thể khớp."

### 2.3 Tại sao InsightFace qua FaceNet/dlib?

**Quyết định:** InsightFace (RetinaFace + ArcFace) để phát hiện và face recognition.

**Điểm phòng thủ:**
- RetinaFace cung cấp tính năng nhận diện khuôn mặt + mốc 5 điểm trong một lần di chuyển
- Công nghệ nhúng ArcFace là công nghệ tiên tiến nhất để xác minh khuôn mặt (LFW: 99,83%)
- Thư viện InsightFace cung cấp các mô hình được đào tạo trước, không cần đào tạo tùy chỉnh
- Phần nhúng 512-d đủ nhỏ gọn để khớp cosine similarity theo thời gian thực
- Xử lý nhiều tư thế và ánh sáng tốt hơn so với máy dò dựa trên HOG của dlib

### 2.4 Tại sao CNN+LSTM lại thay thế máy biến áp?

**Quyết định:** Trích xuất tính năng CNN + mô hình hóa thời gian LSTM cho action recognition.

**Điểm phòng thủ:**
- LSTM tự nhiên cho các chuỗi thời gian (đặt các điểm chính theo thời gian)
- Các mẫu máy biến áp (TimeSformer, ViViT) chính xác hơn nhưng chậm hơn đáng kể
- Đối với 4 lớp hành động, LSTM cung cấp đủ độ chính xác
- Dễ huấn luyện hơn với số lượng dữ liệu hạn chế (mô hình máy biến áp cần nhiều dữ liệu hơn)
- CNN trích xuất các đặc điểm không gian từ các điểm chính, LSTM tìm hiểu các mẫu thời gian

**Biện minh về kiến trúc:**

```
Input: 30 frames × 33 keypoints × 3 coords = 30 × 99 features
CNN: 99 → 256 → 128 (per-frame spatial features)
LSTM: 128 hidden × 2 layers (temporal modeling)
Output: 4 classes (walk, run, fight, fall)
```
### 2.5 Tại sao Anomaly Detection dựa trên quy tắc lại thay vì các mô hình đã học?

**Quyết định:** Tính điểm bất thường dựa trên quy tắc thay vì bộ mã hóa tự động/GAN.

**Điểm phòng thủ:**
- **Khả năng diễn giải:** Các quy tắc đưa ra lời giải thích mà con người có thể đọc được ("Đã phát hiện người không xác định vào ban đêm")
- **Khả năng điều chỉnh:** Ngưỡng có thể được điều chỉnh mà không cần đào tạo lại
- **Không cần dữ liệu đào tạo:** Bộ dữ liệu Anomaly detection để giám sát bị hạn chế
- **Tính minh bạch:** Đối với hệ thống an ninh, người vận hành cần hiểu *tại sao* cảnh báo cháy
- **Đủ độ chính xác:** Đối với các loại dị thường được xác định (người chưa xác định, đánh nhau), các quy tắc nắm bắt tốt các mẫu

**Khi nào các mô hình đã học sẽ tốt hơn?**
- Phát hiện các loại dị thường mới/không xác định không được xác định trước trong quy tắc
- Khi các mẫu bất thường quá phức tạp đối với các quy tắc thủ công
- Đối với trường hợp của chúng tôi: chúng tôi có các loại dị thường được xác định rõ ràng, làm cho các quy tắc trở thành lựa chọn thực dụng

---

## 3. Thử thách thời gian thực

### Thử thách 3.1: Độ trễ xử lý khung

**Vấn đề:** Suy luận của AI mất 30-60 mili giây cho mỗi frame. Ở tốc độ 30 FPS, frame sẽ đến sau mỗi 33 mili giây. Chúng tôi không thể xử lý mọi frame.

**Giải pháp:**
- Xử lý ở 15 FPS (mỗi frame thứ 2) — đủ cho nhận thức của con người
- Sử dụng frame skipping khi Pipeline bị tụt lại phía sau
- Tách luồng chụp camera khỏi luồng xử lý
- Hiển thị frame được xử lý mới nhất, không phải mọi frame đã chụp

### 3.2 Thử thách: Băng thông WebSocket

**Vấn đề:** Truyền phát frame JPEG ở 15 camera FPS × 4 = băng thông đáng kể.

**Giải pháp:**
- Nén frame về chất lượng JPEG 70 (giảm kích thước ~60% so với chất lượng 95)
- Chỉ truyền phát camera mà người dùng đang tích cực xem
- Giảm độ phân giải cho chế độ xem lưới (4 camera), độ phân giải đầy đủ cho chế độ xem đơn
- Backend điều chỉnh tốc độ frame dựa trên khả năng của máy khách

### 3.3 Thử thách: AI Worker ↔ Backend Giao tiếp

**Vấn đề:** AI worker tạo ra các sự kiện với tốc độ cao. Backend phải tồn tại và phát sóng mà không trở thành nút cổ chai.

**Giải pháp:**
- Redis pub/sub để liên lạc tách rời (AI worker không chờ backend)
- Backend chèn database (cứ sau 1 giây, không phải mọi event)
- Các sự kiện phát hiện được điều chỉnh (1 sự kiện mỗi giây trên mỗi camera cho DB)
- Cảnh báo được xử lý ngay lập tức (âm lượng thấp, mức độ quan trọng cao)

### 3.4 Thử thách: Quản lý bộ nhớ

**Vấn đề:** Việc lưu trữ bộ đệm khung, lịch sử tư thế và trạng thái track cho nhiều máy ảnh sẽ tiêu tốn bộ nhớ đáng kể.

**Giải pháp:**
- Replay buffer sử dụng frame nén JPEG (giảm bộ nhớ 5x)
- Lịch sử đặt giới hạn ở 30 frame trên mỗi track (deque with maxlen)
- Các bản nhạc đã xóa đã được dọn sạch tất cả trạng thái liên quan
- Tối đa 450 frame (30 giây) trong replay buffer mỗi camera

---

## 4. Quyết định về khả năng mở rộng

### 4.1 Hệ thống mở rộng quy mô như thế nào?

**Hỗ trợ thiết kế hiện tại:**| Kích thước tỷ lệ | Chiến lược | Giới hạn |
|---|---|---|
| Thêm máy ảnh | Một quy trình AI worker cho mỗi camera | Bị giới hạn bởi bộ nhớ/lõi GPU |
| Nhiều người dùng hơn (dashboard) | Backend không có trạng thái, hãy thêm phiên bản | Cân bằng tải Nginx |
| Thêm sự kiện | PostgreSQL xử lý hàng triệu hàng với các chỉ mục phù hợp | Phân vùng theo thời gian nếu cần |
| Suy luận nhanh hơn | Xuất khẩu TensorRT model, độ chính xác FP16 | Cải thiện 2-3 lần |

### 4.2 Điều gì sẽ thay đổi ở quy mô doanh nghiệp?

| Thành phần | Luận văn | Doanh nghiệp |
|---|---|---|
| Công nhân AI | 1-4 quy trình trên một máy chủ | Nhóm Kubernetes với các nút GPU |
| Database | Đơn PostgreSQL | PostgreSQL với bản sao chỉ có quyền đọc + TimescaleDB |
| Message Broker | Redis pub/sub | Apache Kafka để phát trực tuyến event bền bỉ |
| Lưu trữ | Hệ thống tập tin cục bộ | Bộ lưu trữ đối tượng tương thích S3 |
| Giám sát | Tệp nhật ký | Prometheus + Grafana |

**Điểm bảo vệ:** "Kiến trúc của chúng tôi làm cho đường dẫn chuyển đổi rõ ràng. Giao diện Redis pub/sub giống nhau cho dù AI worker chạy cục bộ hay trên máy chủ từ xa. REST API không có trạng thái và có thể mở rộng theo chiều ngang."

---

## 5. Quyết định tối ưu hóa

### 5.1 Tại sao FP16 thay vì FP32?

- Suy luận FP16 sử dụng một nửa bộ nhớ và nhanh hơn ~2 lần trên các GPU hiện đại
- Mất độ chính xác là không đáng kể đối với các nhiệm vụ phát hiện (chênh lệch <0,5% mAP)
- GPU NVIDIA có lõi Tensor dành riêng cho FP16

### 5.2 Tại sao Face Recognition có điều kiện?

- Face recognition là giai đoạn Pipeline đắt nhất (~20ms mỗi mặt)
- Chạy trên mọi frame gây lãng phí điện toán — khuôn mặt của một người không thay đổi trong 1 giây
- Chiến lược của chúng tôi: chạy trên các đường đua mới, xác minh lại sau mỗi 30 frame, chạy thường xuyên hơn nếu confidence thấp
- Chi phí khấu hao: ~0,7ms mỗi frame thay vì ~20ms

### 5.3 Tại sao sử dụng JPEG Over H.264 cho khung WebSocket?

- JPEG: Mã hóa đơn giản, hỗ trợ trình duyệt phổ quát, không cần đàm phán codec
- H.264: Nén tốt hơn nhưng yêu cầu WebRTC hoặc MSE để phát lại trên trình duyệt
- Đối với luận văn (LAN deployment), băng thông JPEG chấp nhận được
- H.264 sẽ là lựa chọn cho deployment kết nối internet

---

## 6. Điểm nói chuyện phòng thủ

### 6.1 Lời mở đầu

> "Dự án này chứng minh một hệ thống giám sát AI cấp sản xuất kết hợp nhiều mô hình học sâu — object detection, multi-object tracking, face recognition và action recognition — thành một quy trình anomaly detection thời gian thực thống nhất. Hệ thống tự động hiểu ai đang ở trong camera, cái gì họ đang làm và liệu điều đó có bất thường hay không thì hãy cảnh báo cho người vận hành bằng bằng chứng."

### 6.2 Câu hỏi chuyên sâu kỹ thuật

**Hỏi: Bạn xử lý tắc nghẽn trong theo dõi như thế nào?**
> "Ưu điểm chính của ByteTrack là xử lý tắc nghẽn. Khi một người bị tắc nghẽn một phần, YOLO tạo ra phát hiện có confidence thấp. DeepSORT sẽ loại bỏ điều này. ByteTrack thực hiện vòng liên kết thứ hai bằng cách sử dụng các phát hiện có confidence thấp này, khớp chúng với các dấu vết hiện có dựa trên IoU. Điều này làm giảm đáng kể việc chuyển ID trong quá trình tắc nghẽn."**Q: Độ chính xác face recognition của bạn là bao nhiêu?**
> "Sử dụng InsightFace của ArcFace model với đối sánh cosine similarity, chúng tôi đạt được độ chính xác >90% đối với những người đã đăng ký với hơn 3 hình ảnh đăng ký cho mỗi người. Chúng tôi đặt ngưỡng đối sánh ở mức 0,5 cosine similarity — điều này giúp cân bằng độ chính xác (tránh kết quả trùng khớp sai) với khả năng thu hồi (không thiếu thông tin xác định) người). Ngưỡng có thể được định cấu hình cho mỗi deployment."

**Q: Bạn làm cách nào để ngăn chặn cảnh báo sai?**
> "Chúng tôi sử dụng ba chiến lược: (1) Temporal smoothing — trạng thái bất thường giảm dần, do đó việc phân loại sai tạm thời không gây ra cảnh báo. (2) Xác nhận tối thiểu — một sự bất thường phải tồn tại trong hơn 5 frame liên tiếp. (3) Thời gian hồi chiêu — cùng một loại bất thường cho cùng một track bị chặn trong 30 giây sau alert đầu tiên."

**Q: FPS của bạn là gì và điều gì hạn chế nó?**
> "Chúng tôi đạt được 15-25 FPS trên NVIDIA GPU. Nút thắt cổ chai là pose estimation (MediaPipe) khi phát hiện nhiều người — chúng tôi xử lý tối đa 5 người trên mỗi frame. Chúng tôi tối ưu hóa với suy luận FP16, face recognition có điều kiện (mỗi frame) Khung thứ 30) và frame skipping khi đường dẫn bị tụt lại phía sau."

**Q: Sản phẩm này khác với các sản phẩm giám sát hiện có như thế nào?**
> "Các hệ thống thương mại như Hikvision hoặc Dahua cung cấp khả năng phát hiện chuyển động cơ bản và một số face recognition. Hệ thống của chúng tôi bổ sung: (1) Hợp nhất nhiều model — kết hợp phát hiện, theo dõi, face recognition và action recognition trong một quy trình. (2) anomaly detection theo ngữ cảnh — hiểu rằng 'người chưa biết tại 3 giờ sáng' khác với 'người không xác định lúc 3 giờ chiều'. (3) Phát lại bằng chứng - quay clip tự động xung quanh các sự kiện bất thường (4) Ngăn xếp nguồn mở hoàn toàn - không khóa nhà cung cấp.

### 6.3 Câu hỏi kiến trúc

**Hỏi: Tại sao không sử dụng AI service dựa trên đám mây?**
> "Độ trễ. API đám mây tăng thêm 100-500 mili giây mỗi frame. Để giám sát thời gian thực ở 15 FPS, chúng tôi cần <66 mili giây mỗi frame. Suy luận tại chỗ là lựa chọn duy nhất để xử lý theo thời gian thực. Ngoài ra, dữ liệu giám sát rất nhạy cảm — việc gửi nguồn cấp dữ liệu camera đến các dịch vụ đám mây làm tăng mối lo ngại về quyền riêng tư."

**Q: Bạn sẽ triển khai tính năng này như thế nào cho một tòa nhà thực tế?**
> "Ngăn xếp Docker Compose có thể triển khai trên một máy trạm duy nhất với GPU. Đối với deployment lớn hơn: (1) Chạy nhân viên AI trên máy chủ GPU, mỗi máy chủ 4 camera. (2) Backend và database trên một máy chủ riêng biệt. (3) Camera RTSP được kết nối qua mạng tòa nhà. (4) Dashboard có thể truy cập qua mạng nội bộ của công ty. Kiến trúc không yêu cầu thay đổi — chỉ mở rộng số lượng phiên bản AI worker."

### 6.4 Tuyên bố kết thúc

> "Dự án này chứng tỏ rằng một nhóm nhỏ có thể xây dựng một hệ thống giám sát AI phức tạp bằng cách sử dụng các công cụ nguồn mở và thực hành kỹ thuật sản xuất. Kiến trúc mô-đun, tài liệu toàn diện và thiết kế quy trình thời gian thực giúp hệ thống này có thể bảo trì, mở rộng và sẵn sàng cho deployment trong thế giới thực."
