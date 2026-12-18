---
name: monocloud-auth-vue
description: Use when integrating MonoCloud authentication into a Vue 3 single-page application — installing or configuring `@monocloud/auth-vue`, installing the `createMonoCloud()` plugin (`tenantDomain`, `clientId`) with `app.use()`, reading `useAuth()` refs (`isLoading`, `isAuthenticated`, `user`, `session`, `error`) and actions (`signIn`, `signOut`, `processCallback`, `signInSilent`, `refreshSession`, `refetchUserInfo`, `getTokens`) or `this.$monoCloud`, protecting vue-router routes with `routeGuard({ groups, matchAll, onAccessDenied })`, rendering `<SignIn>` / `<SignUp>` / `<SignOut>` or `<Protected>` with `#fallback` / `#group-access-denied` slots, a dedicated callback route with `autoProcessCallback` off and `<ProcessCallback>`, `useClient()`, `postCallback` navigation, or troubleshooting `requires the MonoCloud plugin`, `must be called inside setup()`, `isLoading` stuck on the callback URL, route-guard sign-in loops, popup blockers, `login_required`, or `Session does not contain refresh token`.
license: MIT
---

# MonoCloud Vue SDK (`@monocloud/auth-vue`)

Vue 3 plugin, composables, components and a vue-router navigation guard for single-page apps, built on `@monocloud/auth-web-js` (OIDC Authorization Code + PKCE in the browser). It re-exports that package's client, storage adapters, error classes and most types.

## Package identity — read first

Check `package.json` before suggesting code. Use **`@monocloud/auth-vue`** for Vue 3 SPAs (Vite and similar).

| Project | Use instead | Skill |
| --- | --- | --- |
| React SPA | `@monocloud/auth-react` | `monocloud-auth-react` |
| Next.js | `@monocloud/auth-nextjs` | `monocloud-auth-nextjs` |
| Browser app without a framework | `@monocloud/auth-web-js` | `monocloud-web-js` |
| API validating bearer tokens | `@monocloud/backend-node` | `monocloud-auth-express`, `monocloud-auth-fastify` |
| Server calling the Management API | `@monocloud/management` | `monocloud-management-js` |

- One entry point: import from `@monocloud/auth-vue` — there are no subpaths. `MonoCloudOidcClient`, the `/utils` helpers (`isUserInGroup`) and the `SessionChangeListener` type are not re-exported; import those from `@monocloud/auth-web-js` (the release `@monocloud/auth-vue` pins).
- Not exported: `MonoCloudAuthProvider` (React), `useUser`, `useSession`, `createAuth0` / `useAuth0`, `authGuard`, `createAuthGuard`, `loginWithRedirect`, `getAccessTokenSilently` — those are other SDKs' APIs.
- No environment variables: configuration is the `createMonoCloud()` options (with Vite, pass your own `import.meta.env.VITE_*` values).
- Browser-only SPA SDK: no server-side rendering or server sessions (Nuxt SSR is out of scope).

## Install and dashboard setup

```bash
npm install @monocloud/auth-vue
```

Peer dependencies: `vue` `^3.5.0`, and optionally `vue-router` `^4.2.0 || ^5.0.0` — required for `routeGuard()` and for navigating with the router after a callback.

Create a **Single Page Application** client (public — never pass `clientSecret`) and register:

- **Callback URLs**: `appUrl + callbackPath` with any trailing `/` removed — by default just the origin, e.g. `http://localhost:5173`.
- **Sign-out URLs**: `appUrl + signOutPath` (default: the origin).
- **Cross-Origin URLs**: the origin.
- The SDK's example app also enables **Allow Access Tokens via the Browser** and **Allow Offline Access** (required for `offline_access` refresh tokens).

## Quick start

