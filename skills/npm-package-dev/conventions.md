---
description: conventions for authoring, building, versioning, and publishing an npm package written in TypeScript; apply for library package development, not CLI-specific tooling.
---

# npm package development

apply when authoring, building, or publishing an npm package written in TypeScript; a separate skill covers CLI-specific tooling.

## project-structure

- put all source files under `src/`; never publish directly from `src/`, always build to `dist/`
- use a single entry point (`src/index.ts`) that re-exports the package's public API; keep internal modules unexported
- for a single package, keep tests, source, and config at the repo root; do not introduce workspace tooling until more than one publishable package actually ships
- for a monorepo, use native workspace support (npm/pnpm/bun workspaces) and give each publishable package its own `package.json`, `tsconfig.json`, and build output
- never deep-import another package's internal (non-exported) modules across a monorepo boundary

## package-json

- define an `exports` map as the single source of truth for entry points; do not rely on `main` alone once `exports` is present
- for dual ESM/CJS packages, map both `import` and `require` conditions per entry, each with its own `types` condition listed first
- for ESM-only packages, omit `require` entirely and set `"type": "module"`
- keep `main`, `module`, and `types` as fallbacks for older tooling that ignores `exports`, pointing at the same build outputs
- set `files` to an explicit allowlist (e.g. `["dist"]`); never rely on `.npmignore` as the primary filter
- set `"sideEffects": false` unless the package genuinely has import-time side effects (polyfills, global CSS)
- set `engines.node` to a supported LTS major range (e.g. `"node": ">=20"`) matching what the build targets
- only add a `bin` field when the package ships an executable; point it at a built, shebanged file in `dist`, never at a `src` file

## build-tooling

- use tsup for bundling library output (esbuild-based, zero-config, emits ESM + CJS + `.d.ts` in one pass)
- use `tsc --noEmit` as a separate type-check step; no bundler replaces type-checking
- fall back to plain `tsc` (no bundler) only for simple, dependency-free packages that don't need bundling or dual-format output
- generate declaration files (`.d.ts`) for every published entry point; never publish JavaScript without matching types
- run the type-check step before the bundle step in the build script (e.g. `tsc --noEmit && tsup`)
- never hand-write or commit `dist/`; always generate it in CI and in the publish step

## typescript-config

- enable `strict` mode in every published package's `tsconfig.json`
- set `declaration: true` and `declarationMap: true` when using plain `tsc` for builds
- set `isolatedModules: true` so the codebase stays compatible with single-file transpilers (esbuild, swc)
- target the lowest ECMAScript version your `engines.node` range requires; never target a newer spec than your stated Node support
- in a monorepo, use TypeScript project references (`composite: true`, `references`) so each package builds and type-checks independently
- keep a separate `tsconfig.build.json` (excluding tests) from the `tsconfig.json` used by the editor and test runner

## versioning-and-releases

- follow semver strictly: patch for fixes, minor for backward-compatible additions, major for breaking changes
- use changesets to record intent-to-release alongside the PR that introduces the change; do not bump versions by hand
- derive changelogs from changesets or conventional-commit history; never hand-write a changelog entry after the fact
- land PRs with conventional-commit messages so automated tooling can classify changes correctly
- never publish a major version bump without a migration note in the changelog

## publishing

- run `npm publish --dry-run` before every real publish to confirm the tarball contents match `files`
- publish with `--provenance` from CI so consumers can verify build origin; requires npm CLI 9.5.0+
- prefer npm trusted publishing (OIDC) from CI over long-lived automation tokens; grant `id-token: write` in the workflow
- require 2FA, or staged-publish review, for any publish path not covered by trusted publishing
- inspect the packed tarball with `npm pack --dry-run` to confirm it excludes secrets, `.env` files, and test fixtures
- never commit or publish credentials, `.npmrc` tokens, or `.env` files; keep them in `.gitignore` and out of `files`

## testing

- co-locate unit tests next to the source they test (e.g. `src/foo.test.ts` beside `src/foo.ts`)
- exclude test files from the published build via `files` and `tsconfig.build.json`
- run the full test suite in CI on every PR and again before the release/publish step
- smoke-test the built output (not just source) in CI before publishing, to catch bundling or `exports` map mistakes
- gate the release workflow on tests passing; never let a publish step run after a failed test job

## package-manager

- prefer bun for new packages; fall back to npm, then pnpm, then yarn, in that order
- always defer to the package manager already in use in the project (detect via lockfile) over personal preference
- commit exactly one lockfile per package; never let multiple lockfiles (`bun.lock`, `package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`) coexist
- use the package manager's native workspace feature for monorepos rather than introducing a separate workspace tool
