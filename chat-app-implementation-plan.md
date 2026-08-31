# Chat App Implementation Plan — Laravel Reverb + Next.js (Separate Repos)

## Architecture overview

```
┌─────────────────────┐        WebSocket (wss)        ┌──────────────────────┐
│   Next.js Frontend   │ ◄────────────────────────────► │  Laravel Reverb       │
│   (Laravel Echo +    │                                 │  (WebSocket server)  │
│    pusher-js client) │        HTTP (auth, API)         │                       │
│                       │ ────────────────────────────►  ├──────────────────────┤
└─────────────────────┘                                 │  Laravel Backend API  │
                                                          │  (Sanctum, MySQL,     │
                                                          │   Broadcasting)       │
                                                          └──────────────────────┘
```

- **Laravel Reverb** = your own self-hosted WebSocket server (replaces Pusher). Runs as a separate process from your normal `php artisan serve` / queue workers.
- **Laravel Echo** (client-side, in Next.js) = subscribes to channels and listens for events broadcast by Reverb.
- **Sanctum** = authenticates the private/presence channel handshake so only authorized users can join a conversation's channel.

---

## Phase 1 — Backend setup (Laravel repo)

### 1.1 Install Reverb
```bash
composer require laravel/reverb
php artisan reverb:install
```
This publishes `config/reverb.php`, adds `BROADCAST_CONNECTION=reverb` to `.env`, and adds Reverb env vars:
```
REVERB_APP_ID=
REVERB_APP_KEY=
REVERB_APP_SECRET=
REVERB_HOST="0.0.0.0"
REVERB_PORT=8080
REVERB_SCHEME=http
```

### 1.2 Configure broadcasting
In `config/broadcasting.php`, confirm the `reverb` driver block is set. In `.env`:
```
BROADCAST_CONNECTION=reverb
```

### 1.3 Database schema
Minimum tables:
- `conversations` (id, type: direct/group, created_at)
- `conversation_participants` (conversation_id, user_id)
- `messages` (id, conversation_id, sender_id, body, created_at, read_at)

### 1.4 Create the broadcast event
```bash
php artisan make:event MessageSent
```
```php
class MessageSent implements ShouldBroadcast
{
    public function __construct(public Message $message) {}

    public function broadcastOn(): array
    {
        return [new PrivateChannel('conversation.' . $this->message->conversation_id)];
    }

    public function broadcastAs(): string
    {
        return 'message.sent';
    }

    public function broadcastWith(): array
    {
        return [
            'id' => $this->message->id,
            'body' => $this->message->body,
            'sender_id' => $this->message->sender_id,
            'created_at' => $this->message->created_at,
        ];
    }
}
```

### 1.5 Define channel authorization
In `routes/channels.php`:
```php
Broadcast::channel('conversation.{conversationId}', function ($user, $conversationId) {
    return $user->conversations()->where('conversations.id', $conversationId)->exists();
});
```
This is the critical security step — it ensures a user can only listen to conversations they're actually a participant in.

### 1.6 Message send endpoint
```php
Route::middleware('auth:sanctum')->post('/conversations/{conversation}/messages', function (Request $request, Conversation $conversation) {
    $message = $conversation->messages()->create([
        'sender_id' => $request->user()->id,
        'body' => $request->validate(['body' => 'required|string'])['body'],
    ]);

    broadcast(new MessageSent($message))->toOthers();

    return $message;
});
```
`->toOthers()` prevents the sender's own browser from receiving a duplicate echo of the message it just sent (since it already renders it optimistically on submit).

### 1.7 CORS + Sanctum config for a separate frontend domain
Since the frontend is a separate Next.js app/domain, in `.env`:
```
SANCTUM_STATEFUL_DOMAINS=localhost:3000,your-frontend-domain.com
SESSION_DOMAIN=.yourdomain.com
FRONTEND_URL=https://your-frontend-domain.com
```
In `config/cors.php`:
```php
'supports_credentials' => true,
'allowed_origins' => [env('FRONTEND_URL')],
```

### 1.8 Run Reverb
```bash
php artisan reverb:start
```
In production, run this under Supervisor (or similar) as a long-lived process, separate from your normal web server and queue workers.

---

## Phase 2 — Frontend setup (Next.js repo)

### 2.1 Install client libraries
```bash
npm install laravel-echo pusher-js
```

