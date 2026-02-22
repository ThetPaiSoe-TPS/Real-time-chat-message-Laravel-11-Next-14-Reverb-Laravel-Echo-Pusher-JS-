# Real-Time Chat Application Architecture

## Overview

A simple real-time chat application built with Next.js (frontend) and Laravel (backend), featuring live message delivery using WebSocket technology.

## System Architecture

```mermaid
flowchart TD
    subgraph Frontend [Next.js Frontend]
        A[Chat Interface]
        B[Message Input]
        C[WebSocket Client]
        D[State Management]
        E[User Presence]
    end

    subgraph Backend [Laravel Backend]
        F[API Routes]
        G[WebSocket Server]
        H[Message Controller]
        I[Message Model]
        J[User Model]
        K[Database]
        L[Event Broadcasting]
    end

    A <--> B
    A <--> D
    A <--> C
    B <--> C
    C <--> G
    G <--> L
    L <--> H
    H <--> K
    I <--> K
    J <--> K
    F <--> H
```

## Technology Stack

### Frontend (Next.js)

- **Framework**: Next.js 16 with App Router
- **UI Component**: React components with Tailwind CSS
- **WebSocket Client**: Laravel Echo or Pusher JS
- **State Management**: React Context API or Zustand
- **HTTP Client**: Axios or Fetch API
- **Real-Time Communication**: WebSocket (via Pusher or Soketi)

### Backend (Laravel)

- **Framework**: Laravel 12
- **WebSocket Server**: Soketi (open-source Pusher alternative) or Pusher
- **Database**: MySQL or SQLite
- **Authentication**: Laravel Sanctum or Passport
- **Broadcasting**: Laravel Echo Server or Soketi
- **Events & Listeners**: Laravel Events system

## Communication Flow

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant B as Backend
    participant W as WebSocket
    participant D as Database

    U->>F: Types message
    F->>B: Sends HTTP POST /api/messages
    B->>D: Saves message
    B->>W: Broadcasts MessageSent event
    W->>F: Pushes to all connected clients
    F->>U: Displays message in real-time
```

## Project Structure

```
/realtime-next-laravel
├── backend/                 # Laravel API & WebSocket server
│   ├── app/
│   │   ├── Http/Controllers/
│   │   │   └── MessageController.php
│   │   ├── Events/
│   │   │   └── MessageSent.php
│   │   ├── Models/
│   │   │   ├── Message.php
│   │   │   └── User.php
│   │   └── Policies/
│   ├── bootstrap/
│   ├── config/
│   ├── database/
│   │   ├── migrations/
│   │   └── seeders/
│   ├── public/
│   ├── resources/
│   ├── routes/
│   │   ├── api.php
│   │   └── channels.php
│   └── ... Laravel files
└── frontend/               # Next.js frontend
    ├── app/
    │   ├── chat/
    │   │   └── page.tsx
    │   ├── api/
    │   ├── globals.css
    │   └── layout.tsx
    ├── components/
    │   ├── ChatRoom.tsx
    │   ├── MessageInput.tsx
    │   └── MessageList.tsx
    ├── hooks/
    │   └── useChat.ts
    ├── lib/
    │   ├── api.ts
    │   └── echo.ts
    ├── types/
    │   └── index.ts
    └── ... Next.js files
```

## API Endpoints

### Messages

- `GET /api/messages` - Get all messages
- `POST /api/messages` - Send a new message
- `DELETE /api/messages/{id}` - Delete a message

### Authentication

- `POST /api/login` - User login
- `POST /api/register` - User registration
- `GET /api/user` - Get current user

## WebSocket Channels

### Public Channel

- `chat` - Broadcasts all incoming messages to all connected users

### Presence Channel (Optional)

- `presence-chat` - Tracks online users and their presence

## Database Structure

### users Table

```sql
id (primary)
name (string)
email (string, unique)
password (string)
created_at (timestamp)
updated_at (timestamp)
```

### messages Table

```sql
id (primary)
user_id (foreign key)
content (text)
created_at (timestamp)
updated_at (timestamp)
```

## Real-Time Features

1. **Instant Message Delivery** - Messages appear immediately for all users
2. **Online User Status** - Shows who's currently online
3. **Typing Indicators** - Shows when someone is typing (optional)
4. **Message Timestamps** - Display when messages were sent

## Deployment Architecture

### Development

- Frontend: `localhost:3000` (Next.js dev server)
- Backend: `localhost:8000` (Laravel Artisan serve)
- WebSocket: `localhost:6001` (Soketi server)
- Database: Local MySQL/SQLite

### Production

- Frontend: Vercel or Netlify
- Backend: Laravel Forge or VPS
- WebSocket: Soketi or Pusher
- Database: Managed MySQL (AWS RDS, DigitalOcean)
