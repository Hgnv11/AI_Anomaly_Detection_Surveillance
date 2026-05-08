# KIẾN TRÚC FRONTEND

## 1. Ngăn xếp công nghệ

| Công nghệ | Phiên bản | Mục đích |
|---|---|---|
| React | 18+ | Khung giao diện người dùng |
| Vite | 5+ | Xây dựng công cụ và máy chủ dev |
| Tailwind CSS | 3+ | Khung CSS tiện ích đầu tiên |
| Zustand | 4+ | Quản lý nhà nước nhẹ |
| Khách hàng Socket.IO | 4+ | Giao tiếp WebSocket |
| React Router | 6+ | Định tuyến phía máy khách |
| Recharts | 2+ | Biểu đồ và phân tích |
| Lucide React | — | Thư viện biểu tượng |
| Axios | 1+ | Máy khách HTTP |

---

## 2. Phân cấp thành phần
```mermaid
graph TD
    App --> Router
    Router --> DashboardPage
    Router --> CamerasPage
    Router --> AlertsPage
    Router --> EventsPage
    Router --> PersonsPage
    Router --> ReplayPage

    DashboardPage --> Layout
    Layout --> Sidebar
    Layout --> Topbar
    Layout --> MainContent

    DashboardPage --> StatsRow
    DashboardPage --> CameraGrid
    DashboardPage --> AlertPanel

    StatsRow --> StatCard

    CameraGrid --> CameraCard
    CameraCard --> CameraPlayer
    CameraCard --> DetectionOverlay

    AlertPanel --> AlertCard
    AlertCard --> AlertBadge

    CamerasPage --> CameraList
    CamerasPage --> CameraConfigModal

    AlertsPage --> AlertTable
    AlertsPage --> AlertDetailModal

    EventsPage --> EventTable
    EventsPage --> EventFilters
    EventsPage --> EventTimeline

    PersonsPage --> PersonGrid
    PersonsPage --> PersonEnrollModal
    PersonsPage --> PersonDetailCard

    ReplayPage --> ReplayPlayer
    ReplayPage --> ReplayTimeline
    ReplayPage --> ReplayMetadata
```
---

## 3. Cấu trúc trang

### 3.1 Trang Dashboard (Chính)

Chế độ xem chính. Hiển thị nguồn cấp dữ liệu camera trực tiếp, cảnh báo hoạt động và thống kê hệ thống.

```
┌──────────────────────────────────────────────────────────┐
│  Topbar  [🔔 3 Active Alerts]  [System Status: Online]   │
├────────┬─────────────────────────────────────────────────┤
│        │  📊 Stats Row                                    │
│        │  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐           │
│  Side  │  │ Prsn │ │ Alrt │ │ Cams │ │ FPS  │           │
│  bar   │  └──────┘ └──────┘ └──────┘ └──────┘           │
│        │                                                  │
│  📷    │  📹 Camera Grid (2x2)                            │
│  🚨    │  ┌────────────┐ ┌────────────┐                  │
│  📋    │  │ Camera 1    │ │ Camera 2    │                  │
│  👤    │  │ [Live Feed] │ │ [Live Feed] │                  │
│  🔄    │  └────────────┘ └────────────┘                  │
│  ⚙️    │  ┌────────────┐ ┌────────────┐                  │
│        │  │ Camera 3    │ │ Camera 4    │                  │
│        │  │ [Live Feed] │ │ [Live Feed] │                  │
│        │  └────────────┘ └────────────┘                  │
│        │                                                  │
│        │  🚨 Alert Panel (right sidebar or bottom)        │
│        │  ┌─────────────────────────────────┐            │
│        │  │ 🔴 CRITICAL: Fighting - Cam 1   │            │
│        │  │ 🟡 MEDIUM: Unknown person - Cam 2│            │
│        │  └─────────────────────────────────┘            │
└────────┴─────────────────────────────────────────────────┘
```
### 3.2 Trang Máy ảnh

Quản lý nguồn camera. Thêm, chỉnh sửa, xóa, khởi động/dừng camera.

### 3.3 Trang cảnh báo

Lịch sử alert đầy đủ với các hành động lọc, sắp xếp, xác nhận/giải quyết.

### 3.4 Trang sự kiện

