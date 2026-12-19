# Amoiq Chat Widget

Public-facing chat widget for customer websites.

## Installation

Customers install with one script:

```html
<script>
  window.ChatWidgetConfig = {
    publishableKey: "site_public_xxx",
    position: "bottom-right"
  };
</script>
<script src="https://webchat.amoiq.com/widget.v1.0.0.js" async></script>
```

## Development

```bash
npm install
npm run dev
```

The widget will be available at `http://localhost:3000`. Test the embed page at `http://localhost:3000/embed?tenantId=test`.

## Environment Variables

Create a `.env.local` file:

```env
NEXT_PUBLIC_GATEWAY_URL=https://api-gateway.amoiq.com
```

**Important:**
- **`NEXT_PUBLIC_GATEWAY_URL`** (Required): Gateway URL - all connections (HTTP and WebSocket) go through gateway
- **No API key variable.** The widget no longer reads `NEXT_PUBLIC_GATEWAY_API_KEY` / `NEXT_PUBLIC_API_KEY`: a `NEXT_PUBLIC_*` value is built into the public bundle. Each embed passes its own site's publishable key (`ChatWidgetConfig.publishableKey` or the `publishableKey` URL parameter); on `/test`, paste it into the form.
  - Publishable keys are bootstrap credentials checked against the site's domain, not secrets
  - Gateway resolves tenant/integration from `X-Website-Domain` / `X-Website-Origin`
  - Runtime HTTP and Socket.IO should use the short-lived widget JWTs returned by `/webchat/session` and `/webchat/init`
- **Deprecated variables:**
  - `NEXT_PUBLIC_API_URL` - Use `NEXT_PUBLIC_GATEWAY_URL` instead
  - `NEXT_PUBLIC_WS_URL` - Use `NEXT_PUBLIC_GATEWAY_URL` instead (gateway handles WebSocket)
  - `NEXT_PUBLIC_WEBSOCKET_URL` - Use `NEXT_PUBLIC_GATEWAY_URL` instead

## Deployment

Deployed to Vercel at `webchat.amoiq.com`.

### Vercel Configuration

- Project name: `amoiq-chat-widget`
- Domain: `webchat.amoiq.com`
- Framework: Next.js
- Build command: `npm run build`
- Output directory: `.next`

The `vercel.json` file configures caching headers automatically.

## Features

- ✅ **Production-ready session management** - Tracks users across tabs and browser restarts
- ✅ **Browser fingerprinting** - Identifies same user across devices
- ✅ **Anonymous & logged-in users** - Single endpoint handles both user types
- ✅ **Conversation history** - Automatically loads previous conversations
- ✅ **Real-time messaging** - Socket.IO with short-lived JWT authentication
- ✅ **Retry logic** - Automatic retries with exponential backoff
- ✅ **Error handling** - Graceful degradation and user feedback

## Architecture

- **widget.v1.0.0.js**: Static loader script (CDN cached forever)
  - Injects iframe pointing to `/embed`
  - Handles floating bubble UI
  - Reads `window.ChatWidgetConfig`
  - No React, pure vanilla JS

- **/embed**: React chat UI (no cache, runs in iframe)
  - Full chat interface
  - Connects to backend API + WebSocket via Gateway
  - Session management (localStorage, fingerprinting)
  - Conversation history loading
  - Domain-scoped via gateway lookup; `tenantId` is optional
  - `force-dynamic` rendering

- **lib/session.ts**: Session management utility
  - Generates and persists sessionId (localStorage)
  - Browser fingerprinting for user identification
  - Session expiration (24 hours)
  - Cross-tab session sharing

- **lib/ws-native.ts**: Native WebSocket client (Gateway plan)
  - Implements JWT token authentication
  - Calls `/webchat/init` to initialize conversation and get JWT token
  - Connects to Gateway WebSocket endpoint with JWT token
  - Uses Redis pub/sub for real-time message delivery
  - Replaces Socket.io with native WebSocket

## Project Structure

```
amoiq-chat-widget/
├── app/
│   ├── embed/
│   │   ├── page.tsx          # Chat UI component
│   │   └── styles.module.css # Chat styles
│   ├── layout.tsx             # Root layout
│   ├── page.tsx               # Home page
│   └── globals.css            # Global styles
├── lib/
│   ├── api.ts                 # Backend API client (with session management)
│   ├── ws.ts                  # WebSocket client (with session management)
│   ├── session.ts             # Session management utility
│   └── tenant.ts              # Tenant resolution
├── public/
│   └── widget.v1.0.0.js       # Widget loader script
├── next.config.js             # Next.js config with caching
└── vercel.json                # Vercel deployment config
```

## Documentation

Complete documentation is available in the [`docs/`](./docs/) folder:

- **[Getting Started](./docs/01-getting-started.md)** - Quick installation and setup
- **[Backend Setup](./docs/02-backend-setup.md)** - Backend services setup guide
- **[Session Management](./docs/03-session-management.md)** - Session handling and user identification
- **[Admin Integration](./docs/04-admin-integration.md)** - Admin online users integration
- **[Embedding Guide](./docs/05-embedding.md)** - How to embed the widget
- **[API Reference](./docs/06-api-reference.md)** - Complete API documentation

**Quick Start:** See [docs/README.md](./docs/README.md) for the full documentation index.

## Session Management

The widget includes production-ready session management:

- **Session persistence**: 24-hour expiration, shared across tabs (localStorage)
- **Browser fingerprinting**: Identifies same user across devices/sessions
- **Conversation continuity**: Automatically loads history when user returns
- **Anonymous & logged-in**: Single endpoint `POST /webchat/message` handles both user types
- **Backend determines user type**: Based on `userId` presence in payload

See [SESSION_MANAGEMENT.md](./SESSION_MANAGEMENT.md) for complete details.

## Security

- Publishable bootstrap key + domain validation at Gateway
- Short-lived widget JWTs for HTTP runtime and Socket.IO
- Optional signed `customerToken` for trusted logged-in identity
- Session management with 24-hour expiration
- Tenant-scoped requests
- Domain allowlist (optional, configure in backend)

