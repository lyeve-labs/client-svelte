# Contributing to `@lyeve-labs/client-svelte`

## Quick start

```bash
git clone https://github.com/lyeve-labs/client-svelte.git
cd client-svelte
pnpm install
pnpm test         # verify everything works
```

You'll need:

- **Node 26.15.1**, the version `mise.toml` pins and the CI workflow names
- **pnpm 11.25.0** (the `packageManager` field pins it)

pnpm is the only package manager for working on this repository. The published
package still supports Node 24 or newer, installed with any package manager.

## Repository layout

```
src/
  index.ts           # public API (re-exports)
  index.svelte.ts    # Svelte 5 entry point
  runes.svelte.ts    # createCmsClient, createAsyncStore, createMutation, createAuthStore
  ambient.d.ts       # type declarations
tests/               # vitest test suite
```

## Coding conventions

- TypeScript everywhere. No plain `.js` files.
- **Svelte 5 only.** Use runes (`$state`, `$derived`). No `writable()`, no `$:`.
- One export entry point via `src/index.ts`. Don't deep-import internals.
- Tests live in `tests/`, named `*.test.ts`.
- Run `pnpm format` before committing. `pnpm format:check` fails otherwise.

## Verifying changes

Before pushing:

```bash
pnpm check          # type-check
pnpm test           # vitest
pnpm format:check   # prettier
pnpm build          # ensure tsup + publint pass
```

The CI workflow names the same set, but Actions is turned off for this
repository, so a pull request shows no checks. Run them yourself before review.

## Branches

Two permanent branches. Both take merge commits only, never a squash or rebase
merge:

- **`dev`** is integration and always deployable to staging. Every change starts
  here: branch off `dev`, open a PR back into `dev`.
- **`main`** is production and carries the release tags.

Branch names are `<type>/<slug>`, where type is one of `feat` `fix` `hotfix`
`chore` `docs` `refactor` `perf` `test` `ci`. Rebase onto `dev` rather than
merging `dev` into your branch. Only a hotfix branches off `main`, and it must
be merged back into `dev` afterwards.

One logical change per branch.

## Commits

We use Conventional Commits:

- `feat: add X rune`
- `fix: handle null response in Y`
- `chore: bump dependencies`
- `docs: update README example`

One logical change per commit. Tidy a noisy branch into clean commits before
review, because the pull request lands as a merge commit.

## Releases

Maintainers cut releases. A release moves the `[Unreleased]` changelog section
under the new version and bumps `package.json` in the same commit. It reaches
`main` through a release pull request cut from `dev`, and the merge on `main`
is tagged `v<version>`. `pnpm build` fails when the changelog and `package.json`
name different versions. The package is published to npm from the tag by hand,
because the CI workflow has no publish step.

## Questions

Open an issue with the feature request form and say what you tried.
