---
description: conventions for building command-line interface tools with TypeScript/Node -- bin setup, argument parsing, UX, error handling, distribution, and testing; package.json fields, build tooling, versioning, and publishing are covered by a separate skill.
---

# typescript cli dev

apply when building a CLI tool with TypeScript/Node; general npm packaging and publishing concerns (package.json fields, build tooling, versioning, publishing) are out of scope here.

## bin-setup

- declare the `bin` field in `package.json` as an object mapping command name to entry file path
- put `#!/usr/bin/env node` as the first line of the compiled entry file, with no blank line or BOM before it
- mark the entry file executable (`chmod +x`) as part of the build step, not manually
- point `bin` at the compiled JS output, never at a `.ts` source file
- keep the bin entry file thin; it should only wire up argument parsing and call into the real implementation

## framework-choice

- use commander for CLIs with fewer than twenty commands; it is zero-dependency and the default choice for published tools
- reach for yargs when the CLI needs deep subcommand nesting, built-in validation, or shell completion generation out of the box
- use clack (`@clack/prompts`) for interactive prompts (text input, select, confirm, spinner); it is not an argument parser, pair it with commander or yargs
- never hand-roll argument parsing with `process.argv` slicing; always use a parsing library
- keep interactive prompts skippable via flags so the CLI remains scriptable in non-TTY environments

## args-and-flags

- use consistent flag naming: kebab-case long flags (`--dry-run`), single-letter short aliases only for the most common flags
- always provide `-h`/`--help` and `-V`/`--version`; let the framework generate these rather than hand-writing them
- write help text for every command and every flag; never ship a command with an empty or missing description
- structure multi-purpose CLIs as subcommands (`tool <command> [options]`) rather than one command with many mode flags
- default destructive or irreversible flags to off; require an explicit opt-in flag (e.g. `--force`) to skip confirmation

## ux-and-output

- exit with code `0` on success and a non-zero code on failure; use distinct non-zero codes for distinct failure classes when it aids scripting
- write human-facing status and progress messages to stderr; write machine-consumable or pipeable output to stdout
- use picocolors for coloured output; reach for chalk only if the project already depends on it
- respect the `NO_COLOR` environment variable and a `--no-color` flag; never force colour when either is set
- provide a `--json` flag on commands whose output might be consumed by scripts; keep the human-readable format as the default
- use a spinner (e.g. from clack) for operations over roughly one second; never leave the terminal silent during long-running work

## error-handling

- never swallow a caught error silently; always print it or rethrow with added context
- print short, actionable error messages by default; tell the user what went wrong and what to do next
- hide raw stack traces from end users by default; print them only behind a `--debug` or `--verbose` flag
- catch errors at the top level of the entry file so an uncaught rejection never prints a raw Node stack trace to the user
- map known error types to specific exit codes and messages; let truly unexpected errors fall through to a generic "unexpected error, please report this" path

## distribution

- ensure the package works via `npx <package>` with no global install required for one-off use
- document global install (`npm install -g`) only as a convenience for repeat use, not as the primary usage path
- keep the published package's dependency tree minimal; every added dependency is a slower `npx` cold start
- consider single-binary bundling (e.g. via `pkg` or Node's built-in single-executable-application support) only when the target users cannot be assumed to have Node installed

## testing

- test CLI behaviour by invoking the built entry file as a subprocess and asserting on stdout, stderr, and exit code, not by importing internals
- use execa (or the Node `child_process` promise API) to invoke the CLI in tests and capture output and exit code together
- snapshot-test help text (`--help` output for the root command and each subcommand) so accidental wording or flag regressions are caught
- test both the success path and at least one representative failure path per command, asserting the exit code and the error message shown
- run CLI tests against the compiled output, not the TypeScript source, to catch build and shebang issues
- write these subprocess-invocation tests with Vitest (`describe`/`it`/`expect`) as the test runner of choice where possible; Vitest config, mocking, and coverage are covered by a separate skill

## config-files

- when a CLI supports a config file, use cosmiconfig (or an equivalent) rather than hand-rolling file discovery
- follow cosmiconfig's default resolution order: `package.json` property, `.<name>rc[.json|.yaml|.yml|.js|.ts|.cjs|.mjs]`, `.config/<name>rc*`, then `<name>.config.[js|ts|cjs|mjs]`
- stop at the first config file found; never silently merge configs from multiple directory levels
- let CLI flags always override config file values, and config file values always override built-in defaults
- validate config file contents and report a clear, actionable error naming the offending file and field on failure
