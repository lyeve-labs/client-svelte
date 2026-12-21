# @lyeve-labs/client-svelte

Svelte 5 reactive stores for the LyEve CMS API. Thin wrapper around
`@lyeve-labs/client` using Svelte 5 runes (`$state`).

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Svelte 5](https://img.shields.io/badge/svelte-5-ff3e00.svg)](https://svelte.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178c6.svg)](https://www.typescriptlang.org)

```bash
pnpm add @lyeve-labs/client @lyeve-labs/client-svelte @lyeve-labs/client-rest
```

```svelte
<script lang="ts">
  import { createCmsClient, createAsyncStore } from '@lyeve-labs/client-svelte';
  import { getSchemas } from '@lyeve-labs/client-rest';

  const client = createCmsClient({
    baseUrl: 'https://cms.example.com',
    getHeaders: () => ({ Authorization: `Bearer ${token}` }),
  });

  const schemas = createAsyncStore((c) => getSchemas(c), client);
</script>

{#if schemas.loading}
  <p>Loading...</p>
{:else if schemas.error}
  <p>Error: {schemas.error.message}</p>
{:else}
  <ul>
    {#each schemas.data ?? [] as schema}
      <li>{schema.name}</li>
    {/each}
  </ul>
{/if}

<button onclick={() => schemas.refetch()}>Reload</button>
```

`token` is the token your sign-in returned, as shown under
[Authentication](#authentication). The page shows "Loading..." and then one
item per schema. Reload fetches the list again.

No Provider needed. Create a client, pass it in, done.

---

## What's in the box

- **createCmsClient:** factory that returns a configured `HttpClient` with
  base URL and dynamic headers.
- **createAsyncStore:** reactive async data store built on `$state`. Returns
  `{ data, error, loading, refetch }`. All reactive, no boilerplate.
- **createMutation:** a mutation that runs on demand. Returns reactive
  `{ data, error, loading }` and a `run(vars)` trigger.
- **createAuthStore:** auth state store with reactive `user`, `token`, and
  `isAuthenticated`. `setUser` records a login, `clear` a logout, and `load`
  asks `/api/admin/auth/me` who the session cookie belongs to.
- **Svelte 5 native:** built on runes. No legacy stores, no `writable`.

## Requirements

- **Node 24** or newer
- **Svelte 5.0** or newer
- **[@lyeve-labs/client](https://www.npmjs.com/package/@lyeve-labs/client)** `>=0.2.1`

## Install

```bash
pnpm add @lyeve-labs/client @lyeve-labs/client-svelte
# or npm install @lyeve-labs/client @lyeve-labs/client-svelte
# or yarn add @lyeve-labs/client @lyeve-labs/client-svelte
```

The examples fetch through the REST helpers in `@lyeve-labs/client-rest`, which
ship separately. Leave it out if you pass a fetcher of your own.

## Use

### Authentication

1. Create the store from a client:
   `const auth = createAuthStore(client)`.
2. On sign-in, post the email and password to `/api/admin/auth/login`. The
   answer carries `user` and `token`. Pass both to `auth.setUser`.
3. On app start, call `auth.load()`. It restores the user from the session
   cookie, so a returning visitor reads as signed in. The client sends no
   credentials option, so the browser sends that cookie only when the page and
   the API share an origin.
4. On sign-out, call `auth.clear()`. It forgets the user on the page only.
   Post to `/api/admin/auth/logout` first to end the session on the server. A
   request signed in by the session cookie alone also sends the sign-in
   answer's `csrf_token` in the `X-CSRF-Token` header.

```svelte
<script lang="ts">
  import { createCmsClient, createAuthStore } from '@lyeve-labs/client-svelte';

  const client = createCmsClient({ baseUrl: 'https://cms.example.com' });
  const auth = createAuthStore(client);
  auth.load();

  async function handleLogin(e: SubmitEvent) {
    e.preventDefault();
    const data = new FormData(e.target as HTMLFormElement);
    const { user, token } = await client.post<{
      user: { id: string; email: string; roles: string[] };
      token: string;
    }>('/api/admin/auth/login', {
      email: data.get('email'),
      password: data.get('password'),
    });
    auth.setUser(user, token);
  }
</script>

{#if !auth.isAuthenticated}
  <form onsubmit={handleLogin}>
    <input type="email" name="email" required />
    <input type="password" name="password" required />
    <button type="submit">Log in</button>
  </form>
{:else}
  <p>Welcome, {auth.user?.email}</p>
  <button onclick={() => auth.clear()}>Log out</button>
{/if}
```

A wrong password makes `client.post` throw an `ApiError` with status 401.

## API

### createCmsClient(config)

```ts
function createCmsClient(config: {
  baseUrl?: string;
  getHeaders?: () => Record<string, string>;
}): HttpClient;
```

### createAsyncStore(fetcher, client)

```ts
function createAsyncStore<T>(
  fetcher: (client: HttpClient) => Promise<T>,
  client: HttpClient,
): {
  data: T | null;
  error: Error | null;
  loading: boolean;
  refetch: () => void;
};
```

All fields are reactive (`$state` rune). `data` is replaced on each answer and
is not deeply reactive. The store hands back the object the fetcher returned,
with no proxy. A change made inside it does not update the markup, so call
`refetch` to show new data. When fetches overlap, only the newest one sets the
state, so an older answer that arrives late is dropped.

### createMutation(mutator, client)

```ts
function createMutation<T, V>(
  mutator: (client: HttpClient, vars: V) => Promise<T>,
  client: HttpClient,
): {
  data: T | null;
  error: Error | null;
  loading: boolean;
  run: (vars: V) => Promise<T>;
};
```

The mutation does not fire until `run` is called. `run` rethrows the error
after recording it in `error`. As with `createAsyncStore`, `data` is replaced
on each answer and is not deeply reactive.

### createAuthStore(client)

```ts
interface AuthState {
  user: { id: string; email: string; roles: string[] } | null;
  token: string | null;
}

function createAuthStore(client: HttpClient): {
  user: AuthState["user"];
  token: string | null;
  isAuthenticated: boolean;
  setUser: (user: AuthState["user"], token: string | null) => void;
  clear: () => void;
  load: () => Promise<void>;
};
```

`isAuthenticated` is true while a user is known or a token is held. `load()`
fetches `/api/admin/auth/me` and sets `user` on success, so a session restored
from a cookie is authenticated even though the page holds no token.

## Local development

```bash
pnpm install            # install dependencies
pnpm test               # run unit tests
pnpm check              # type-check
pnpm build              # version check, tsup, publint, dist import check -> dist/
```

## Project layout

```
src/
  index.ts           # public API (re-exports)
  index.svelte.ts    # Svelte 5 entry point
  runes.svelte.ts    # createCmsClient, createAsyncStore, createMutation, createAuthStore
  ambient.d.ts       # type declarations
tests/               # vitest test suite
```

## Versioning

`@lyeve-labs/client-svelte` follows [SemVer](https://semver.org). While under `1.0`,
breaking changes bump the **minor** version. Additive changes bump the **patch**.
Every release is logged in [`CHANGELOG.md`](CHANGELOG.md).

## Contributing

Bug reports and feature requests are welcome. See
[`CONTRIBUTING.md`](CONTRIBUTING.md) for the development setup and conventions.

## License

MIT. See [`LICENSE`](LICENSE).