```ts
// src/main.ts
import { createApp } from 'vue';
import { createMonoCloud } from '@monocloud/auth-vue';
import App from './App.vue';
import { router } from './router'; // optional: enables routeGuard() and router navigation after sign-in

createApp(App)
  .use(router)
  .use(
    createMonoCloud({
      tenantDomain: 'https://<your-tenant-domain>',
      clientId: '<your-client-id>',
      defaultAuthParams: { scopes: 'openid profile email offline_access' },
    }),
  )
  .mount('#app');
```

```vue
<!-- src/App.vue -->
<script setup lang="ts">
import { useAuth, SignIn, SignUp, SignOut } from '@monocloud/auth-vue';

const { isLoading, isAuthenticated, user, error } = useAuth();
</script>

<template>
  <p v-if="isLoading">Loading…</p>
  <template v-else-if="!isAuthenticated">
    <SignIn>Sign in</SignIn> <SignUp>Sign up</SignUp>
    <p v-if="error">{{ error.message }}</p>
  </template>
  <template v-else>
    <p>Hi {{ user?.email }}</p>
    <SignOut>Sign out</SignOut>
  </template>
  <RouterView />
</template>
```

Installing the plugin creates one client for the app, subscribes to its session, and runs `processCallback()` (finishing any sign-in or sign-out the browser is returning from). `isLoading` stays `true` until that has settled; on an ordinary page that is as soon as the stored session is read. The router may be installed before or after the plugin.

## `createMonoCloud()` options

`MonoCloudPluginOptions` = every `MonoCloudWebJSClientOptions` field + `autoProcessCallback`.

