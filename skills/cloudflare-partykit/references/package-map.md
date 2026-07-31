# Cloudflare PartyKit Package Map

This map is a navigation aid. Confirm current exports and APIs in each package before coding.

| Package | Primary role | Start here |
| --- | --- | --- |
| `partyserver` | Durable Object server abstraction, room routing, WebSockets, lifecycle, broadcast, alarms, hibernation | `packages/partyserver/README.md`, `src/index.ts`, `src/types.ts`, `src/tests/` |
| `partysocket` | Portable WebSocket implementation with reconnecting and buffering | `packages/partysocket/README.md`, `src/index.ts`, `src/ws.ts`, `src/tests/` |
| `y-partyserver` | Yjs `YServer`, provider, persistence hooks, custom messages | `packages/y-partyserver/README.md`, `src/server/index.ts`, `src/provider/` |
| `partysub` | Pub/sub backed by multiple PartyServer instances | `packages/partysub/README.md`, `src/server/`, `src/client/` |
| `partysync` | Experimental server-to-client state synchronization | `packages/partysync/README.md`, `src/server/`, `src/client/`, `src/agent/` |
| `partywhen` | Task scheduling at scale | `packages/partywhen/README.md`, `src/index.ts` |
| `partytracks` | Media/device and WebRTC track utilities | `packages/partytracks/README.md`, `src/client/`, `src/server/` |
| `hono-party` | Hono middleware for PartyServer requests | `packages/hono-party/README.md`, `src/index.ts` |
| `partyfn` | Server-side function/RPC utilities | `packages/partyfn/README.md`, `src/index.ts` |

## Naming and Routing

PartyServer's default PartyKit-compatible route is conceptually `/<prefix>/<party>/<name>`, commonly `/parties/<party>/<room>`. The binding name is matched case-insensitively and clients commonly use its kebab-cased form. Confirm any custom `prefix`, `onBeforeConnect`, `onBeforeRequest`, location hint, jurisdiction, or retry setting in the current implementation.

## Representative Fixtures

- `fixtures/chat`: basic server/client room messaging.
- `fixtures/rpc-sanity`: RPC behavior.
- `fixtures/pubsub`: scaled publication and subscription.
- `fixtures/tiptap-yjs`, `fixtures/lexical-yjs`, `fixtures/monaco-yjs`: Yjs collaboration.
- `fixtures/todo-sync`: state synchronization.
- `fixtures/partytracks`, `fixtures/video-echo`, `fixtures/globe`: media and real-time client patterns.
- `fixtures/hono`: Hono integration.
- `fixtures/alarm-restart-e2e`: alarm and restart behavior.
