---
name: better-auth-tanstack-start
description: Integrate and troubleshoot Better Auth in TanStack Start applications. Use this skill whenever a task mentions Better Auth with TanStack Start, TanStack Router auth routes, the Better Auth handler, tanstackStartCookies, protected routes, session checks, login redirects, or authenticated server functions in a TanStack Start React or Solid project.
---

# Better Auth TanStack Start Integration

Use this skill when wiring Better Auth into a TanStack Start application. Inspect the existing auth configuration, route conventions, framework (React or Solid), and server-function setup before editing. Preserve the project's import aliases and existing Better Auth plugins.

## Mount The Auth Handler

Expose Better Auth through a catch-all TanStack API route at `src/routes/api/auth/$.ts`:

```ts
import { auth } from '@/lib/auth'
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/api/auth/$')({
  server: {
    handlers: {
      GET: async ({ request }: { request: Request }) => {
        return await auth.handler(request)
      },
      POST: async ({ request }: { request: Request }) => {
        return await auth.handler(request)
      },
    },
  },
})
```

Match the handler path to the project's generated route conventions. Both `GET` and `POST` should delegate to the same Better Auth instance so the full auth API, including cookie and callback flows, is available.

## Handle Cookies

For TanStack Start, add `tanstackStartCookies()` as the last Better Auth plugin. Use the React entry point in React projects:

```ts
import { betterAuth } from 'better-auth'
import { tanstackStartCookies } from 'better-auth/tanstack-start'

export const auth = betterAuth({
  // existing Better Auth configuration
  plugins: [tanstackStartCookies()],
})
```

Use the Solid entry point in Solid projects:

```ts
import { tanstackStartCookies } from 'better-auth/tanstack-start/solid'
```

Keep this plugin last because it integrates Better Auth cookie-setting behavior with TanStack Start's server response handling. Prefer the Better Auth client SDK or configured `authClient` for browser sign-in and sign-up flows. If server APIs such as `auth.api.signInEmail` are used, retain the cookie plugin so session cookies are written correctly.

## Server Session Helpers

Centralize request-scoped session checks in server functions. Read request headers on the server and pass them to Better Auth:

```ts
import { createServerFn } from '@tanstack/react-start'
import { getRequestHeaders } from '@tanstack/react-start/server'
import { auth } from '@/lib/auth'

export const getSession = createServerFn({ method: 'GET' }).handler(async () => {
  const headers = getRequestHeaders()
  return await auth.api.getSession({ headers })
})

export const ensureSession = createServerFn({ method: 'GET' }).handler(async () => {
  const headers = getRequestHeaders()
  const session = await auth.api.getSession({ headers })

  if (!session) {
    throw new Error('Unauthorized')
  }

  return session
})
```

Do not rely only on client-side session state for authorization. Every protected server function must independently call `ensureSession` before reading or mutating user-owned data.

## Protect Routes

Use `beforeLoad` so checks run during both initial loads and client-side navigation:

```tsx
import { createFileRoute, redirect } from '@tanstack/react-router'
import { getSession } from '@/lib/auth.functions'

export const Route = createFileRoute('/dashboard')({
  beforeLoad: async () => {
    const session = await getSession()

    if (!session) {
      throw redirect({ to: '/login' })
    }

    return { user: session.user }
  },
  component: Dashboard,
})

function Dashboard() {
  const { user } = Route.useRouteContext()
  return <div>Welcome, {user.name}!</div>
}
```

For a group of protected routes, create a pathless layout such as `src/routes/_protected.tsx`:

```tsx
import { Outlet, createFileRoute, redirect } from '@tanstack/react-router'
import { getSession } from '@/lib/auth.functions'

export const Route = createFileRoute('/_protected')({
  beforeLoad: async ({ location }) => {
    const session = await getSession()

    if (!session) {
      throw redirect({
        to: '/login',
        search: { redirect: location.href },
      })
    }

    return { user: session.user }
  },
  component: () => <Outlet />,
})
```

Place protected child routes under the `_protected` directory. Preserve the redirect destination only if the login route validates and safely consumes it; avoid creating open redirects from untrusted query values.

## Protect Server Functions

Authenticate at the server boundary, then derive ownership from the verified session rather than from client input:

```ts
import { createServerFn } from '@tanstack/react-start'
import { ensureSession } from '@/lib/auth.functions'
import { db } from '@/lib/db'

export const createPost = createServerFn({ method: 'POST' })
  .inputValidator((data: { title: string }) => data)
  .handler(async ({ data }) => {
    const session = await ensureSession()

    return await db.posts.create({
      title: data.title,
      authorId: session.user.id,
    })
  })
```

Validate mutation input as well as authentication. Return or throw errors using the project's established error convention; do not expose session tokens or sensitive auth internals to the client.

## Verification Checklist

1. Confirm the auth instance is configured and imported from the project's canonical module.
2. Confirm `src/routes/api/auth/$.ts` exists and handles both `GET` and `POST`.
3. Confirm the correct React or Solid `tanstackStartCookies` plugin is last.
4. Confirm session lookup uses `getRequestHeaders()` inside a server function.
5. Confirm protected routes use `beforeLoad` and redirect unauthenticated users.
6. Confirm protected server functions call `ensureSession` independently.
7. Test sign-up, sign-in, sign-out, refresh, direct navigation to protected routes, client-side navigation, and an unauthorized server mutation.
8. Run the repository's typecheck, lint, and test commands after editing.

## Common Mistakes

- Mounting only one HTTP method and breaking part of Better Auth's API.
- Omitting `tanstackStartCookies`, or placing it before another plugin.
- Importing the React cookie plugin in a Solid application, or vice versa.
- Checking sessions only in a browser component and leaving server functions unauthenticated.
- Reading cookies directly in client code instead of passing server request headers to `auth.api.getSession`.
- Trusting a client-provided `userId` for ownership or authorization.
- Adding route protection to a child route while leaving a sibling protected route unguarded.
