# WhatsApp-Scale Messaging System

End-to-end encrypted messaging with offline delivery, group chats, and media sharing at billions-of-messages scale.

## Architecture

```mermaid
graph TD
    N0["Mobile Client"]
    N1("Connection Gateway")
    N2("Message Router")
    N3{{"Presence Service"}}
    N4[["Offline Queue"]]
    N5("Group Service")
    N6("Media Service")
    N7[("Message Store")]
    N8[("Media Storage")]
    N0 -->|"TCP/WSS"| N1
    N1 -->|"Route msg"| N2
    N2 -->|"Check online"| N3
    N2 -->|"Deliver"| N1
    N2 -->|"Queue offline"| N4
    N2 -->|"Fan-out"| N5
    N0 -->|"Upload"| N6
    N6 -->|"Store"| N8
    N1 -->|"Persist"| N7

    %% Generated with codelit.io
```

| Component | Type | Description |
|-----------|------|-------------|
| Mobile Client | frontend | Native app with E2E encryption, offline queue, and local SQLite cache. |
| Connection Gateway | backend | Maintains millions of persistent TCP/WebSocket connections with heartbeat. |
| Message Router | service | Routes messages to recipient's gateway server using presence lookup. |
| Presence Service | cache | Tracks online/offline status and last-seen timestamps. Redis cluster. |
| Offline Queue | queue | Stores undelivered messages until recipient reconnects. TTL-based expiry. |
| Group Service | service | Fan-out for group messages, membership management, admin controls. |
| Media Service | service | Image/video/audio upload, thumbnail generation, and encrypted storage. |
| Message Store | database | Cassandra cluster for message persistence with per-user partitioning. |
| Media Storage | database | Encrypted blob storage for media files with CDN distribution. |

## Connections

- **Mobile Client** -> **Connection Gateway** - TCP/WSS
- **Connection Gateway** -> **Message Router** - Route msg
- **Message Router** -> **Presence Service** - Check online
- **Message Router** -> **Connection Gateway** - Deliver
- **Message Router** -> **Offline Queue** - Queue offline
- **Message Router** -> **Group Service** - Fan-out
- **Mobile Client** -> **Media Service** - Upload
- **Media Service** -> **Media Storage** - Store
- **Connection Gateway** -> **Message Store** - Persist

## Getting Started

```bash
git clone <repo-url>
cd whatsapp-scale-messaging-system
docker-compose up -d
```

## Environment Variables

Copy `.env.example` to `.env` and fill in your values.

---
*Generated with [Codelit.io](https://codelit.io)*
