# FRONTEND ARCHITECTURE

## 1. Technology Stack

| Technology | Version | Purpose |
|---|---|---|
| React | 18+ | UI framework |
| Vite | 5+ | Build tool and dev server |
| Tailwind CSS | 3+ | Utility-first CSS framework |
| Zustand | 4+ | Lightweight state management |
| Socket.IO Client | 4+ | WebSocket communication |
| React Router | 6+ | Client-side routing |
| Recharts | 2+ | Charts and analytics |
| Lucide React | — | Icon library |
| Axios | 1+ | HTTP client |

---

## 2. Component Hierarchy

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

## 3. Page Structure

### 3.1 Dashboard Page (Main)

The primary view. Shows live camera feeds, active alerts, and system statistics.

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

### 3.2 Cameras Page

Manage camera sources. Add, edit, delete, start/stop cameras.

### 3.3 Alerts Page

Full alert history with filtering, sorting, acknowledge/resolve actions.

### 3.4 Events Page

Searchable event log. Filter by type, severity, camera, date range.

### 3.5 Persons Page

Face enrollment management. Add/remove known persons, view detection history.

### 3.6 Replay Page

Evidence viewer. Play back clips associated with alerts.

---

## 4. State Management (Zustand)

### Why Zustand over Redux?

- Minimal boilerplate (no actions, reducers, dispatch)
- Built-in support for subscriptions (no Provider needed)
- Easy integration with async operations
- Sufficient for thesis-scale application

### Store Architecture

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

### Store Patterns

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

### Socket Store (WebSocket Integration)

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

## 5. WebSocket Integration

### 5.1 Connection Lifecycle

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

### 5.2 Frame Rendering Strategy

For camera live view, frames arrive as base64-encoded JPEGs over WebSocket:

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

**Why `<img>` over `<canvas>`?**
- Simpler implementation for JPEG frames
- Browser handles decoding efficiently
- Canvas useful only if we need client-side overlays (which we don't — overlays are drawn server-side)

---

## 6. API Service Layer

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

## 7. Routing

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

## 8. Performance Optimization

### 8.1 Frame Rendering

| Optimization | Strategy |
|---|---|
| Throttle frames | Only render visible cameras (intersection observer) |
| Reduce quality | Request lower resolution when grid shows 4+ cameras |
| Pause invisible | Stop frame subscription when camera card not visible |
| Memory management | Use `URL.revokeObjectURL` for blob URLs |

### 8.2 List Rendering

| Optimization | Strategy |
|---|---|
| Virtualization | Use `react-window` for long event/alert lists |
| Pagination | Server-side pagination, never load all records |
| Debounced search | Debounce search input by 300ms |
| Memoization | `React.memo()` for pure list item components |

### 8.3 State Updates

| Optimization | Strategy |
|---|---|
| Selective subscription | Zustand selectors to prevent unnecessary re-renders |
| Batch updates | Group WebSocket updates in `requestAnimationFrame` |
| Immutable state | Zustand handles this natively |

---

## 9. UI Design System

### 9.1 Color Palette (Dark Theme)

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

### 9.2 Component Design Principles

1. **Consistent spacing**: Use Tailwind spacing scale (p-4, m-2, gap-4)
2. **Rounded corners**: `rounded-lg` for cards, `rounded-full` for badges
3. **Subtle borders**: `border border-slate-700` for card separation
4. **Hover states**: All interactive elements have hover transitions
5. **Loading skeletons**: Pulse animation for loading states
6. **Toast notifications**: For alert popups and action feedback
