---
name: conventional-effect
description: Use when writing, refactoring, or reviewing Effect v4 TypeScript, especially composition, imports, type inference, domain modeling, missing values, and service boundaries.
---

# Conventional Effect

Follow project docs and checks, then consistent nearby code, then these
defaults. Use the installed Effect v4. Flag other majors before proceeding.
If unspecified, use the latest stable v4.

Consult the installed `effect` package's `AGENTS.md` and `ai-docs/` as needed
for version-specific APIs and patterns. Prefer this skill for style.

## Composition

- Call simple operations directly. Prefer pipelines to nested transformations.
  Keep steps in the function body, out of extra arguments to declaration
  or tracing helpers. To defer effectful callbacks until execution, put
  the pipeline inside the evaluation callback.
- Prefer data-last combinators and pipeable helpers (configuration first).
  Return a suitable combinator directly to preserve its accepted inputs.
- Replace functions that only forward input with `Function.compose` for
  two steps or `Function.flow` for three or more. Try type arguments on
  the first combinator before adding a parameter solely for inference.
- For concrete values or inputs worth naming or reusing, prefer
  `Function.pipe()` over `pipe()`. Use `.pipe()` sparingly when the value
  reads better first. Start arguments on the next line after `(`, even
  for one step. Keep one idea per line.
- Split pipelines by responsibility. Use generators when naming
  intermediate results clarifies dependencies or control flow.

## Imports and abstractions

- Prefer named imports from `effect` and module-qualified operations.
  Use namespace subpath imports when the build requires them.
- Look for an Effect primitive before a JavaScript API. Choose what
  expresses intent and composes naturally. Normalize inputs only when
  it simplifies later steps.
- Prefer existing optional operations for possibly absent results.
  Otherwise lift the precondition into `Option` and transform valid inputs.
  When only the present case needs work, compose without unwrapping.
  Branch explicitly when alternatives need distinct logic.

## Types and boundaries

- Infer callback parameters and return types, including exports. Annotate
  at the earliest point needed, then recheck downstream inference without
  redundant annotations.
- Prefer `Schema.Class` or `Schema.Opaque` to define a named domain type
  and runtime schema together. Infer incidental local shapes.
- Keep valid absence as a value. Fail where a caller requires a result.
  Use domain errors for distinct handling or useful context. Keep
  unexpected defects separate from expected failures.
- Group direct service lookups (`yield* Service`) at the start of each
  `Effect.gen` or `Effect.fn` generator body, before application work.
  Preserve provider scopes and behavior. Leave effects and resource
  acquisitions in place.
- Trace application and service operations where timing or failure matters.
  Leave small transformations, composition helpers, and callback adapters
  untraced by default. Isolate runtime dependencies at application boundaries.

## Verification and review

Check emitted signatures for widening or narrowing. Type-check valid
calls and confirm invalid inputs are rejected. Verify typed errors,
required services, and execution timing. For throw-only callbacks, check
when the defect surfaces and rule out spurious errors or requirements.

Preserve behavior unless asked to change it. Avoid unrelated edits.
Separate correctness issues, project convention violations, and optional
style suggestions. Explain each consequence.
