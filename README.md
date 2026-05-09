# What To Know in JavaScript (2026)

A practical, developer-focused overview of what’s new in JavaScript right now (ES2025), what’s landing next (ES2026), and the ecosystem/tooling shifts you’ll likely run into in 2026.

---

## New in the language (ES2025)

### Iterator Helpers (lazy `.map()`/`.filter()`/`.take()` on iterators)

Iterator helpers let you transform data **lazily** (without building intermediate arrays) and **stop early** (e.g., `.take(10)`), which can be a big performance win for large or infinite sequences.

Conceptually:

```js
// PSEUDO-STYLE (shape varies by implementation/support):
// values() returns an iterator; helpers can chain lazily.
const it = new Set([1, 2, 3, 4, 5])
  .values()
  .filter((n) => n % 2 === 1)
  .map((n) => n * 10)
  .take(2);

// Consume iterator
console.log(Array.from(it)); // [10, 30]
```

Why you care:

- **Less memory**: no extra arrays for each step.
- **Early exit**: `.take(n)` stops work once it has enough.
- **Fits streaming**: iterators are natural for pipelines.

If you don’t have iterator helpers available, a generator is a decent fallback:

```js
function* map(iterable, fn) {
  for (const x of iterable) yield fn(x);
}

function* filter(iterable, pred) {
  for (const x of iterable) if (pred(x)) yield x;
}

function* take(iterable, n) {
  let i = 0;
  for (const x of iterable) {
    if (i++ >= n) return;
    yield x;
  }
}

const pipeline = take(
  map(
    filter([1, 2, 3, 4, 5], (n) => n % 2),
    (n) => n * 10,
  ),
  2,
);
console.log([...pipeline]); // [10, 30]
```

---

### New `Set` methods (math + relationship checks)

Modern `Set` now has built-in set math:

- `intersection`
- `union`
- `difference`
- `symmetricDifference`

And relationships:

- `isSubsetOf`
- `isSupersetOf`
- `isDisjointFrom`

Example:

```js
const a = new Set([1, 2, 3]);
const b = new Set([3, 4, 5]);

console.log(a.union(b)); // Set {1,2,3,4,5}
console.log(a.intersection(b)); // Set {3}
console.log(a.difference(b)); // Set {1,2}
console.log(a.symmetricDifference(b)); // Set {1,2,4,5}

console.log(new Set([1, 2]).isSubsetOf(a)); // true
console.log(a.isSupersetOf(new Set([2]))); // true
console.log(a.isDisjointFrom(new Set([9]))); // true
```

Why you care:

- Fewer utility helpers and less “convert to arrays, do stuff, convert back”.
- Clearer intent and fewer bugs in permission/feature-flag logic.

---

### RegExp upgrades

#### `RegExp.escape()` (safe user input → regex)

Turning user input into a regex is error-prone; special characters can break your pattern or cause security issues. `RegExp.escape()` escapes a string so it matches literally.

```js
const userInput = "hello.*(world)?";
const safe = RegExp.escape(userInput);

const re = new RegExp(`^${safe}$`);
console.log(re.test("hello.*(world)?")); // true
console.log(re.test("helloXworld")); // false
```

Fallback if you don’t have `RegExp.escape()` yet:

```js
function escapeRegex(s) {
  return s.replace(/[.*+?^${}()|[\]\\]/g, "\\$&");
}
```

#### Inline flag modifiers (apply flags to _part_ of a regex)

Inline modifiers let you scope flags (like case-insensitive) to only a portion of the pattern. This improves correctness when only part of your match should be case-insensitive.

```js
// Example idea: "ID:" is case-insensitive, but the value must be strict.
// Shape varies by engine; conceptually:
//   (?i:ID:) makes that group case-insensitive.
const re = /(?i:ID:)[A-Z]{3}-\d{4}/;

console.log("id:ABC-1234".match(re)?.[0]); // "id:ABC-1234"
console.log("id:abc-1234".match(re)); // null (value is strict)
```

---

### `Promise.try()` (normalize sync throws + async rejects)

You often want “run something and handle errors the same way,” whether the function throws synchronously or returns a rejected promise. `Promise.try()` wraps that pattern.

