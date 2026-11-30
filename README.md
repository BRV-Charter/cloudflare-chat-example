# Cloudflare Group Chat Example

A real-time group chat app built entirely on Cloudflare's platform. It has two parts:

- **[Backend/](Backend/)** — a Cloudflare Worker (`group-chat`) that handles auth, channels, messages, and file uploads.
- **[Frontend/](Frontend/)** — a server-rendered React app (`group-chat-ui`) that talks to the Worker over HTTP and WebSocket.

## Backend

| Technology | Role |
| --- | --- |
| [Cloudflare Workers](https://developers.cloudflare.com/workers/) | Runtime and entry point ([src/index.ts](Backend/src/index.ts)) |
| [Durable Objects](https://developers.cloudflare.com/durable-objects/) (SQLite-backed) | Stateful storage and logic, one class per concern (see below) |
| [Workers WebSocket API](https://developers.cloudflare.com/workers/runtime-apis/websockets/) (`WebSocketPair`) | Realtime push of messages, channel events, and online status over `/ws` |
| [Cloudflare R2](https://developers.cloudflare.com/r2/) | Object storage for uploaded message attachments (`MESSAGE_ASSETS` bucket) |
| [Hono](https://hono.dev/) | Routing and CORS middleware, both in the Worker and inside each Durable Object |
| [@outerbase/browsable-durable-object](https://github.com/outerbase/browsable-durable-object) | `@Browsable()` decorator for inspecting Durable Object databases (the `/studio` routes are currently commented out) |
| TypeScript | Language for all backend code |
| Wrangler | CLI for local dev, type generation, and deploy ([wrangler.jsonc](Backend/wrangler.jsonc)) |
| pnpm | Package manager (`pnpm-lock.yaml`) |

### How the backend is organized

- **Worker** ([src/index.ts](Backend/src/index.ts)) is a thin router. Requests to `/channel/*` require `X-Session-Id` and `X-Channel-Id` headers. It checks channel access with the authorization object, then forwards the request to that channel's conversation object. Everything else (`/login`, `/register`, `/channels`, `/users`, ...) goes straight to the authorization object.
- **`AuthorizationDurableObject`** ([authorization.ts](Backend/src/durable-objects/authorization.ts)) is a single shared instance (`idFromName('default')`). Its SQLite database holds `user`, `channel`, `channel_user`, and `session` tables. It serves login/register/logout, session validation, channel create/invite/leave, and online-user tracking. It also owns the `/ws` WebSocket endpoint: each connected user's socket is kept in an in-memory map and used to push new messages and channel events to clients. Sockets are accepted with `server.accept()`, not the Hibernation API, so connections don't survive the object being evicted. Passwords are hashed with SHA-256 through the Web Crypto API.
- **`ConversationDurableObject`** ([conversation.ts](Backend/src/durable-objects/conversation.ts)) is one instance per channel (`channel-<id>`). Its SQLite database holds the `message` table. It serves message history (paginated), message posting, and file uploads to R2. After saving a message it calls `notify()` on the authorization object, which broadcasts it over WebSocket.

### Backend scripts

```powershell
cd Backend
pnpm install
pnpm dev          # wrangler dev
pnpm deploy       # wrangler deploy
pnpm cf-typegen   # regenerate worker-configuration.d.ts
```

## Frontend

| Technology | Role |
| --- | --- |
| [React 19](https://react.dev/) | UI library |
| [React Router 7](https://reactrouter.com/) (framework mode, SSR on) | Routing, server rendering, and the build toolchain ([react-router.config.ts](Frontend/react-router.config.ts)) |
| [Vite 5](https://vite.dev/) | Dev server and bundler |
| [Tailwind CSS 4](https://tailwindcss.com/) (`@tailwindcss/vite`) | Styling |
| TypeScript | Language for all frontend code |
| [Phosphor Icons](https://phosphoricons.com/) | Icon set |
| `clsx` + `tailwind-merge` | Class name composition (see [utils/tw.ts](Frontend/app/utils/tw.ts)) |
| `deep-equal`, `isbot` | Small utilities |
| Wrangler | Deploys the SSR build to Cloudflare Workers ([wrangler.json](Frontend/wrangler.json)) |
| Docker (Node 20 Alpine) | Optional container deployment ([Dockerfile](Frontend/Dockerfile)) |
| npm | Package manager (`package-lock.json`) |

### How the frontend is organized

- **Routes** ([app/routes/](Frontend/app/routes/)): `auth/login`, `auth/register`, `overview`, and `channel`.
- **State** is managed with React Context providers in [app/providers/](Frontend/app/providers/): `ChatProvider`, `WebSocketProvider`, `UserContext`, `ModalProvider`, and `TooltipProvider`.
- **Realtime**: `WebSocketProvider` opens a WebSocket to the Worker's `/ws` endpoint for live messages and online status.
- **Components** ([app/components/](Frontend/app/components/)): a small in-house UI kit (Button, Input, Modal, Select, Tooltip, Toggle, ...) with a `page.tsx` demo for most components.
- **Session** is stored in `localStorage` (`session`, `userId`, `theme`) and sent to the Worker as the `X-Session-Id` header.

### Frontend scripts

```powershell
cd Frontend
npm install
npm run dev        # react-router dev, http://localhost:5173
npm run build      # production build into build/
npm run deploy     # build, then wrangler deploy
npm run typecheck  # wrangler types + react-router typegen + tsc
```

## Heads up before you run it

- The frontend has the backend URL **hardcoded** (`https://group-chat.brayden-b8b.workers.dev`) in several files, and the WebSocket URL in [WebSocketProvider.tsx](Frontend/app/providers/WebSocketProvider.tsx) is still a placeholder (`group-chat.[YOUR-IDENTIFIER].workers.dev`). Point these at your own deployed Worker.
- The R2 bucket `message-assets` must exist in your Cloudflare account before deploying.
- [Frontend/README.md](Frontend/README.md) is the stock React Router template README and doesn't describe this app.
