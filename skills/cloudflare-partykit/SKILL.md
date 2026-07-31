---
name: cloudflare-partykit
description: Build, modify, test, debug, and review real-time Cloudflare Workers applications with PartyServer and PartyKit-compatible libraries. Use this skill whenever a task mentions Cloudflare PartyKit, PartyServer, PartySocket, PartyKit migration, Durable Object rooms, WebSocket lifecycle hooks, hibernation, Yjs collaboration, partysub, partysync, partywhen, partytracks, fixtures, or the PartyServer npm workspace/checks. Prefer repository source and package READMEs over memory, and select the smallest package or fixture that proves the requested behavior.
---

# Cloudflare PartyKit Engineering

Use this skill for work in the PartyServer/PartyKit-compatible TypeScript npm-workspaces monorepo. When working in the repository cloned alongside this skill, detect the repository root from the current working directory rather than assuming a fixed absolute path. The project builds real-time applications on Cloudflare Workers and Durable Objects. Treat the repository's current source and documentation as authoritative: APIs are evolving, and some guide files may be placeholders while package READMEs contain the actual examples.

## First Read

Before editing, inspect:

1. `AGENTS.md` for commands, formatting, linting, TypeScript, tests, and release conventions.
2. The relevant package `README.md` and `package.json`.
3. A nearby implementation and its tests in `packages/<name>/src/`.
4. A matching `fixtures/<example>/` when the task concerns application usage or deployment.

Do not assume a PartyKit-era API maps directly to PartyServer. Confirm imports, route shape, Durable Object bindings, migration configuration, and lifecycle method names in this checkout.

## Package Selection

Choose the narrowest package that owns the behavior:

| Need | Package |
| --- | --- |
| Durable Object room server, WebSockets, lifecycle, broadcast, alarms | `partyserver` |
| Reconnecting, buffered, portable WebSocket client | `partysocket` |
| Yjs collaborative document server/provider | `y-partyserver` |
| Fan-out pub/sub across multiple Durable Objects | `partysub` |
| Durable Object state synchronization to clients | `partysync` |
| Scaled task scheduling | `partywhen` |
| WebRTC/media tracks and device helpers | `partytracks` |
| Hono request routing integration | `hono-party` |
| Server-side callable functions/RPC | `partyfn` |
| Agent or higher-level application experiments | `partyagent`, `partybase`, `partyflow`, `partyhard`, `partysmart` |

Use fixtures as executable examples, not as a reason to add application-specific abstractions to a library package. If a change crosses package boundaries, identify the public contract and add or update tests in every affected package.

## Core PartyServer Model

The normal server shape is a `Server` subclass plus a Worker fetch handler and explicit Wrangler configuration:

```ts
import { routePartykitRequest, Server } from "partyserver";

export class ChatServer extends Server {
  onConnect(connection) {
    this.broadcast(JSON.stringify({ type: "join", id: connection.id }));
  }

  onMessage(connection, message) {
    this.broadcast(message, [connection.id]);
  }
}

export default {
  async fetch(request: Request, env: Env) {
    return (
      (await routePartykitRequest(request, env)) ||
      new Response("Not Found", { status: 404 })
    );
  }
} satisfies ExportedHandler<Env>;
```

Configure the class explicitly in `wrangler.jsonc` under `durable_objects.bindings`, and add a unique migration entry. Do not rely on PartyKit's automatic declaration or migrations: PartyServer deliberately requires Wrangler configuration.

Use these lifecycle hooks instead of overriding Durable Object transport handlers:

- `onStart()` for initialization after construction or wake from hibernation.
- `onConnect(connection, context)` for authentication-derived connection setup.
- `onMessage(connection, message)` for application messages.
- `onClose(connection, code, reason, wasClean)` and `onError(connection, error)` for connection lifecycle.
- `onRequest(request)` for HTTP requests addressed to a room.
- `onAlarm()` for scheduled work.
- `getConnectionTags(connection, context)` for connection grouping and filtered broadcasts.

Use `broadcast(message, exclude)` and `getConnections(tags)` for fan-out. Keep messages explicit and versionable, commonly as JSON objects with a `type` field. Validate untrusted messages before acting on them.

Do not implement `webSocketMessage`, `webSocketClose`, `webSocketError`, or `alarm` on a `Server` subclass. PartyServer owns those adapters, including hibernation behavior. If custom `fetch` logic is necessary, preserve the superclass behavior by calling `super.fetch(request)` where appropriate.

Address named servers with the supported named Durable Object APIs. Avoid `newUniqueId()` or `idFromString()` for PartyServer instances whose `.name` is required. When using Durable Object facets with a `Server` subclass, create an explicit named ID using `idFromName(facetName)` in `FacetStartupOptions`; a plain string ID does not provide the required native name.

## Hibernation, State, and Alarms

Enable hibernation deliberately with:

```ts
export class Room extends Server {
  static options = { hibernate: true };
}
```

Assume the instance can be evicted at any time. Persist durable state in `this.ctx.storage`; use `onStart()` to reload it. Connection state set with `connection.setState()` is small and connection-scoped, not a replacement for durable storage. There is no reliable termination hook; schedule cleanup through Durable Object alarms and implement it in `onAlarm()`.