```js
function mightThrowOrReject(mode) {
  if (mode === "throw") throw new Error("sync boom");
  if (mode === "reject") return Promise.reject(new Error("async boom"));
  return "ok";
}

await Promise.try(() => mightThrowOrReject("throw"))
  .then((v) => console.log("value:", v))
  .catch((err) => console.error("caught:", err.message));
```

Before `Promise.try()`, you’d typically do:

```js
await (async () => mightThrowOrReject("throw"))().catch(/*...*/);
// or Promise.resolve().then(() => mightThrowOrReject(...)).catch(...)
```

---

### Import attributes (`import ... with { type: ... }`)

Import attributes help runtimes/bundlers understand _what_ you’re importing (JSON, CSS, etc.) and apply correct handling.

#### JSON imports

```js
import config from "./config.json" with { type: "json" };
console.log(config);
```

Important cautions:

- Ensure your runtime/bundler supports it.
- Treat imported JSON as **data**, not code; validate it if it’s untrusted.

#### CSS as a module script (nice with Web Components + `adoptedStyleSheets`)

```js
import sheet from "./button.css" with { type: "css" };

class FancyButton extends HTMLElement {
  constructor() {
    super();
    const root = this.attachShadow({ mode: "open" });
    root.adoptedStyleSheets = [sheet];
    root.innerHTML = `<button part="button"><slot></slot></button>`;
  }
}

customElements.define("fancy-button", FancyButton);
```

Why you care:

- Cleaner component-scoped styling without string-in-JS hacks.
- Plays well with modern Web Components.

---

## Expected mid‑2026 (ES2026)

### Temporal API (dates/times are good now)

`Temporal` provides modern date/time primitives:

- Time zones done properly
- Safer date math
- Clear separation between “a date” vs “a time” vs “a moment”

Example (conceptual, once Temporal is available):

```js
// A specific moment in time
const instant = Temporal.Instant.from("2026-05-08T12:00:00Z");

// Convert to a time zone
const zdt = instant.toZonedDateTimeISO("Asia/Tehran");
console.log(zdt.toString());

// Add time safely
const later = zdt.add({ days: 7, hours: 3 });
console.log(later.toString());
```

Why you care:

- Far fewer “DST bugs” and library bloat.
- Cleaner comparisons and arithmetic than `Date`.

---

### Explicit Resource Management (cleanup you can trust)

This introduces a standardized way to reliably clean up resources:

- `using` (block-scoped disposal)
- `Symbol.dispose` / `Symbol.asyncDispose`
- `DisposableStack` / `AsyncDisposableStack`

Synchronous disposable:

```js
class FileHandle {
  constructor(path) {
    this.path = path;
    console.log("open", path);
  }
  [Symbol.dispose]() {
    console.log("close", this.path);
  }
}

{
  using fh = new FileHandle("./data.txt");
  // do work
}
// automatically closed here
```

Async disposable example:

```js
class Conn {
  async query(sql) {
    return `result for ${sql}`;
  }
  async [Symbol.asyncDispose]() {
    /* close connection */
  }
}

{
  await using c = new Conn();
  console.log(await c.query("select 1"));
}
```

Why you care:

- Cleanup becomes reliable and readable (less “forgot to close in error path”).
- Great for connections, locks, temp dirs, subscriptions, etc.

---

### `Array.fromAsync()` and iterator sequencing (e.g. `Iterator.concat()`)

When you have an async iterable (streams, paged APIs, queues), `Array.fromAsync()` collects values into an array without manual loops.

```js
async function* getPages() {
  yield 1;
  yield 2;
  yield 3;
}

const pages = await Array.fromAsync(getPages());
console.log(pages); // [1,2,3]
```

Sequencing helpers like `Iterator.concat()` make it easier to chain sources:

```js
// Conceptual example
const all = Iterator.concat([1, 2], new Set([3, 4]).values());
console.log(Array.from(all)); // [1,2,3,4]
```

---

### `Error.isError()` (reliable Error detection across realms)

Cross-realm scenarios (iframes, workers) can break `instanceof Error`. `Error.isError()` provides a reliable check.

