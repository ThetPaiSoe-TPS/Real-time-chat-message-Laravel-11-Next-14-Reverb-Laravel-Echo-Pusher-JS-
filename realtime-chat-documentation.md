# Realtime Chat Application Documentation

## Project Overview

A modern realtime chat application built with Laravel 11 (backend), Next.js 14 (frontend), and Laravel Reverb for WebSocket communication.

## Tech Stack

### Backend

- **Laravel 11**: PHP web framework
- **Laravel Reverb**: WebSocket server for realtime communication
- **Laravel Sanctum**: API authentication
- **MySQL**: Database for storing messages and users
- **Redis**: Queue system (optional but recommended)

### Frontend

- **Next.js 14**: React framework with App Router
- **TypeScript**: Static typing
- **Tailwind CSS**: Utility-first CSS framework
- **Laravel Echo**: Client-side WebSocket library
- **Pusher JS**: Underlying WebSocket library used by Echo

## Project Structure

```
realtime-chat/
├── backend/                # Laravel API
│   ├── app/
│   │   ├── Events/
│   │   │   └── MessageSent.php     # Event fired when message is sent
│   │   ├── Http/
│   │   │   └── Controllers/
│   │   │       └── MessageController.php    # API endpoints
│   │   ├── Models/
│   │   │   ├── Message.php         # Message model
│   │   │   └── User.php            # User model
│   │   └── Providers/
│   ├── config/
│   │   ├── broadcasting.php        # Broadcasting configuration
│   │   ├── queue.php               # Queue configuration
│   │   └── reverb.php              # Reverb configuration
│   ├── database/
│   │   ├── migrations/
│   │   └── seeders/
│   ├── routes/
│   │   ├── api.php                 # API routes
│   │   └── channels.php            # Broadcast channel definitions
│   └── .env                        # Environment variables
└── frontend/               # Next.js application
    ├── app/
    │   ├── page.tsx                # Main chat page
    │   └── layout.tsx              # Root layout
    ├── components/
    │   ├── ChatRoom.tsx            # Main chat room component
    │   ├── MessageList.tsx         # Message list component
    │   └── MessageInput.tsx        # Message input component
    ├── hooks/
    │   └── useChat.ts              # Custom hook for chat functionality
    ├── lib/
    │   ├── api.ts                  # API integration
    │   └── echo.ts                 # Laravel Echo configuration
    └── types/
        └── index.ts                # TypeScript definitions
```

## Communication Flow

### 1. User Sends Message

When a user sends a message from the frontend:

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend (Next.js)
    participant B as Backend (Laravel)
    participant Q as Queue
    participant R as Reverb (WebSocket)
    participant O as Other Users

    U->>F: Type and send message
    F->>B: POST /api/messages (with content)
    B->>B: Create Message record in database
    B->>Q: Dispatch MessageSent event
    Q->>B: Process event (queue worker)
    B->>R: Broadcast message.sent event on chat channel
    R->>O: Send event to all connected users
```

### 2. Real-time Message Reception

When a message is received in real-time:

```mermaid
sequenceDiagram
    participant R as Reverb (WebSocket)
    participant F as Frontend (Next.js)
    participant U as User

    R->>F: Receive message.sent event
    F->>F: Parse and validate event data
    F->>U: Display new message in chat interface
```

## Key Features

### Authentication

- **Register**: New users can create an account with email, name, and password
- **Login**: Existing users can log in with email and password
- **Token-based authentication**: Uses Laravel Sanctum for API authentication

### Chat Functionality

- **Send messages**: Users can send text messages
- **Real-time updates**: Messages appear in all connected users' chat interfaces instantly
- **Message list**: Displays all messages with user information and timestamps
- **User information**: Shows current user's name and email

## Installation and Setup

### Prerequisites

- PHP >= 8.2
- Node.js >= 18
- MySQL or PostgreSQL
- Redis (optional but recommended for queues)

### Backend Setup

```bash
# Navigate to backend directory
cd backend

# Install dependencies
composer install

# Create and configure .env file
cp .env.example .env
# Update database and Reverb credentials

# Generate application key
php artisan key:generate

# Run database migrations
php artisan migrate

# Install Reverb dependencies
composer require laravel/reverb

# Run queue worker (in a separate terminal)
php artisan queue:work

# Run Reverb server (in a separate terminal)
php artisan reverb:start

# Serve the application
php artisan serve --port=8001
```

### Frontend Setup

```bash
# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Create and configure .env file
cp .env.example .env
# Update API and WebSocket URLs

# Build the application
npm run build

# Serve the application
npm run dev -- -p 3001
```

## API Endpoints

### Authentication

#### Register

```http
POST /api/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

#### Login

```http
POST /api/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "password123"
}
```

#### Get Current User

```http
GET /api/user
Authorization: Bearer <token>
```

### Messages

#### Get All Messages

```http
GET /api/messages
Authorization: Bearer <token>
```

#### Send Message

```http
POST /api/messages
Content-Type: application/json
Authorization: Bearer <token>

{
  "content": "Hello, world!"
}
```

#### Delete Message

```http
DELETE /api/messages/{id}
Authorization: Bearer <token>
```

## Configuration

### Broadcasting Configuration (backend/config/broadcasting.php)

```php
return [
    'default' => env('BROADCAST_CONNECTION', 'reverb'),

    'connections' => [
        'reverb' => [
            'driver' => 'reverb',
            'key' => env('REVERB_APP_KEY'),
            'secret' => env('REVERB_APP_SECRET'),
            'app_id' => env('REVERB_APP_ID'),
            'options' => [
                'host' => env('REVERB_HOST'),
                'port' => env('REVERB_PORT'),
                'scheme' => env('REVERB_SCHEME'),
                'useTLS' => env('REVERB_SCHEME') === 'https',
            ],
        ],
    ],
];
```

### Environment Variables (backend/.env)

```env
BROADCAST_CONNECTION=reverb

REVERB_APP_ID=chat-app
REVERB_APP_KEY=chat-key
REVERB_APP_SECRET=chat-secret
REVERB_HOST=localhost
REVERB_PORT=8080
REVERB_SCHEME=http

QUEUE_CONNECTION=database
```

## Frontend Configuration (frontend/lib/echo.ts)

```typescript
import Echo from "laravel-echo";
import Pusher from "pusher-js";

let echo: Echo<any> | null = null;

if (typeof window !== "undefined") {
  (window as any).Pusher = Pusher;
  echo = new Echo({
    broadcaster: "reverb",
    key: "chat-key",
    wsHost: "localhost",
    wsPort: 8080,
    forceTLS: false,
    disableStats: true,
    enabledTransports: ["ws", "wss"],
  });
}

export default echo;
```

## Development Tips

### Debugging WebSocket Connection

1. Check browser console for errors
2. Verify Reverb server is running on port 8080
3. Check if queue worker is running
4. Verify frontend configuration matches backend

### Performance Optimization

1. Use Redis for queue instead of database
2. Implement message pagination for large chat histories
3. Add message caching for frequent users
4. Optimize database queries with eager loading

## Troubleshooting

### Common Issues

1. **Messages not receiving in real-time**: Check queue worker and Reverb server status
2. **Authentication errors**: Verify token is valid and user is authenticated
3. **WebSocket connection errors**: Check Reverb server logs and frontend console
4. **Message duplication**: Ensure only one instance of Laravel Echo is initialized

### Logs

- **Laravel logs**: `/backend/storage/logs/laravel.log`
- **Reverb logs**: Check terminal where Reverb is running
- **Browser logs**: Open dev tools in browser

## License

MIT License - feel free to use this project for learning or commercial purposes.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
