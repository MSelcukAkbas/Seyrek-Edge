# 🏗️ Architecture Deep-Dive (Seyrek-Edge)

Seyrek-Edge is built on a serverless, edge-computing paradigm, prioritizing low latency and global availability. This document outlines the technical architecture of the system.

## 🌉 System Overview

The ecosystem consists of three main components: **Backend API**, **Mobile PWA**, and **Admin Dashboard**. All components are hosted on Cloudflare's global network.

```mermaid
graph LR
    subgraph Clients ["Client Layer"]
        User_App["📱 Mobile PWA <br/> (Expo / React Native)"]
        Admin_Panel["🖥️ Admin Dashboard <br/> (Vite / React)"]
    end

    subgraph Edge ["Edge Services (Cloudflare)"]
        Router["🌐 Workers Router <br/> (SPA Fallback / Assets)"]
        API_Gate["⚙️ Hono API <br/> (Edge Runtime)"]
    end

    subgraph Data ["Data & Storage"]
        D1[("🗄️ D1 Database <br/> (SQLite)")]
        R2[("📦 R2 Storage <br/> (Media/Assets)")]
        KV[("⚡ Workers KV <br/> (Sessions/Config)")]
    end

    %% Relationships
    User_App -->|HTTPS / SPA| Router
    Admin_Panel -->|HTTPS| API_Gate
    Router -->|Fetch API| API_Gate
    API_Gate -->|SQL Queries| D1
    API_Gate -->|Manage Assets| R2
    API_Gate -->|Cache/Config| KV

    %% Styling
    classDef client fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef edge fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef data fill:#f1f8e9,stroke:#33691e,stroke-width:2px

    class User_App,Admin_Panel client
    class Router,API_Gate edge
    class D1,R2,KV data
```

## 🛠️ Component Breakdown

### 1. Backend API (Hono + D1)
- **Core**: The backend is a standard Hono application running on Cloudflare Workers.
- **ORM**: Prisma provides type-safe access to the Cloudflare D1 (SQLite) database.
- **Scheduled Tasks**: Cloudflare Cron Triggers are used for automated notification delivery and system maintenance.
- **Service Bindings**: Connects internal services (like the Admin Dashboard) directly to the API without exposing them to the public internet where not needed.

### 2. Mobile PWA (Expo Web)
- **Framework**: Built with React Native for Web (Expo SDK 52).
- **Edge Routing**: A custom `worker.ts` handles SPA routing at the edge, ensuring clean URLs and efficient asset delivery via Cloudflare Workers Assets.
- **Service Worker**: Implements a robust caching strategy (`CacheFirst` for static assets, `NetworkFirst` for API) ensuring offline functionality and push notification handling.

### 3. Admin Dashboard (Vite + React)
- **Visualization**: React and Recharts are used for data visualization and system analytics.
- **Management**: A centralized UI for CRUD operations on notification templates, scheduling broadcasts, and monitoring user engagement.

## 🔄 Web Push & Notification Flow

The notification system uses the VAPID protocol for secure, signed web push deliveries.

```mermaid
sequenceDiagram
    participant User as Mobile/Web User
    participant SW as Service Worker
    participant API as Backend Worker (API)
    participant DB as D1 Database
    participant Admin as Admin Panel

    User->>SW: Register & Subscribe
    SW-->>User: PushSubscription Object
    User->>API: POST /web-subscribe
    API->>DB: Save Subscription (Keys & Endpoint)
    
    rect rgb(240, 240, 240)
        Note over Admin, DB: Notification Broadcast
        Admin->>API: POST /broadcast
        API->>DB: Fetch All Subscriptions
        API->>API: Sign Payloads (VAPID)
        API->>User: Web Push Payload (Browser Notification)
    end
```

## 🔐 Security & Infrastructure
- **VAPID Keys**: Used to sign and authenticate web push notifications.
- **Environment Management**: Configuration is managed via Cloudflare Secrets and `.env` files.
- **Edge Delivery**: All assets are minified and served from the nearest Cloudflare data center.