```js
try {
  throw new TypeError("bad");
} catch (e) {
  console.log(Error.isError(e)); // true
}
```

---

### Base64/Hex helpers for bytes (e.g. `Uint8Array.prototype.toBase64()`)

When working with crypto, files, binary protocols, or web auth, you frequently convert bytes to base64/hex.

Conceptual usage:

```js
const bytes = new Uint8Array([104, 105]); // "hi"
console.log(bytes.toHex()); // "6869"
console.log(bytes.toBase64()); // "aGk="
```

Until that’s everywhere, common fallbacks include `Buffer` in Node:

```js
const bytes = new Uint8Array([104, 105]);
console.log(Buffer.from(bytes).toString("hex")); // "6869"
console.log(Buffer.from(bytes).toString("base64")); // "aGk="
```

---

## Ecosystem / tooling notes (2026 reality check)

### React 19

Key ideas you’ll hear about:

- **React Server Components (RSC)**: components rendered on the server, streamed to the client.
- **Server Actions**: server-side mutations invoked from the UI.
- **React Compiler**: automatic memoization/optimization in some cases.

Security note:

- Treat server features as **backend endpoints**: validate input, enforce authz, protect against CSRF, audit logs, rate-limit, etc.

---

### Vue (3.6 alpha + “Vapor Mode”)

Perf-focused direction; evaluate for:

- cold-start / runtime cost improvements
- compatibility with your component patterns and tooling

---

### Svelte v5 (Runes)

Runes represent a significant reactivity model shift. If you’re migrating:

- plan time for refactors
- keep an eye on ecosystem library compatibility

---

### Runtimes: Node, Bun, Deno — and “Node runs `.ts`”

Node remains the default runtime in most production environments. Bun/Deno are viable options depending on:

- performance goals
- built-in tooling expectations
- platform support constraints

“Node can run `.ts` natively” (type-stripping) means:

- TypeScript types can be removed at runtime
- It’s not a full TS typechecker; you still want `tsc` (or equivalent) in CI

Practical guidance:

- Keep `tsc --noEmit` (or TS build) as a correctness gate.
- Verify source maps and ESM/CJS behavior for your stack.

---

### Build tools: Vite, Next.js + Turbopack

General trend:

- **Vite** is a default for many app stacks (fast dev server, sensible defaults).
- Newer Next versions aim for faster dev/build using **Turbopack** by default.

If build tooling is a pain point, optimize in this order:

- dependency graph size
- number of transforms/plugins
- unnecessary polyfills/transpilation for modern targets

---

### TypeScript: v6, and v7 expected mid‑2026 (Go-based compiler)

Trends that matter day-to-day:

- **Faster tooling** (typechecking/language service) can change CI and editor responsiveness.
- Potential shifts toward **stricter defaults**.

Upgrade strategy:

- Turn on strictness incrementally (or per-package) if your codebase is large.
- Pin versions in CI and roll out with a migration doc.

---

### Testing: Vitest + Playwright

Common split:

- **Vitest**: unit/integration tests close to your modules.
- **Playwright**: end-to-end tests (browser automation).

Keep E2E suites healthy by:

- limiting to critical paths
- using stable selectors
- running in CI with proper tracing on failures

---

### npm supply-chain security: assume dependencies can betray you

Practical steps:

- lockfiles in version control
- review new/updated dependencies
- use provenance where possible
- consider scanners like Socket or similar tooling

Example: enforce `npm` audit in CI (baseline, not perfect):

```bash
npm audit --audit-level=high
```

---

## Quick checklist for 2026 JavaScript developers

- Prefer **iterators + lazy pipelines** for big data flows; avoid intermediate arrays when it matters.
- Use **Set math** for permissions/feature flags/ID sets.
- Escape user input with **`RegExp.escape()`** (or a safe fallback) before building regexes.
- Normalize error handling with **`Promise.try()`** when adopting it.
- Track **Temporal** adoption; it’s a big simplifier once available everywhere you target.
- Adopt **resource management** patterns for cleanup-heavy code (DB, files, locks, subscriptions).
- Keep CI on for typechecking even if runtimes can execute `.ts` via type-stripping.
- Treat supply-chain security as a first-class concern.

