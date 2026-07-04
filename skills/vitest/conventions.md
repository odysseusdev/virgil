---
description: conventions for using Vitest as the test runner/framework for TypeScript libraries, CLIs, and backend services -- config, structuring, mocking, coverage, and CI; browser/component-rendering test concerns and CLI-specific subprocess-invocation testing are out of scope here.
---

# vitest

apply when writing or configuring unit/integration tests with Vitest for a TypeScript project; other skill files may cover subprocess-invocation testing for CLI output and dedicated browser/component-rendering test setups.

## config-basics

- put Vitest config in a dedicated `vitest.config.ts` using `defineConfig` from `vitest/config`; it takes priority over and merges with a `vite.config.ts` if both exist
- for a Vite-powered app, nest test config under the `test` key in `vite.config.ts` instead of adding a second config file, to avoid config drift between build and test
- set `test.environment` to `node` for libraries, CLIs, and backend services; reserve `jsdom`/`happy-dom` for code that touches DOM globals
- leave `test.globals` off (explicit `import { describe, it, expect } from 'vitest'`) by default; only set `globals: true` to match a Jest-derived codebase, and add `vitest/globals` to `tsconfig.json` `types` if you do
- override `test.include`/`test.exclude` only when the default `**/*.{test,spec}.{js,ts,jsx,tsx}` pattern doesn't match the project's layout; don't restate the default

## file-layout

- colocate test files next to the source they test (`src/foo.ts` beside `src/foo.test.ts`); this is the more common convention and keeps discoverability high
- use `.test.ts` for unit/integration tests and `.spec.ts` only if the project already uses that word elsewhere; don't mix both conventions in one repo
- reserve a top-level `tests/` (or `e2e/`) directory for cross-module integration or end-to-end suites that don't map to a single source file
- name test files after the module under test, not after the behaviour (`parser.test.ts`, not `handles-empty-input.test.ts`)

## structuring-tests

- group related cases with `describe`; use a bare `it`/`test` at the top level only for small, single-behaviour files
- use `beforeEach`/`afterEach` to reset mocks and fixtures between tests; never rely on test execution order for shared state
- use `test.each`/`it.each` for table-driven cases instead of copy-pasting near-identical tests with only the input changed
- name tests with a behaviour statement ("returns null for empty input"), not an implementation statement ("calls parseInt")
- keep one logical assertion focus per test; split a test that asserts unrelated behaviours into separate tests

## mocking

- use `vi.fn()` for standalone mock functions and `vi.spyOn(object, 'method')` to wrap and assert on an existing method while optionally preserving its implementation
- prefer dependency injection over `vi.mock` module mocking wherever the code under test can accept its collaborators as parameters; it avoids hoisting surprises and keeps tests explicit
- reach for `vi.mock('module-path', factory)` for third-party or hard-to-inject modules (`fs`, `fetch`, an SDK client); remember the call is hoisted above all imports by Vitest's static analysis
- never reference outer-scope variables inside a `vi.mock` factory; the hoisting means they aren't initialised yet — use `vi.hoisted()` to declare and initialise values the factory needs
- reset mock state with `vi.clearAllMocks()`/`vi.resetAllMocks()` in `afterEach` (or set `test.clearMocks`/`test.restoreMocks` in config) so mock call history never leaks between tests
- restore spied-on implementations with `vi.restoreAllMocks()` when a test's `vi.spyOn` call overrides real behaviour temporarily

## assertions

- use the standard `expect` matcher API (`toBe`, `toEqual`, `toStrictEqual`, `toContain`, `toThrow`, etc.); pick `toStrictEqual` over `toEqual` when `undefined` properties or prototype differences matter
- use asymmetric matchers (`expect.any()`, `expect.objectContaining()`, `expect.stringMatching()`) when only part of a value's shape matters, instead of asserting the entire object
- use snapshot testing (`toMatchSnapshot`/`toMatchInlineSnapshot`) only for stable, review-friendly output (CLI help text, generated markup, serialised config); commit snapshot files and review diffs on every change
- treat a snapshot that nobody reads before accepting as a smell; large, frequently-changing, or rarely-diffed snapshots erode confidence rather than adding it
- prefer explicit assertions (`toBe`, `toEqual`) over snapshots whenever the expected value is small enough to write out by hand