Nhật ký event có thể tìm kiếm. Lọc theo loại, mức độ nghiêm trọng, camera, phạm vi ngày.

### Trang 3,5 người

Quản lý tuyển sinh khuôn mặt. Thêm/xóa người đã biết, xem lịch sử phát hiện.

### 3.6 Trang phát lại

Người xem bằng chứng Phát lại các clip liên quan đến cảnh báo.

---

## 4. Quản lý Nhà nước (Zustand)

### Tại sao Zustand lại thay thế Redux?

- Bản tóm tắt tối thiểu (không có hành động, bộ giảm tốc, gửi đi)
- Hỗ trợ tích hợp cho đăng ký (không cần Nhà cung cấp)
- Dễ dàng tích hợp với các hoạt động không đồng bộ
- Đủ để áp dụng ở quy mô luận văn

### Kiến trúc cửa hàng

```
stores/
├── useCameraStore.js      # Camera list, status, config
├── useAlertStore.js       # Active alerts, alert history
├── useEventStore.js       # Event list, filters
├── usePersonStore.js      # Enrolled persons
├── useSocketStore.js      # WebSocket connection state
├── useStatsStore.js       # Dashboard statistics
└── useUIStore.js          # Sidebar state, modals, theme
```
### Mẫu cửa hàng
```javascript
// stores/useAlertStore.js
import { create } from 'zustand';
import { alertAPI } from '../services/api';

const useAlertStore = create((set, get) => ({
  // State
  alerts: [],
  activeCount: 0,
  loading: false,
  error: null,
  filters: {
    status: 'active',
    severity: null,
    camera_id: null,
  },

  // Actions
  fetchAlerts: async () => {
    set({ loading: true, error: null });
    try {
      const { data, pagination } = await alertAPI.list(get().filters);
      set({ alerts: data, loading: false });
    } catch (error) {
      set({ error: error.message, loading: false });
    }
  },

  addAlert: (alert) => {
    set((state) => ({
      alerts: [alert, ...state.alerts],
      activeCount: state.activeCount + 1,
    }));
  },

  acknowledgeAlert: async (alertId) => {
    await alertAPI.acknowledge(alertId);
    set((state) => ({
      alerts: state.alerts.map(a =>
        a.id === alertId ? { ...a, status: 'acknowledged' } : a
      ),
      activeCount: state.activeCount - 1,
    }));
  },

  setFilter: (key, value) => {
    set((state) => ({
      filters: { ...state.filters, [key]: value }
    }));
    get().fetchAlerts();
  },
}));

export default useAlertStore;
```
### Cửa hàng ổ cắm (Tích hợp WebSocket)
```javascript
// stores/useSocketStore.js
import { create } from 'zustand';
import { io } from 'socket.io-client';
import useAlertStore from './useAlertStore';
import useCameraStore from './useCameraStore';

const useSocketStore = create((set, get) => ({
  socket: null,
  connected: false,
  subscribedChannels: [],

  connect: () => {
    const socket = io('ws://localhost:8000', {
      path: '/ws/dashboard',
      transports: ['websocket'],
    });

    socket.on('connect', () => {
      set({ socket, connected: true });
      // Auto-subscribe to essential channels
      socket.emit('subscribe', { channels: ['alerts', 'stats'] });
    });

    socket.on('disconnect', () => {
      set({ connected: false });
    });

    // Route messages to appropriate stores
    socket.on('alert', (data) => {
      useAlertStore.getState().addAlert(data.payload);
    });

    socket.on('camera_status', (data) => {
      useCameraStore.getState().updateStatus(data.payload);
    });

    socket.on('stats', (data) => {
      // Update stats store
    });

    set({ socket });
  },

  subscribeCamera: (cameraId) => {
    const { socket } = get();
    if (socket) {
      socket.emit('subscribe', { channels: [`camera:${cameraId}:frame`] });
    }
  },

  unsubscribeCamera: (cameraId) => {
    const { socket } = get();
    if (socket) {
      socket.emit('unsubscribe', { channels: [`camera:${cameraId}:frame`] });
    }
  },

  disconnect: () => {
    const { socket } = get();
    if (socket) {
      socket.disconnect();
      set({ socket: null, connected: false });
    }
  },
}));

export default useSocketStore;
```
---

## 5. Tích hợp WebSocket