| Option | Default | Notes |
| --- | --- | --- |
| `tenantDomain`, `clientId` | required | Tenant URL (must equal the ID token's `iss`) and SPA client ID. |
| `appUrl` | `window.location.origin` | Base for redirect URIs; popup/iframe messages must come from its origin. |
| `callbackPath` / `signOutPath` | `/` | Where MonoCloud returns after sign-in / sign-out. |
| `autoProcessCallback` | `true` | `false` hands callback processing to `<ProcessCallback>` / `useAuth().processCallback()` — see [Dedicated callback route](#dedicated-callback-route). |
| `defaultAuthParams` | — | Only `scopes`, `resource`, `responseType` are applied; pass `prompt`, `audience`, `loginHint`, … per call or as `<SignIn>` props. |
| `resources` | — | Extra `{ resource, scopes? }` indicators: merged into sign-in, used by `getTokens({ resource })`. |
| `storage` | `new LocalStorage()` | `SessionStorage`, `MemoryStorage`, or a custom `IStorage`. |
| `postCallback` | router-aware navigation | Replaces the default described in [Navigation after callbacks](#navigation-after-callbacks-postcallback). |
| `onSessionCreating` | — | Mutate the session before it is stored. |
| `federatedSignOut` | `true` | `false`: sign-out clears only the local session. |
| `fetchUserinfo` / `validateIdToken` | `true` | |
| `authWindowTimeout` | `600` s | Popup / silent-iframe timeout. |

Also accepted with the web-js defaults: `idTokenSigningAlgorithm`, `clockSkew`, `clockTolerance`, `popupWindowWidth`, `popupWindowHeight`, `sessionKey`, `filteredIdTokenClaims`, `jwksCacheDuration`, `metadataCacheDuration` (see the `monocloud-web-js` skill).

**Scopes:** `openid profile email` is requested only when no scopes are configured anywhere. Once you set `defaultAuthParams.scopes`, a per-call `scopes`, or `resources[].scopes`, include `openid profile email` (and `offline_access`) yourself.

## `useAuth()`

Call it in `setup()` / `<script setup>`. State fields are read-only refs, so destructuring keeps reactivity; templates unwrap them.

| Member | Notes |
| --- | --- |
| `isLoading` | `true` until the first session is known — on a callback URL, until the callback has settled. `signIn` / `signOut` never change it. |
| `isAuthenticated` | Computed: a session exists. |
| `user` / `session` | `MonoCloudUser` / `MonoCloudSession`. Follow every session the client writes, including writes made through `useClient()`. |
| `error` | Last failure of callback processing, `signIn` or `signOut`; cleared by the next session write or a successful `signIn`. |
| `signIn(o?)` / `signOut(o?)` | Web-js options (`mode`, `returnUrl`, `scopes`, …). **Never reject** — failures go to `error`. |
| `processCallback()` | Completes a pending callback (for `autoProcessCallback: false`); rejects and sets `error` on failure. |
| `signInSilent(o?)` | Resolves to the session; **rejects** (`MonoCloudOPError` `login_required`, …). |
| `refreshSession(o?)` / `refetchUserInfo()` / `getTokens(o?)` | Forwarded to the client; reject on failure. `getTokens()` refreshes first when the token is missing or expiring within 30 s. |

```ts
const { getTokens } = useAuth();

async function loadThings() {
  const { accessToken } = await getTokens();
  return fetch('https://api.example.com/things', { headers: { Authorization: `Bearer ${accessToken}` } });
}
```

Outside `setup()` it throws `MonoCloudJsError: useAuth() must be called inside setup() or app.runWithContext().`; without the plugin, `useAuth() requires the MonoCloud plugin. Install it with app.use(createMonoCloud({ ... })).`

**Options API:** `this.$monoCloud` is the same state and actions, read-only and unwrapped — `this.$monoCloud.isAuthenticated` is a `boolean`, `this.$monoCloud.signIn()` works.

## Protecting routes — `routeGuard()`

```ts
// src/router.ts
import { createRouter, createWebHistory } from 'vue-router';
import { routeGuard } from '@monocloud/auth-vue';

export const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/', component: () => import('./views/Home.vue') },
    { path: '/dashboard', component: () => import('./views/Dashboard.vue'), beforeEnter: routeGuard() },
    {
      path: '/admin',
      component: () => import('./views/Admin.vue'),
      beforeEnter: routeGuard({ groups: ['admin'], onAccessDenied: '/' }),
    },
  ],
});

// Or globally: const requireAuth = routeGuard();
// router.beforeEach(to => (to.meta.requiresAuth ? requireAuth(to) : true));
```

- It waits for `isLoading`, then lets an authenticated user through (and, with `groups`, only members — any one, all with `matchAll: true`, read from `groupsClaim`, default `groups`).
- A group failure goes to `onAccessDenied` (use an unguarded route) or cancels the navigation.
- An unauthenticated user is sent to a **redirect** sign-in that returns to the requested route; the navigation is cancelled meanwhile. Other options are `SignInOptions` except `mode` / `returnUrl` (e.g. `authenticatorHint`, `scopes`).
- Call it synchronously inside a vue-router guard (vue-router ≥ 4.2), before any `await`.
- After a failed callback, the first navigation does not start another sign-in; it goes to `onAccessDenied` or cancels. Don't navigate to guarded routes from code while `error` is set, or a failing sign-in loops.
- It only gates navigation — enforce authorization in your API.

## Components

| Component | Renders | Props / slots |
| --- | --- | --- |
| `<SignIn>` | `<button type="button">` → `signIn(props)`; label defaults to "Sign In" | `SignInOptions` except `signUp`: `mode`, `return-url`, `app-state`, `scopes`, `resource`, `audience`, `prompt`, `login-hint`, `authenticator-hint`, `ui-locales`, `display`, `acr-values`, `max-age`, `id-token-hint` |
| `<SignUp>` | button → `signIn({ …props, signUp: true })`; "Sign Up" | as `<SignIn>` minus `authenticator-hint`, `login-hint`, `prompt` |
| `<SignOut>` | button → `signOut(props)`; "Sign Out" | `mode`, `federated-sign-out`, `post-logout-redirect-uri`, `id-token-hint`, `return-url` |
| `<Protected>` | default slot when allowed | props `groups`, `groups-claim`, `match-all-groups`; slots `#fallback`, `#group-access-denied="{ user }"` |
| `<ProcessCallback>` | `#loading`, then the default slot or `#error="{ error }"` | see [Dedicated callback route](#dedicated-callback-route) |

```vue
<SignIn mode="popup" authenticator-hint="google">Continue with Google</SignIn>
<SignIn return-url="/dashboard" audience="https://api.example.com">Sign in</SignIn>
<SignOut :federated-sign-out="false" return-url="/">Sign out of this app only</SignOut>

<Protected :groups="['admin', 'billing']" match-all-groups>
  <Billing />
  <template #fallback>Please sign in.</template>
  <template #group-access-denied="{ user }">{{ user.email }} lacks access.</template>
</Protected>
```

- On the buttons, attributes and listeners fall through to the `<button>`: `class`, `disabled`, `aria-*` work, and a `@click` runs alongside the action. `<Protected>` and `<ProcessCallback>` render only their slots, so put classes on elements inside them. A bare `federated-sign-out` means `true`; leaving it off uses the client default.
- `<Protected>` renders nothing while loading, `#fallback` (or nothing) when signed out, and `#group-access-denied` (or nothing) when the groups claim lacks the listed groups. It does not look at `error`, and it only hides UI.

## Dedicated callback route

With the default `autoProcessCallback`, callbacks are processed on whatever route loads — no callback page needed. For a "Completing sign in…" page:

```ts
createMonoCloud({
  tenantDomain: 'https://<your-tenant-domain>',
  clientId: '<your-client-id>',
  callbackPath: '/callback',
  signOutPath: '/callback',
  autoProcessCallback: false,
});
// routes: { path: '/callback', component: () => import('./views/Callback.vue') } — never guarded
```

```vue
<!-- src/views/Callback.vue -->
<script setup lang="ts">
import { ProcessCallback } from '@monocloud/auth-vue';
</script>

<template>
  <ProcessCallback>
    <template #loading>Completing sign in…</template>
    <template #error="{ error }">Sign-in failed: {{ error.message }}</template>
  </ProcessCallback>
</template>
```

- With `autoProcessCallback: false` nothing else processes callbacks: every path MonoCloud returns to (popup and silent flows land there too) must render `<ProcessCallback>` or call `useAuth().processCallback()`.
- On a redirect callback URL `isLoading` stays `true` until that runs — never put the callback route behind `routeGuard()`, `<Protected>` or an `isLoading` gate, or it deadlocks.
- Use `useAuth().processCallback()`, not `useClient().processCallback()`: the raw client skips the Vue error tracking, so the route guard can loop.
- Navigation afterwards comes from the plugin's `postCallback`, not the component: by default the `returnUrl`, else `/` with vue-router.

## Navigation after callbacks (`postCallback`)

Without a `postCallback` option, the plugin's default:

- After a **redirect callback**: removes the OAuth response parameters from the URL (`router.replace()`, then `history.replaceState`), then goes to the flow's `returnUrl` with `router.replace()`. With vue-router and no `returnUrl` it goes to `/` — for a sign-out callback only when `signOutPath` equals `callbackPath`. If the user already navigated elsewhere during the code exchange, it leaves them there.
- After a popup sign-in, a popup sign-out or a local sign-out with a `returnUrl`: `router.push()` to it. Without a `returnUrl` it stays put — a guarded page stays on screen after a local or popup sign-out until the next navigation. A silent sign-in has no `returnUrl` and never navigates.
- Without vue-router: a full page load to the `returnUrl` (`window.location.assign`).
- A `returnUrl` on another origin than `appUrl` is ignored with `console.warn('Ignoring returnUrl "…" because it resolves to a different origin than the application.')`. A relative one resolves against `appUrl`, not the callback URL.

A custom `postCallback` replaces all of this, including the URL cleanup. It also runs after popup and silent sign-ins, popup sign-outs and local sign-outs (check `state.mode` / `state.state`), and `isLoading` is already `false` when it runs.

## `useClient()`

Returns the plugin's `MonoCloudWebJSClient`, for operations `useAuth()` doesn't wrap — e.g. `client.oidcClient.revokeToken(accessToken)` or an extra `client.onSessionChange()` listener. Session writes made through it still update `useAuth()`; keep `signIn`, `signOut` and `processCallback` on `useAuth()` so `error` is tracked. It throws the same `MonoCloudJsError`s as `useAuth()` (with `useClient()` in the message).

## Errors

Re-exported from `@monocloud/auth-web-js` (same classes, so `instanceof` works across both packages):

| Class | Raised for |
| --- | --- |
| `MonoCloudOPError` | Authorization-server errors: `.error` (also the `message` — `login_required`, `access_denied`, `invalid_grant`), `.errorDescription`. |
| `MonoCloudValidationError` | SDK checks: no session, no refresh token, callback `state` mismatch. |
| `MonoCloudTokenError` | ID-token validation (`Invalid Issuer`, `Nonce mismatch`, …) and UserInfo 401/403; `.code`. |
| `MonoCloudHttpError` | Unexpected status or network/CORS failure (`.status` undefined then). |
| `MonoCloudJsError` | Popup blocked/closed, window timeout, iframe restrictions, lock timeout; composables, guard or `<ProcessCallback>` used without the plugin or outside an injection context. |
| `MonoCloudAuthBaseError` | Base class; `.raw` (`{ status, statusText, headers, body }`) on HTTP-derived errors. |

## Common pitfalls

1. **`useAuth()` / `useClient()` outside `setup()`** (module scope, after an `await`) — throws; wrap other code in `app.runWithContext()`.
2. **Calling the `routeGuard()` guard after an `await`** in `router.beforeEach` — it throws; call it first.
3. **`autoProcessCallback: false` without `<ProcessCallback>`** on the return routes, or with the callback route guarded / behind `isLoading` — callbacks never complete and `isLoading` stays `true`.
4. **`try { await signIn() } catch`** — never catches; read `error`.
5. **`onAccessDenied` pointing at a guarded route**, or code navigating to guarded routes while `error` is set — sign-in loops or blank pages.
6. **No vue-router with a `returnUrl`** — the default `postCallback` does a full page load (and with `MemoryStorage` the session is lost).
7. **Expecting to return to the current page after `<SignIn>`** — redirect callbacks without `returnUrl` go to `/`; pass `:return-url="route.fullPath"` (the guard does this itself).
8. **`defaultAuthParams.prompt` / `audience` / `loginHint`** — not applied; pass per call or as `<SignIn>` props.
9. **No `offline_access`**, or **scopes without `openid`** — no refresh token / no profile.
10. **Popup sign-in from `onMounted`, a watcher or a guard** — blocked by the browser; `<SignIn mode="popup">` in a click is fine.
11. **A `clientSecret` option** — it ships in the bundle; SPA clients are public.
12. **Treating `<Protected>` / `routeGuard()` as security** — they only gate the UI.

## Verify and go deeper

- [`scripts/verify.js`](scripts/verify.js) — run `node scripts/verify.js [project-dir]` from this skill's folder: checks the dependency and Vue / vue-router peers, imports against the real exports, plugin installation, manual-callback wiring, `useClient().processCallback()`, popups in lifecycle hooks, placeholders, `clientSecret`, browser-exposed secrets in `.env*`, Vite env usage, `MemoryStorage` and `offline_access`.
- [`references/api-surface.md`](references/api-surface.md) — every export, plugin lifecycle, `isLoading` rules, guard algorithm, component props and slots, the default `postCallback`, errors.
- [`references/troubleshooting.md`](references/troubleshooting.md) — symptom → cause → fix for Vue-specific issues; browser-client issues (callback URLs, popups, silent sign-in, ID-token errors) are covered by the `monocloud-web-js` skill's troubleshooting.