## async-testing

- `await` any assertion on a promise-returning call directly rather than asserting on the unresolved promise
- use `await expect(promise).resolves.toBe(value)` and `await expect(promise).rejects.toThrow(...)` for promise-based assertions instead of manual `try`/`catch` scaffolding
- always `await` (or `return`) an async test's assertions; an un-awaited rejected assertion inside an `async` test function passes silently
- set an explicit `timeout` on `it`/`test` only for genuinely slow operations; don't raise the global default to paper over a flaky or unbounded async call

## coverage-provider

- use the `v8` coverage provider as the default; it needs no source instrumentation, runs faster, and (since Vitest 3.2) its AST-based remapping matches Istanbul's reporting accuracy
- switch to the `istanbul` provider only when running on a non-V8 runtime (e.g. Bun, Deno), when a compliance policy mandates Istanbul specifically, or when tooling downstream depends on Istanbul's report format
- set `test.coverage.provider` explicitly in config rather than relying on the CLI flag alone, so local runs and CI stay consistent
- install the matching `@vitest/coverage-v8` or `@vitest/coverage-istanbul` package; Vitest does not bundle either by default

## coverage-thresholds

- configure `test.coverage.thresholds` with `lines`, `functions`, `branches`, `statements` as global minimums; a positive number is a minimum percentage, a negative number caps the count of uncovered items instead
- scope stricter thresholds to specific paths with glob keys under `thresholds` (e.g. `'src/critical/**': { lines: 95 }`); per-glob entries do not inherit unset metrics from the global block, so restate every metric you care about in the override
- use the `{ 100: true }` shorthand under a glob key to require full coverage for a specific critical path (e.g. a pricing or auth module) without forcing it repo-wide
- default the global threshold to 80% lines/statements/branches for a typical library or service; this matches common industry defaults and sits between Google's internal "commendable" (75%) and stricter tiers
- tune the number to the code's risk profile rather than treating it as gospel: CLIs and thin I/O/glue layers are reasonable at 60-70% (Google's "acceptable" tier), while critical business logic or shared libraries should push toward 90%+ ("exemplary")
- fail CI on a threshold miss but don't chase 100%; treat threshold changes as a deliberate, reviewed decision, not a ratchet applied without discussion

## ci-integration

- run `vitest run --coverage` in CI (never plain `vitest`, which defaults to watch mode); CI must run once and exit
- gate the pipeline on both test failures and threshold misses; a coverage drop below the configured threshold should fail the build the same way a failing assertion does
- use `lcov` and `json-summary` reporters in CI for tooling integration (PR coverage comments, badges, external dashboards); add them alongside the defaults rather than replacing local-friendly reporters
- use `html` and `text` reporters for local development, where a human is reading the output directly in a browser or terminal
- upload the `lcov.info` (or equivalent) artifact from CI if any external coverage service is used; don't regenerate coverage a second time downstream

## watch-and-ui

- use `vitest` (watch mode, the default when no CI env var is detected) during local development for fast feedback on file changes
- use `vitest run` for one-shot execution: CI, pre-commit hooks, and any script that must exit rather than hang
- reach for `vitest --ui` when debugging a failing suite interactively (inspecting module graphs, filtering by test name, viewing coverage inline); don't leave it running in CI
- scope watch mode to a subset of files (`vitest watch path/pattern`) when iterating on one module in a large suite, instead of re-running the whole project on every save

## coverage-theater

- treat 100% coverage as a warning sign, not a goal; it usually means trivial getters/setters and defensive branches are being tested for their own sake rather than for behaviour that matters
- assert on observable behaviour (return values, thrown errors, calls to injected collaborators) rather than on internal implementation details (private method call counts, internal state shape)
- don't write a test whose only purpose is moving a coverage number; every test should encode a behaviour someone could plausibly break
- skip exhaustive coverage of thin wrappers around well-tested third-party code (a one-line SDK call passthrough); cover the integration point once, not every branch inside the wrapper
- when a threshold miss is caused by genuinely untestable code (e.g. an unreachable defensive branch), mark it with a coverage ignore comment and a reason, rather than lowering the project-wide threshold
