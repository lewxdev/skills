---
name: conventional-effect
description: Use when writing or reviewing Effect v4 TypeScript, especially pipelines, generators, imports, collection types, and missing values.
---

# Conventional Effect

Follow the project’s documented conventions and configured checks first. Where they leave a choice open, follow consistent patterns in nearby code. Otherwise, use the defaults below. No formatter, linter, or language service is required to use this skill

## Composition

- Prefer `Function.pipe` for short transformations, with data-last Effect combinators when they fit. Use `.pipe()` sparingly, when starting from the value reads more naturally
- In either form, start the arguments on the next line after `(`, even for one step. Keep one idea per line. Put custom logic inside a combinator such as `Effect.map(format)` rather than adding free-standing functions or values as steps
- Split a pipeline when it starts doing multiple jobs, not when it hits a fixed number of steps. Use a generator when naming intermediate results makes dependencies clearer. A program entrypoint or service `make` can also be a natural place for `Effect.gen`, but neither requires it
- Prefer `Effect.fn("name")` for reusable operations worth tracing and `Effect.fnUntraced` when a span adds no value. A plain function returning a clear pipeline is fine. Keep pipelines visible instead of passing extra pipeline arguments to `Effect.fn`

```ts
import { Array, Effect, Function } from "effect"

const displayNames = Function.pipe(
  Effect.succeed(Array.make("Aster", "Rowan")),
  Effect.map(Array.join(", ")),
)
```

## Types and APIs

- Prefer named imports from `effect` in applications. Use namespace subpath imports such as `import * as Effect from "effect/Effect"` when the build needs them
- Let local and pipeline return types infer. Specify the success, error, and requirements types where a boundary needs a stable contract, unless an existing interface already states it
- Look for the Effect primitive before reaching for a standard JavaScript API: `Array`, `HashMap`, `Option`, or `Tuple` when they fit. Use a tuple for a fixed positional result and an array for a variable-length result
- Keep shared code on portable Effect services. Isolate runtime-specific imports in the project’s adapter or entrypoint; follow its layout rather than requiring a particular directory or filename
- Use a ternary for a simple binary return when no Effect combinator makes it clearer. Don’t unwrap an Effect value just to force a ternary

## Missing values

Keep an ordinary missing lookup as `Option`; absence may be a valid result, not an error

If absence must fail, use `Effect.fromOption`, which defaults to `Cause.NoSuchElementError`. Add a custom error only when the caller needs different handling or useful domain context