### 2.2 Configure Echo (create `lib/echo.ts`)
```ts
import Echo from 'laravel-echo';
import Pusher from 'pusher-js';

declare global {
  interface Window {
    Pusher: typeof Pusher;
  }
}

if (typeof window !== 'undefined') {
  window.Pusher = Pusher;
}

export const echo = new Echo({
  broadcaster: 'reverb',
  key: process.env.NEXT_PUBLIC_REVERB_APP_KEY,
  wsHost: process.env.NEXT_PUBLIC_REVERB_HOST,
  wsPort: process.env.NEXT_PUBLIC_REVERB_PORT,
  wssPort: process.env.NEXT_PUBLIC_REVERB_PORT,
  forceTLS: process.env.NEXT_PUBLIC_REVERB_SCHEME === 'https',
  enabledTransports: ['ws', 'wss'],
  authEndpoint: `${process.env.NEXT_PUBLIC_API_URL}/broadcasting/auth`,
  auth: {
    headers: {
      Accept: 'application/json',
    },
  },
});
```

### 2.3 Handle cross-domain Sanctum auth for the channel handshake
Because the frontend and backend are separate repos/domains, Echo's private-channel auth request must carry the Sanctum session cookie. Two approaches:

**Option A — Cookie-based (SPA-style, recommended if same top-level domain or you can share cookies)**
- Frontend must first hit `GET /sanctum/csrf-cookie` on the Laravel backend before login.
- All requests (including the Echo auth request) must use `withCredentials: true` / `credentials: 'include'`.
- Requires `SESSION_DOMAIN` on Laravel to be a shared parent domain (e.g. `.yourdomain.com`).

**Option B — Token-based (recommended if fully separate domains, e.g. Vercel + separate API host)**
- Use Sanctum API tokens instead of cookies.
- Pass the token as a Bearer header on the Echo auth request:
```ts
auth: {
  headers: {
    Authorization: `Bearer ${token}`,
  },
},
```
- Simpler to reason about across unrelated domains; no `SESSION_DOMAIN`/cookie-sharing gymnastics needed.

### 2.4 Subscribe to a conversation channel (React component)
```tsx
'use client';
import { useEffect, useState } from 'react';
import { echo } from '@/lib/echo';

export function ChatWindow({ conversationId }: { conversationId: number }) {
  const [messages, setMessages] = useState<Message[]>([]);

  useEffect(() => {
    const channel = echo.private(`conversation.${conversationId}`);

    channel.listen('.message.sent', (event: Message) => {
      setMessages((prev) => [...prev, event]);
    });

    return () => {
      echo.leave(`conversation.${conversationId}`);
    };
  }, [conversationId]);

  return (
    <div>
      {messages.map((m) => (
        <div key={m.id}>{m.body}</div>
      ))}
    </div>
  );
}
```
Note the leading dot in `.message.sent` — required because `broadcastAs()` returns a custom name without the App namespace prefix.

### 2.5 Sending a message (optimistic UI + API call)
```ts
async function sendMessage(conversationId: number, body: string) {
  const res = await fetch(`${API_URL}/conversations/${conversationId}/messages`, {
    method: 'POST',
    credentials: 'include', // or Authorization header if token-based
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ body }),
  });
  return res.json();
}
```
Render the sent message immediately in local state (optimistic), then rely on `.toOthers()` server-side so you don't get a duplicate from the broadcast.

---

## Phase 3 — Presence & extras (optional but valuable)

| Feature | How |
|---|---|
| Online/typing indicators | Use a `PresenceChannel` instead of `PrivateChannel`; Echo exposes `.here()`, `.joining()`, `.leaving()` |
| Read receipts | Separate `MessageRead` event broadcast on the same channel when a user views a message |
| Unread counts | Track `read_at` in DB; recalculate on channel join or via a lightweight polling fallback |
| Message persistence on reconnect | On mount, fetch last N messages via REST before subscribing to the live channel, so refresh doesn't lose history |

---

## Phase 4 — Deployment checklist

- [ ] Reverb runs as its own long-lived process (Supervisor/systemd), not inside PHP-FPM request lifecycle
- [ ] Reverb port (default 8080) is exposed and proxied through your load balancer/Nginx with WebSocket upgrade headers (`Upgrade`, `Connection`)
- [ ] TLS termination for `wss://` in production (reverse proxy handles this; Reverb itself can stay on plain `ws` internally)
- [ ] `SANCTUM_STATEFUL_DOMAINS` / CORS updated with production frontend domain
- [ ] Horizontal scaling: if running multiple Reverb instances, use Redis as the broadcast driver's backing store so events reach all instances
- [ ] Rate-limit the message POST endpoint to prevent spam/flood

---

## Suggested build order

1. Backend: migrations, models, `MessageSent` event, channel auth rule
2. Backend: test broadcasting locally with `reverb:start` + Laravel Tinker firing a manual broadcast
3. Frontend: Echo config + hardcoded test channel subscription, confirm events arrive in browser console
4. Frontend: wire up real UI (message list, input, send handler)
5. Add presence/typing indicators
6. Add read receipts
7. Production hardening (Supervisor, Nginx WebSocket proxy, Redis scaling)