### 5.1 Vòng đời kết nối
```mermaid
sequenceDiagram
    participant React
    participant SocketStore
    participant Server

    React->>SocketStore: connect() on App mount
    SocketStore->>Server: WebSocket handshake
    Server-->>SocketStore: Connected
    SocketStore->>Server: subscribe(["alerts", "stats"])

    Note over React,Server: User navigates to Dashboard
    React->>SocketStore: subscribeCamera(1)
    SocketStore->>Server: subscribe(["camera:1:frame"])
    Server-->>React: Frame data at 15 FPS

    Note over React,Server: User navigates away
    React->>SocketStore: unsubscribeCamera(1)
    SocketStore->>Server: unsubscribe(["camera:1:frame"])

    Note over React,Server: App unmounts
    React->>SocketStore: disconnect()
```
### Chiến lược kết xuất frame 5.2

Đối với chế độ xem trực tiếp camera, các frame sẽ xuất hiện dưới dạng JPEG được mã hóa base64 trên WebSocket:
```javascript
// components/camera/CameraPlayer.jsx
import { useEffect, useRef } from 'react';
import useSocketStore from '../../stores/useSocketStore';

function CameraPlayer({ cameraId }) {
  const imgRef = useRef(null);
  const socket = useSocketStore(state => state.socket);

  useEffect(() => {
    if (!socket) return;

    const channel = `camera:${cameraId}:frame`;

    const handleFrame = (data) => {
      if (imgRef.current) {
        imgRef.current.src = `data:image/jpeg;base64,${data.payload.frame_data}`;
      }
    };

    socket.on(channel, handleFrame);
    useSocketStore.getState().subscribeCamera(cameraId);

    return () => {
      socket.off(channel, handleFrame);
      useSocketStore.getState().unsubscribeCamera(cameraId);
    };
  }, [socket, cameraId]);

  return (
    <div className="relative w-full aspect-video bg-gray-900 rounded-lg overflow-hidden">
      <img
        ref={imgRef}
        alt={`Camera ${cameraId} live feed`}
        className="w-full h-full object-cover"
      />
    </div>
  );
}
```
**Tại sao `<img>` thay vì `<canvas>`?**
- Triển khai đơn giản hơn cho khung JPEG
- Trình duyệt xử lý giải mã hiệu quả
- Canvas chỉ hữu ích nếu chúng tôi cần lớp phủ phía máy khách (mà chúng tôi không có - lớp phủ được vẽ phía máy chủ)

---

## 6. Lớp API Service
```javascript
// services/api.js
import axios from 'axios';

const api = axios.create({
  baseURL: '/api',
  timeout: 10000,
  headers: { 'Content-Type': 'application/json' },
});

// Response interceptor for error handling
api.interceptors.response.use(
  (response) => response.data,
  (error) => {
    const message = error.response?.data?.message || 'An error occurred';
    console.error(`API Error: ${message}`);
    return Promise.reject(new Error(message));
  }
);

export const cameraAPI = {
  list: (params) => api.get('/cameras', { params }),
  get: (id) => api.get(`/cameras/${id}`),
  create: (data) => api.post('/cameras', data),
  update: (id, data) => api.put(`/cameras/${id}`, data),
  delete: (id) => api.delete(`/cameras/${id}`),
  start: (id) => api.post(`/cameras/${id}/start`),
  stop: (id) => api.post(`/cameras/${id}/stop`),
};

export const alertAPI = {
  list: (params) => api.get('/alerts', { params }),
  get: (id) => api.get(`/alerts/${id}`),
  acknowledge: (id, by) => api.patch(`/alerts/${id}/acknowledge`, { acknowledged_by: by }),
  resolve: (id) => api.patch(`/alerts/${id}/resolve`),
  count: () => api.get('/alerts/count'),
};

export const eventAPI = {
  list: (params) => api.get('/events', { params }),
  get: (id) => api.get(`/events/${id}`),
  stats: (params) => api.get('/events/stats', { params }),
};

export const personAPI = {
  list: (params) => api.get('/persons', { params }),
  get: (id) => api.get(`/persons/${id}`),
  create: (formData) => api.post('/persons', formData, {
    headers: { 'Content-Type': 'multipart/form-data' },
  }),
  delete: (id) => api.delete(`/persons/${id}`),
  addFaces: (id, formData) => api.post(`/persons/${id}/faces`, formData, {
    headers: { 'Content-Type': 'multipart/form-data' },
  }),
};

export default api;
```
---

