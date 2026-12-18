# API surface — `@monocloud/auth-vue`

Verified against `@monocloud/auth-vue@0.1.2` (`monocloud/auth-js` @ `5a9d50b`).

Single entry point (`exports: { ".": … }`, ESM and CommonJS). There are no subpaths. It depends on an exact `@monocloud/auth-web-js` release; `vue` is a peer and `vue-router` an optional peer — the public typings never reference vue-router.

## Exports

| Kind | Exports |
| --- | --- |
| Plugin, composables, guard | `createMonoCloud`, `useAuth`, `useClient`, `routeGuard` |
| Components | `SignIn`, `SignUp`, `SignOut`, `Protected`, `ProcessCallback` |
| Vue types | `AuthState`, `MonoCloudAuth`, `MonoCloudPlugin`, `MonoCloudPluginOptions`, `GroupOptions`, `RouteGuardOptions`, `SignInProps`, `SignUpProps`, `SignOutProps`, `ProtectedComponentProps`, `ProtectedSlots`, `ProcessCallbackSlots` |
| Re-exported classes | `MonoCloudWebJSClient`, `LocalStorage`, `SessionStorage`, `MemoryStorage`, `MonoCloudAuthBaseError`, `MonoCloudJsError`, `MonoCloudOPError`, `MonoCloudValidationError`, `MonoCloudTokenError`, `MonoCloudHttpError` |
| Re-exported types | `MonoCloudWebJSClientOptions`, `DefaultAuthParams`, `Indicator`, `IStorage`, `SignInOptions`, `SignInSilentOptions`, `SignOutOptions`, `RefreshOptions`, `RefreshGrantOptions`, `GetTokensOptions`, `MonoCloudTokens`, `MonoCloudSession`, `MonoCloudUser`, `AccessToken`, `UserinfoResponse`, `IdTokenClaims`, `Address`, `Group`, `CallbackState`, `ApplicationState`, `PostCallback`, `OnSessionCreating`, `InteractionMode`, `AuthorizationParams`, `Authenticators`, `ClientAuthMethod`, `Prompt`, `DisplayOptions`, `ResponseTypes`, `ResponseModes`, `CodeChallengeMethod`, `SecurityAlgorithms`, `Jwk` |

- `AuthState` here is the Vue refs shape below — not the OIDC transaction `AuthState` (`state`, `nonce`, …) that `@monocloud/auth-web-js` exports.
- Import from `@monocloud/auth-web-js` instead (same release): `MonoCloudOidcClient`, `/utils` helpers such as `isUserInGroup`, the `SessionChangeListener` type, and lower-level types (`Jwks`, `IssuerMetadata`, `Tokens`, `CallbackParams`, …).
- Client options, method semantics, token selection, storage keys and error messages are documented in the `monocloud-web-js` skill ([api-surface](../../monocloud-web-js/references/api-surface.md)); they apply unchanged to the client the plugin builds.

## `createMonoCloud()`

```ts
function createMonoCloud(options: MonoCloudPluginOptions): MonoCloudPlugin;

interface MonoCloudPluginOptions extends MonoCloudWebJSClientOptions {
  autoProcessCallback?: boolean;   // default true
}
interface MonoCloudPlugin { install: (app: App) => void }   // used by app.use()
```

`app.use(createMonoCloud(options))`:

