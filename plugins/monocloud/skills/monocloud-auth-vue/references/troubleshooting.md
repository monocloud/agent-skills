# Troubleshooting — `@monocloud/auth-vue`

Symptom → cause → fix for Vue-specific problems. The plugin wraps `MonoCloudWebJSClient`, so browser-client issues — callback URL mismatches, `Could not open popup`, `Window closed by user`, silent sign-in, `Sign in callback states mismatch`, ID-token validation messages — are covered in the `monocloud-web-js` skill's [troubleshooting.md](../../monocloud-web-js/references/troubleshooting.md).

## `MonoCloudJsError: useAuth() must be called inside setup() or app.runWithContext().`

Also `useClient() must be called inside …`.

**Cause:** the composable ran without an injection context — at module scope, in a plain helper, in a callback after an `await`, or in a store defined outside a component.

**Fix:** call it synchronously in `setup()` / `<script setup>` and pass the returned refs or actions along. For code that runs outside components, wrap it: `app.runWithContext(() => useAuth())`. Options API components can read `this.$monoCloud`.

## `MonoCloudJsError: useAuth() requires the MonoCloud plugin. Install it with app.use(createMonoCloud({ ... })).`

Also for `useClient()`, `routeGuard()` and `<ProcessCallback />`; the button and `<Protected>` components report `useAuth()`.

**Cause:** the app (or test) that renders the component never installed the plugin — another `createApp()` instance, a micro-frontend, or a component test mounted bare.

**Fix:** `app.use(createMonoCloud({ … }))` on the app that mounts the component; in `@vue/test-utils`, pass it as `global: { plugins: [createMonoCloud({ … })] }` (or mock the composable).

## `MonoCloudJsError: The guard returned by routeGuard() must be called synchronously inside a vue-router navigation guard, before any await.`