## 7. Định tuyến
```javascript
// App.jsx
import { BrowserRouter, Routes, Route, Navigate } from 'react-router-dom';
import Layout from './components/layout/Layout';
import DashboardPage from './pages/DashboardPage';
import CamerasPage from './pages/CamerasPage';
import AlertsPage from './pages/AlertsPage';
import EventsPage from './pages/EventsPage';
import PersonsPage from './pages/PersonsPage';
import ReplayPage from './pages/ReplayPage';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Layout />}>
          <Route index element={<Navigate to="/dashboard" replace />} />
          <Route path="dashboard" element={<DashboardPage />} />
          <Route path="cameras" element={<CamerasPage />} />
          <Route path="alerts" element={<AlertsPage />} />
          <Route path="events" element={<EventsPage />} />
          <Route path="persons" element={<PersonsPage />} />
          <Route path="replay/:clipId?" element={<ReplayPage />} />
        </Route>
      </Routes>
    </BrowserRouter>
  );
}
```
---

## 8. Tối ưu hóa hiệu suất

### 8.1 Kết xuất frame

| Tối Ưu Hóa | Chiến lược |
|---|---|
| Khung ga | Chỉ hiển thị các camera có thể nhìn thấy (người quan sát giao lộ) |
| Giảm chất lượng | Yêu cầu độ phân giải thấp hơn khi lưới hiển thị hơn 4 camera |
| Tạm dừng vô hình | Dừng đăng ký khung khi không hiển thị thẻ camera |
| Quản lý bộ nhớ | Sử dụng `URL.revokeObjectURL` cho URL blob |

### 8.2 Hiển thị danh sách

| Tối Ưu Hóa | Chiến lược |
|---|---|
| Ảo hóa | Sử dụng `react-window` cho danh sách event/alert dài |
| Phân trang | Phân trang phía máy chủ, không bao giờ tải tất cả bản ghi |
| Tìm kiếm bị trả lại | Gỡ bỏ đầu vào tìm kiếm sau 300 mili giây |
| Ghi nhớ | `React.memo()` cho các thành phần mục danh sách thuần túy |

### 8.3 Cập nhật trạng thái

| Tối Ưu Hóa | Chiến lược |
|---|---|
| Đăng ký có chọn lọc | Bộ chọn Zustand để ngăn việc hiển thị lại không cần thiết |
| Cập nhật hàng loạt | Nhóm WebSocket cập nhật trong `requestAnimationFrame` |
| Trạng thái bất biến | Zustand xử lý việc này một cách tự nhiên |

---

## 9. Hệ thống thiết kế giao diện người dùng

### Bảng màu 9.1 (Chủ đề tối)

```css
:root {
  --bg-primary: #0f172a;      /* Slate 900 */
  --bg-secondary: #1e293b;    /* Slate 800 */
  --bg-card: #334155;          /* Slate 700 */
  --text-primary: #f1f5f9;    /* Slate 100 */
  --text-secondary: #94a3b8;  /* Slate 400 */
  --accent-blue: #3b82f6;     /* Blue 500 */
  --accent-green: #22c55e;    /* Green 500 */
  --alert-low: #3b82f6;       /* Blue */
  --alert-medium: #eab308;    /* Yellow */
  --alert-high: #f97316;      /* Orange */
  --alert-critical: #ef4444;  /* Red */
}
```
### 9.2 Nguyên tắc thiết kế thành phần

1. **Khoảng cách nhất quán**: Sử dụng thang giãn cách Tailwind (p-4, m-2, khoảng cách-4)
2. **Các góc được bo tròn**: `rounded-lg` cho thẻ, `rounded-full` cho huy hiệu
3. **Đường viền tinh tế**: `border border-slate-700` để tách thẻ
4. **Trạng thái di chuột**: Tất cả các phần tử tương tác đều có chuyển tiếp di chuột
5. **Bộ xương đang tải**: Hoạt ảnh xung cho trạng thái tải
6. **Thông báo nâng cốc**: Dành cho cửa sổ bật lên alert và phản hồi hành động
