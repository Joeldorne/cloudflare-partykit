# Cloudflare PartyKit Verification Matrix

Use the smallest row that covers the requested behavior, then expand when the change crosses boundaries.

| Change | Minimum verification | Also inspect |
| --- | --- | --- |
| `Server` lifecycle or broadcast | Package unit test and `npm run check:test -w partyserver` | hibernation and close/error tests |
| Routing or Wrangler binding | Matching fixture plus package tests | `wrangler.jsonc`, migrations, 404 and auth paths |
| `PartySocket` reconnect behavior | Focused reconnect/error test | browser, Node, React Native, SSR variants |
| Message schema | Server and client tests | all fixtures or consumers using the message |
| Hibernation or storage | Worker-pool/integration test across wakeup | `onStart`, alarms, storage transactions |
| Yjs persistence | Integration test with disconnect/reconnect | `onLoad`, `onSave`, debounce, external storage failure |
| Pub/sub or synchronization | Package integration tests | ordering, fan-out, duplicate delivery, backpressure |
| Media/device code | Existing client tests and matching fixture | permission denial, track replacement, cleanup |
| Public API/export | Build plus `scripts/check-exports.ts` | ESM/CJS and declaration output |
| User-visible package change | Relevant tests and build | add a `.changeset` entry |

## Fast Commands

```sh
npm run check:test -w partyserver
npm run check:test -w partysocket
npm run check:test -w y-partyserver
npx vitest packages/partysocket/src/tests/reconnecting.test.ts
npm run check:format
npm run check:lint
npm run check:type
npm run build
```

Run commands from the PartyServer repository root. Prefer package-local checks while iterating, followed by `npm run check` for a complete change when time and dependencies permit.