**Cause:** the function returned by `routeGuard()` ran outside a navigation guard, or after an `await` inside one, or with vue-router older than 4.2 (which doesn't run guards inside `app.runWithContext()`).

**Fix:** use it as `beforeEnter: routeGuard()`, or call it first in `router.beforeEach` (`return requireAuth(to)` before awaiting anything else); upgrade vue-router to `^4.2.0` or `^5`.

## `isLoading` never becomes `false`, or `<ProcessCallback>` stays on `#loading`

**Cause:** something the first session waits for never happens — a failed callback still ends loading and sets `error`.

- With `autoProcessCallback: false`, a redirect callback URL keeps `isLoading` `true` until `<ProcessCallback>` or `useAuth().processCallback()` runs there. If the callback route is behind `routeGuard()`, `<Protected>` or a `v-if="!isLoading"` layout, neither runs — a deadlock.
- A custom `IStorage` whose `getItem` never resolves blocks the first session delivery.
- A custom `postCallback` that never resolves keeps `processCallback()`, and so `<ProcessCallback>`'s `#loading`, pending.

**Fix:** render `<ProcessCallback>` unconditionally on every return route (or keep `autoProcessCallback` on), outside guards and loading gates; make every `IStorage` method resolve (`getItem` → `null` on a miss); let `postCallback` return after navigating.

## Callbacks never complete with `autoProcessCallback: false`

**Cause:** only `<ProcessCallback>` and `useAuth().processCallback()` complete flows then. A route at `callbackPath` / `signOutPath` that doesn't render it, or a popup / silent flow landing on such a route, leaves the flow unfinished (popups and silent sign-in end with `Window closed by user` or `Authentication window timed out`).

**Fix:** point `callbackPath` and `signOutPath` at one unguarded route that renders `<ProcessCallback>`.

## A guarded route loops through sign-in, or shows a blank page

**Causes:**

- App code navigates to a guarded route while `useAuth().error` is set, and the sign-in keeps failing.
- `onAccessDenied` points at another guarded route.
- After a failed callback the guard deliberately starts no sign-in on the router's first navigation: it goes to `onAccessDenied`, or cancels — which renders nothing when there is no previous route.

**Fix:** give `onAccessDenied` an unguarded route that shows `error` and a `<SignIn>` button; check `error` before navigating from code; fix the underlying callback error (see the web-js troubleshooting).

## `await signIn()` never throws

**Cause:** `useAuth().signIn` and `signOut` catch failures and store them in `error`; only `processCallback`, `signInSilent`, `refreshSession`, `refetchUserInfo` and `getTokens` reject.

**Fix:**

```ts
const { error } = useAuth();
watch(error, (e) => { if (e) toast.error(e.message); });
```

For throw semantics, call the client from `useClient()` — session changes still reach `useAuth()`, but `error` isn't set.

## The protected page stays visible after signing out

**Cause:** a local (`federatedSignOut: false`) or popup sign-out without a `returnUrl` doesn't navigate; the current route was only checked when it was entered.

**Fix:** pass a destination — `<SignOut :federated-sign-out="false" return-url="/">` — or navigate yourself after `await signOut()`. Templates that branch on `isAuthenticated` update immediately.

## After sign-in the app lands on `/`, not the page the user was on

**Cause:** with vue-router, a redirect callback without a `returnUrl` goes to `/`. `routeGuard()` sets one automatically; `<SignIn>` and `signIn()` don't.

**Fix:** pass it: `<SignIn :return-url="route.fullPath">` (with `const route = useRoute()`), or `signIn({ returnUrl: route.fullPath })`.

## Full page reload after sign-in, or the session disappears with `MemoryStorage`

**Cause:** without vue-router the default `postCallback` follows a `returnUrl` with `window.location.assign`. The reload resets app state and empties `MemoryStorage`.

**Fix:** install vue-router (before or after the plugin), pass a `postCallback` that navigates in-app, or keep `LocalStorage` / `SessionStorage`.

## `returnUrl` is ignored

**Symptom:** `console.warn: Ignoring returnUrl "…" because it resolves to a different origin than the application.`

**Cause:** the default `postCallback` only follows `returnUrl`s on `appUrl`'s origin (open-redirect protection).

**Fix:** use relative paths such as `/dashboard`. For deliberate cross-origin hops, navigate in a custom `postCallback` with a value you control.

## Popup sign-in is blocked

**Cause:** `signIn({ mode: 'popup' })` ran from `onMounted`, a watcher, a timer, or after another `await` — not directly in a click. `routeGuard()` never uses popups.

**Fix:** use `<SignIn mode="popup">`, or call `signIn({ mode: 'popup' })` first thing in a click handler.

## `signInSilent()` rejects with `login_required`

**Cause:** no MonoCloud session cookie reached the hidden iframe (not signed in at MonoCloud, or the browser blocks or partitions third-party cookies).

**Fix:** treat `MonoCloudOPError` as "show `<SignIn>`". Keep the app's own session fresh with `offline_access` + `getTokens()`, which needs no third-party cookies. Run silent sign-in once at startup, not on every `isAuthenticated` change — after a local sign-out it would sign the user straight back in.

## `getTokens()` rejects with `Session does not contain refresh token`

**Cause:** the token is missing or expiring (or `forceRefresh` was passed) and the session has no refresh token — `offline_access` wasn't granted.

**Fix:** `defaultAuthParams: { scopes: 'openid profile email offline_access' }`, enable offline access on the client, then sign in again.

## `<Protected :groups>` hides content from users who are in the group

**Cause:** `user` has no claim named `groups-claim` (default `groups`), the entries don't match by string / `id` / `name`, or `match-all-groups` requires every listed group.

**Fix:** inspect `useAuth().user` and set `groups-claim` to the claim that carries the groups. Pass the array with a binding (`:groups="['admin']"`); a plain `groups="admin"` is a string, which still counts as one group but triggers Vue's prop-type warning.

## `<Protected>` or `routeGuard()` "leaks" protected data

**Cause:** they only decide what renders and where navigation goes; the code ships in the bundle, and an API that doesn't check authorization serves whoever calls it.

**Fix:** enforce authorization in the API (`monocloud-auth-express` / `monocloud-auth-fastify` skills).

## `clientSecret` flagged in the bundle

**Cause:** `clientSecret` was passed to `createMonoCloud()`; every option goes to the browser client.

**Fix:** remove it and use a Single Page Application (public) client — PKCE is automatic with `responseType: 'code'`.

## APIs that don't exist

`MonoCloudAuthProvider`, `useUser`, `useSession`, `createAuth0`, `useAuth0`, `authGuard`, `createAuthGuard`, `loginWithRedirect`, `getAccessTokenSilently`, a `<RouterGuard>` component, and any `@monocloud/auth-vue/…` subpath are not exported. The real surface is `createMonoCloud()`, `useAuth()`, `useClient()`, `routeGuard()`, `<SignIn>`, `<SignUp>`, `<SignOut>`, `<Protected>`, `<ProcessCallback>` and `$monoCloud` — see [api-surface.md](api-surface.md).

## Diagnostic

```bash
node scripts/verify.js [project-dir]   # run from the skill folder
```

[`../scripts/verify.js`](../scripts/verify.js) fails when `@monocloud/auth-vue` is missing or the code imports names or subpaths the package doesn't export; it warns about Vue / vue-router versions outside the peer ranges, `routeGuard()` without vue-router, React / Next.js / Nuxt projects, a missing `createMonoCloud()` plugin, `autoProcessCallback: false` without `<ProcessCallback>` or `processCallback()`, `useClient().processCallback()`, popup sign-in in lifecycle hooks or watchers, placeholders, `clientSecret`, MonoCloud secrets in browser-exposed `.env*` variables, `MONOCLOUD_AUTH_*` variables (never read by this SDK), non-`VITE_` `import.meta.env` reads, `MemoryStorage` without vue-router or a `postCallback`, and token calls without `offline_access`.
