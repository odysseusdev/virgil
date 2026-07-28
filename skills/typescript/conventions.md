---
description: conventions for writing TypeScript code covering declarations, naming, types, functions, comments, and modules; treat these as fallbacks when no project-level config exists.
---

# typescript conventions

apply when writing TypeScript code in any project. defer to project-level config (eslint, prettier, tsconfig, editorconfig) over these rules when a conflict exists.

## tooling

- treat these conventions as fallbacks only. always defer to project-level config (editorconfig, prettier, eslint, tsconfig) when one exists
- enable `strict` mode in `tsconfig.json`
- use kebab-case for all filenames

## naming

- use camelCase for variables and functions
- use PascalCase for types, interfaces, and classes
- use full descriptive names; never use abbreviations, acronyms, or single-letter identifiers
- use descriptive names for generic type parameters; never use single letters (e.g. `TItem` not `T`)

## variables

- use `const` for all declarations; use `let` only when reassignment is required; never use `var`
- prefer spread over mutating array methods (`push`, `pop`, `shift`, `splice`, etc.)
- use `as const` to narrow literal types on object and array literals

## types

- use `type` over `interface` unless you need declaration merging or `implements`
- use `Type[]` syntax over `Array<Type>` for array types
- prefer `unknown` over `any`; narrow explicitly before use
- avoid `enum`. use a `const` object and derive the union with `typeof` and `[keyof typeof]`
- write explicit return types on all exported functions

## functions

- use the `function` keyword for named functions. use arrow functions only for callbacks and anonymous expressions
- use explicit parameter types on all function signatures; never rely on inferred parameter types
- prefer `async`/`await` over promise chains

## comments

- write JSDoc comments on all exported functions and types; always include `@param` and `@returns` tags
- use `@example` blocks in JSDoc when usage is non-obvious
- use inline comments only when the logic cannot be easily inferred from the code itself

## modules

- use ES module `import`/`export` syntax; never use CommonJS `require` or `module.exports`
- prefer named exports over default exports. use default exports only when the framework requires it
- create an `index.ts` barrel file to define a module's public API surface
- use path aliases for imports; avoid deep relative paths (three or more `..` segments is a smell)
