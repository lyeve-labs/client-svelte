# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-12-21

### Changed

- **Breaking:** `createAsyncStore` and `createMutation` keep `data` as the object the server answered with, replaced on each answer and no longer deeply reactive. A long list no longer pays a proxy per row. A change made inside `data` no longer updates the markup, so refetch or run the mutation again instead.

### Fixed

- A late answer from an older `createAsyncStore` fetch no longer overwrites a newer one. Only the newest fetch sets `data`, `error` and `loading`.

## [0.1.10] - 2026-10-22

### Changed

- The package is developed, tested and built on Node 26.12.1 with pnpm 11.25.0 only. It still supports Node 24 or later and any package manager for the people who install it, and its built output is unchanged.

### Security

- The development tools moved past every advisory pnpm audit reported, vitest and Vite among them. None of them ships in the package.

## [0.1.9] - 2026-10-01

### Fixed

- `createAuthStore` reports `isAuthenticated` as true once `load()` has
  restored a user from the session cookie. It used to read only the token,
  which a cookie session never sets, so a restored session read as signed out.

- The README documents `createMutation`, gives `setUser` its real signature
  (`(user, token | null)`), names `runes.svelte.ts` in the layout, and says what
  `load()` restores: it sets `user` from `/api/admin/auth/me` and no token.
  The Node floor reads 24.

## [0.1.8] - 2026-09-12

### Fixed

- The package manifest carries `repository`, `homepage` and `bugs`, so the npm
  page links back to the source and the issue tracker. It published with none
  of the three, which left a reader on npm with no way back to the code.

### Changed

- The declared Node floor is 24. Continuous integration has run on Node 24 for
  some time and the manifest still said 20, which described a runtime nothing
  was tested against. Node 22 consumers are no longer within the declared
  range.
- `prepublishOnly` runs the build, so a publish cannot skip the package lint,
  the dist check or the version check. All three ran only from the build
  script before, and a bare publish uploaded whatever `dist` happened to hold.
  The version check refuses when `package.json` and the CHANGELOG head name
  different versions.

## [0.1.7] - 2026-09-09

### Changed

- Documentation and shipped strings no longer carry em dashes, unicode
  ellipses or unicode bullets. Where a string is an error or a log line the
  wording changed and nothing else: status codes, machine-readable error codes
  and behavior are untouched, so a client matching on a code is unaffected.
- An elision inside a code span now uses three ASCII periods, so a reader who
  copies one gets something their tool accepts.

## [0.1.6] - 2026-09-07

### Fixed

- The published bundles shipped Svelte runes uncompiled. `dist/index.js` and
  `dist/index.cjs` each carried seven raw `$state(...)` calls and threw
  `ReferenceError: $state is not defined` on a consumer's first import, so only
  the `svelte` export condition worked, where the consumer's own compiler
  handled the file. `.svelte.ts` modules now go through Svelte's
  `compileModule` at build time and both entries load and run under plain node.
  Svelte is already a peer dependency, so the compiled output needs nothing a
  consumer does not already have.
- The test suite stripped the runes with a regex before loading the source, so
  it exercised a rewrite rather than the artifact. It compiles them now, and
  the cases run against real reactivity.

## [0.1.5] - 2026-09-02

### Changed

- CONTRIBUTING documents the branch model. It covered commits and releases but never said which branch a change starts from: work branches off `dev` and the PR goes back into `dev`, while `main` takes merges and carries the release tags.

## [0.1.4] - 2026-08-12

### Changed

- Move to node 24 and pnpm 10.33.4.
- Build against client 0.3.0, and raise the `@lyeve-labs/client` peer floor to
  0.2.1. The previous floor allowed 0.1.x, which was never published to the registry.

### Fixed

- Point the README, contributing guide, and security policy at the published
  `@lyeve-labs` scope. They still named the retired `@lyeve/cms-*` packages, so
  every documented install command resolved to a package that does not exist.

## [0.1.3] - 2026-08-04

### Fixed

- Compile the rune store by naming it `runes.svelte.ts` so the Svelte compiler processes it.
- Split the `types` export condition so TypeScript resolves `.d.ts` under `import` and `.d.cts` under `require`.

## [0.1.2] - 2026-07-28

Published with no user-facing changes; repository tooling only.

## [0.1.1] - 2026-07-24

### Fixed

- Removed `svelte/compiler` `compileModule` plugin from tsup config, which broke on TypeScript generics. Runes are now handled by SvelteKit's compiler via the `svelte` export condition, not tsup.
- `createAuthStore` now exposes `setUser`/`clear`/`load` methods instead of `login`/`logout` (the old methods implied an HTTP call the store doesn't make).
- README and CHANGELOG updated to match the actual API.

## [0.1.0] - 2026-07-23

### Added

- Initial release.
- `createCmsClient` - factory for an `HttpClient` with base URL and dynamic request headers.
- `createAsyncStore` - generic reactive async data store using the `$state` rune (loading, data, error, refetch).
- `createAuthStore` - auth state store with `setUser`, `clear`, and `load` (session restore).