When reviewing hibernation changes, check that initialization is repeatable, connection metadata survives the intended wake path, and no important state exists only in module globals or an in-memory field.

## Client Connections

Use `partysocket` for browser, Node, React Native, Workers, Deno, and Bun clients when reconnecting and buffering are useful. `PartySocket` accepts `host`, `party`, and `room`; a typical PartyServer route uses the kebab-cased binding name as `party`.

For token-dependent connections, prefer a function or async function for the URL, protocols, or provider parameters so credentials are refreshed before reconnecting. Configure retry limits and queue limits intentionally; unbounded buffering is dangerous for a client that may remain offline. Turn on `debug` only for diagnosis.

Keep server and client message schemas aligned. When changing a message shape, update the fixture/client, server handler, and tests together. For React integrations, inspect existing hooks and SSR tests before introducing browser-only globals.

## Yjs

Use `YServer` and `YProvider` for collaborative documents rather than rebuilding synchronization over ordinary messages. Decide persistence explicitly: without `onLoad`/`onSave`, document state is only retained while the active server process keeps it in memory.

- `onLoad()` initializes `this.document` from external storage.
- `onSave()` persists `Y.encodeStateAsUpdate(this.document)`.
- Configure debounce and timeout options when the storage latency or write volume requires it.
- Use `sendMessage`/`onCustomMessage` only for application-level messages that are separate from Yjs updates.

Test persistence across disconnects and wakeups, not merely two clients editing simultaneously.

## Repository Workflow

### Implementing a change

1. Identify the package and public entry point from its `package.json` exports and `src/index.ts`.
2. Read the nearest tests before choosing the seam. Follow existing Vitest setup, Worker pools, and test harnesses.
3. Make the smallest change that preserves the public API unless the task explicitly requests a breaking change.
4. Add regression coverage for the behavior, including transport, hibernation, routing, or SSR edge cases when relevant.
5. Run the narrowest relevant package test first, then formatting, lint, type checks, and broader checks as practical.

Use root commands from the repository root:

```sh
npm run build
npm run check
npm run format
npm run check:format
npm run check:lint
npm run check:type
npm run check:test
npm run check:repo
```

For a focused package, use `npm run build -w <package>` and `npm run check:test -w <package>`. For one test file, use `npx vitest <path>`. Do not run watch mode in an automated workflow.

### Fixtures and local verification

Use a fixture when verifying routing, Worker bindings, browser behavior, or an end-to-end protocol. Inspect its `wrangler.jsonc` before running it; bindings and migrations are explicit. Keep fixture changes self-contained and avoid coupling tests to production credentials.

### Publishing and changesets

If a user-facing package behavior or public API changes, add a Changeset under `.changeset/` following the repository's existing format. Do not add a changeset for tests, internal refactors, or documentation-only changes unless the project convention requires it. Before release-related work, verify generated exports with `scripts/check-exports.ts` and build both declaration formats as configured by the package.

## Debugging Checklist

When a real-time feature fails:

1. Confirm the client URL, protocol, host, party, room, and path all match the Worker route.
2. Confirm the Wrangler binding `name` matches the exported class and migration class name.
3. Check whether the request is HTTP or WebSocket and whether `onRequest` or `onConnect` is actually reached.
4. Add temporary structured logs around routing, connection IDs, message types, close codes, and alarm scheduling.
5. Reproduce with the smallest fixture or a focused Vitest test.
6. For reconnect loops, inspect `connectionTimeout`, retry count, backoff, queue size, and whether the server is rejecting authentication.
7. For missing state, distinguish eviction/hibernation from a routing change or a new room name, then inspect storage and `onStart()`.
8. For close errors, preserve the close code/reason and account for abnormal transport closure; do not assume every close has a peer-sent Close frame.

Do not hide errors with broad catches. If a transport error is expected during teardown, follow the existing `transport-errors` handling and retain useful diagnostics for unexpected failures.

## Review Checklist

Check the following before declaring the work complete:

- The change is in the package that owns the behavior.
- Public exports, types, and README examples agree with implementation.
- Durable Object bindings and migrations are explicit and correct.
- Server lifecycle hooks are used instead of PartyServer-owned transport methods.
- Durable state is persisted when eviction could lose it.
- Client reconnection and buffering behavior is bounded and tested.
- Authentication and message input are validated at the server boundary.
- Hibernation, alarms, close/error paths, and SSR/platform variants are covered where applicable.
- Formatting, lint, type, tests, build, exports, and changeset requirements have been handled.

## Reference Files

Read these only when the task needs deeper details:

- `references/package-map.md` for package capabilities and source entry points.
- `references/workflow-checklist.md` for task-specific verification matrices.
- `AGENTS.md` for repository coding conventions.
- `packages/partyserver/README.md` for Server, routing, hibernation, alarms, and facets.
- `packages/partysocket/README.md` for client options and reconnection behavior.
- `packages/y-partyserver/README.md` for Yjs providers and persistence.
- `fixtures/` for end-to-end patterns.