---

## Syllabus (What To Know in JavaScript — 2026)

This syllabus is designed as a practical short course. Adjust pacing based on your audience and runtime targets.

### Module 0 — Setup + baseline (30–45 min)

- **Goals**: Align on environments (Node/browsers), ESM vs CJS, and how to check feature support.
- **Hands-on**:
  - Create a small sandbox project.
  - Verify runtime version and module mode (ESM) and establish a quick “feature check” workflow.

### Module 1 — ES2025: Iteration pipelines without intermediate arrays (60–90 min)

- **Topics**: Iterators, lazy evaluation, early termination (`take`), pipeline composition.
- **Hands-on**:
  - Convert an “array-heavy” data pipeline into an iterator pipeline.
  - Add an early-stop requirement (“first 10 matches”) and measure work avoided.

### Module 2 — ES2025: `Set` math + relationship checks (45–60 min)

- **Topics**: `union`, `intersection`, `difference`, `symmetricDifference`, subset/superset/disjoint checks.
- **Hands-on**:
  - Model feature flags/permissions as sets and replace ad-hoc logic with set operations.
  - Write 3 small scenarios (allowlist/denylist/overlap) and validate outcomes.

### Module 3 — ES2025: Safer regex work (45–75 min)

- **Topics**: `RegExp.escape()`, scoped/inline modifiers (when supported), building safe search patterns.
- **Hands-on**:
  - Build a “search highlights” regex from user input safely.
  - Add unit tests for tricky inputs (e.g. `.*`, `()`, `[]`, backslashes).

### Module 4 — ES2025: `Promise.try()` and unified error handling (30–45 min)

- **Topics**: Sync throw vs async reject, normalizing error paths, ergonomic `.catch()` flows.
- **Hands-on**:
  - Refactor a mixed sync/async API wrapper to a single `Promise.try()` entry point.
  - Add a standardized error envelope for logs and UI.

### Module 5 — ES2025: Import attributes (JSON + CSS) (45–75 min)

- **Topics**: `import ... with { type: ... }`, JSON imports, CSS module scripts, `adoptedStyleSheets`, Web Components integration.
- **Hands-on**:
  - Import a JSON config safely and validate it.
  - Create a Web Component and attach styles via `adoptedStyleSheets`.

### Module 6 — ES2026: Temporal mental model + migration strategy (75–120 min)

- **Topics**: Instants vs dates vs zoned times, time zone correctness, date math, comparisons.
- **Hands-on**:
  - Replace a buggy `Date`-based “schedule across time zones” function with `Temporal`.
  - Add regression tests around DST boundaries and locale changes.

### Module 7 — ES2026: Explicit Resource Management (60–90 min)

- **Topics**: `using`, `Symbol.dispose`, `Symbol.asyncDispose`, `DisposableStack`.
- **Hands-on**:
  - Wrap cleanup for a resource (file handle, temp dir, DB connection, subscription) using `using`.
  - Add a failure-path test to prove cleanup happens on exceptions.

### Module 8 — ES2026: Async iteration ergonomics + sequencing (45–75 min)

- **Topics**: `Array.fromAsync()`, async iterables, sequencing utilities (e.g. `Iterator.concat()`).
- **Hands-on**:
  - Consume a paginated async generator with `Array.fromAsync()`.
  - Merge multiple sources in order and validate output determinism.

### Module 9 — ES2026: Platform primitives (30–45 min)

- **Topics**: `Error.isError()`, base64/hex helpers for bytes, cross-realm correctness.
- **Hands-on**:
  - Harden an error boundary/logger to correctly detect errors across realms.
  - Encode/decode bytes for a token or binary payload.

### Module 10 — 2026 tooling landscape + security hygiene (60–90 min)

- **Topics**: React 19 direction (RSC/Actions/Compiler), Vue/Svelte shifts, runtimes (Node/Bun/Deno), TS compiler changes, Vitest/Playwright roles, supply-chain risk.
- **Hands-on**:
  - Add a minimal CI checklist: typecheck, tests, audit, and dependency review gates.
  - Threat-model a “server feature” (e.g. server action) as if it were a backend endpoint.