1. Builds one `MonoCloudWebJSClient` from the options without `autoProcessCallback`. Without a `postCallback` option it installs the [default below](#default-postcallback).
2. Subscribes once to `client.onSessionChange()`. Each value sets `session`, clears `error`, and sets `isLoading: false` unless a callback is being processed.
3. `app.provide()`s the wrapper for `useAuth`, `useClient`, `routeGuard` and the components, and sets `app.config.globalProperties.$monoCloud = readonly(auth)`.
4. With `autoProcessCallback`, calls `processCallback()` without awaiting it; a failure is logged with `console.error` and kept in `error`.

vue-router is looked up as `app.config.globalProperties.$router` when it's needed, so the router can be installed before or after the plugin.

## State and actions — `useAuth()` / `$monoCloud`

```ts
function useAuth(): MonoCloudAuth;

interface AuthState {
  isLoading: Readonly<Ref<boolean>>;
  isAuthenticated: Readonly<Ref<boolean>>;              // computed: !!session
  error: Readonly<Ref<Error | undefined>>;
  user: Readonly<Ref<MonoCloudUser | undefined>>;       // computed: session?.user
  session: Readonly<Ref<MonoCloudSession | undefined>>;
}

interface MonoCloudAuth extends AuthState {
  signIn: (signInOptions?: SignInOptions) => Promise<void>;
  signOut: (signOutOptions?: SignOutOptions) => Promise<void>;
  processCallback: () => Promise<void>;
  signInSilent: (signInSilentOptions?: SignInSilentOptions) => Promise<MonoCloudSession>;
  refreshSession: (refreshOptions?: RefreshOptions) => Promise<void>;
  refetchUserInfo: () => Promise<void>;
  getTokens: (options?: GetTokensOptions) => Promise<MonoCloudTokens>;
}

// Options API: this.$monoCloud: DeepReadonly<UnwrapNestedRefs<MonoCloudAuth>> — e.g. this.$monoCloud.isAuthenticated is a boolean
```

`isLoading` starts `true` and only ever goes to `false`:

- on a session value while no callback is being processed;
- when `processCallback()` settles, successfully or not;
- just before `postCallback` runs (so a guarded `returnUrl` doesn't deadlock).

`signIn` and `signOut` never change it — a popup sign-in doesn't show loading.

| Action | Behavior | On failure |
| --- | --- | --- |
| `signIn` | `client.signIn(options)`; clears `error` on success. While a callback is being processed, only the first call starts a sign-in. | sets `error`; resolves |
| `signOut` | `client.signOut(options)` | sets `error`; resolves |
| `processCallback` | `client.processCallback()` | sets `error`, marks the callback failed, removes the OAuth response parameters from the URL when no custom `postCallback` is set (not awaited), rethrows |
| `signInSilent`, `refreshSession`, `refetchUserInfo`, `getTokens` | the client's own methods | reject; state changes only through session writes |

Injection errors (`MonoCloudJsError`) — the caller is `useAuth()`, `useClient()`, `routeGuard()` or `<ProcessCallback />`; the other components report `useAuth()`:

- `useAuth() must be called inside setup() or app.runWithContext().`
- `useAuth() requires the MonoCloud plugin. Install it with app.use(createMonoCloud({ ... })).`

## `useClient()`

```ts
function useClient(): MonoCloudWebJSClient;
```

Returns the plugin's client. Session writes through it reach `useAuth()` via the subscription; `useAuth().processCallback()` should still be used for callbacks, because the raw `client.processCallback()` skips the error tracking `routeGuard()` relies on.

## `routeGuard()`

```ts
function routeGuard(options?: RouteGuardOptions): (to: { path: string; fullPath: string }) => Promise<boolean | string>;

interface GroupOptions {
  groups?: string[];
  groupsClaim?: string;     // default 'groups'
  matchAll?: boolean;       // default false (any of `groups`)
}
interface RouteGuardOptions extends GroupOptions, Omit<SignInOptions, 'mode' | 'returnUrl'> {
  onAccessDenied?: string;  // route path; omitted → cancel the navigation
}
```

Use the returned function as `beforeEnter`, or call it from `router.beforeEach()`. Per navigation:

1. Outside an injection context it throws `MonoCloudJsError: The guard returned by routeGuard() must be called synchronously inside a vue-router navigation guard, before any await.` (vue-router ≥ 4.2 runs guards inside `app.runWithContext()`). Without the plugin: the `requires the MonoCloud plugin` error.
2. Waits until `isLoading` is `false`.
3. "Denied" means `onAccessDenied` — unless its path (before `?` / `#`) equals `to.path`, which counts as unset — otherwise `false`.
4. Authenticated with a user: allowed when there are no `groups` or `isUserInGroup(user, groups, groupsClaim, matchAll)`; otherwise denied.
5. Otherwise, unless the callback failed and this is the router's first navigation, it awaits `signIn({ ...signInOptions, mode: 'redirect', returnUrl: to.fullPath })` — with the OAuth parameters stripped from `returnUrl` while a callback is being processed. It returns denied if `error` is set (the sign-in could not start, or the callback failed), else `false` (cancel; the browser is leaving for MonoCloud).

## Components

All are render-function components. The three buttons forward extra attributes and listeners to their `<button>`; `<Protected>` and `<ProcessCallback>` render only slot content, so attributes on them are dropped (Vue warns in development) — put classes on an element inside the slot.

```ts
interface SignInProps extends Omit<SignInOptions, 'signUp'> {}
interface SignUpProps extends Omit<SignInOptions, 'signUp' | 'authenticatorHint' | 'loginHint' | 'prompt'> {}
interface SignOutProps extends SignOutOptions {}
```

- `<SignIn>` → `<button type="button">` calling `useAuth().signIn({ ...props })`; default label `Sign In`.
- `<SignUp>` → `signIn({ ...props, signUp: true })`; default label `Sign Up`.
- `<SignOut>` → `signOut({ ...props })`; default label `Sign Out`. `federatedSignOut` defaults to `undefined` (client default); a bare attribute is `true`.
- A consumer `@click` runs alongside the action; `disabled`, `class`, `aria-*` reach the button. Errors land in `useAuth().error`.

```ts
interface ProtectedComponentProps {
  groups?: string[];
  groupsClaim?: string;        // default 'groups'
  matchAllGroups?: boolean;    // default false — not `matchAll`
}
interface ProtectedSlots {
  default?: () => VNodeChild;
  fallback?: () => VNodeChild;                                          // not authenticated
  'group-access-denied'?: (props: { user: MonoCloudUser }) => VNodeChild; // authenticated, groups not met
}
```

```
isLoading                      → nothing
!isAuthenticated || !user      → #fallback (or nothing)
!groups                        → default slot
isUserInGroup(user, groups, groupsClaim, matchAllGroups) ? default slot : #group-access-denied (or nothing)
```

`error` is not consulted. `isUserInGroup` compares each required group with the claim's entries — strings by equality, `{ id, name }` objects by `id` or `name`; an empty `groups` array allows everyone.

```ts
interface ProcessCallbackSlots {
  loading?: () => VNodeChild;
  error?: (props: { error: Error }) => VNodeChild;
  default?: () => VNodeChild;
}
```

`<ProcessCallback>` calls `useAuth().processCallback()` once, on mount, and renders `#loading`, then the default slot on success or `#error` on failure (nothing for an omitted slot). It never navigates.

## Default `postCallback`

Used when the options have no `postCallback`. The plugin first sets `isLoading: false`, then:

1. **Redirect callback** (`state.mode === 'redirect'` with a `state`): if neither the current URL nor the route it was redirected from carries OAuth response parameters, the user has navigated elsewhere — stop. Otherwise, with vue-router, wait for its first navigation and — if it succeeded — `router.replace()` the current route without them; then `history.replaceState()` the URL without them (keeping `history.state`).
2. Target = `state.returnUrl`; with vue-router, a redirect callback without one goes to `/` — for a sign-out only when `signOutPath` and `callbackPath` normalize to the same path. No target → stop.
3. Resolve the target against `appUrl` (or the page origin). Another origin → `console.warn('Ignoring returnUrl "…" because it resolves to a different origin than the application.')`, stop.
4. With vue-router: `router.replace(path)` for a redirect callback, `router.push(path)` otherwise (popup sign-in, popup sign-out, local sign-out — a silent sign-in has no `returnUrl`, so it never navigates); a rejected navigation is swallowed. Without vue-router: `window.location.assign(url)`.

A custom `postCallback` gets none of this — not even the URL cleanup — and runs after popup and silent sign-ins, popup sign-outs and local sign-outs too.

## Errors

Same classes as `@monocloud/auth-web-js`:

```ts
class MonoCloudAuthBaseError extends Error {
  readonly raw?: { status: number; statusText: string; headers: Record<string, string>; body: string };
}
class MonoCloudOPError extends MonoCloudAuthBaseError { error: string; errorDescription?: string } // message === error
class MonoCloudValidationError extends MonoCloudAuthBaseError {}
class MonoCloudTokenError extends MonoCloudAuthBaseError {
  readonly code: 'invalid_token' | 'inactive_token' | 'insufficient_scope' | 'insufficient_groups'; // browser: invalid_token | insufficient_scope
}
class MonoCloudHttpError extends MonoCloudAuthBaseError { get status(): number | undefined; get statusText(): string | undefined }
class MonoCloudJsError extends MonoCloudAuthBaseError {}
```

This package itself throws only `MonoCloudJsError`, for the injection and guard misuse above. Everything else comes from the underlying client.

## Scope of the SDK

- UI is limited to the three buttons and the two render gates — no modals or styling.
- `routeGuard()` always uses redirect sign-in (browsers block popups opened from a guard).
- Browser only: no server-side session access or SSR support.
- No access-token validation — APIs validate tokens themselves (`@monocloud/backend-node`).
