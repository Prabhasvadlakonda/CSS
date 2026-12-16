# D05 · JavaScript core — 12 sections · 150 concepts

> Load sections on demand. IDs are stable; never renumber.

## §1 Types, coercion, equality — 15

- `JS.01.01` **Primitive types** [P0] · Why: value semantics drive most bugs. Apply: string, number, bigint, boolean, undefined, null, symbol; objects are reference types. Fails: comparing two objects for equality of content.
- `JS.01.02` **typeof** [P1] · Why: quick runtime classification with gaps. Apply: `typeof null === "object"`, arrays are `"object"`; use `Array.isArray`. Fails: `typeof NaN === "number"` leading to bad validation.
- `JS.01.03` **Truthiness** [P0] · Why: empty values are everywhere. Apply: falsy = `false, 0, -0, 0n, "", null, undefined, NaN`. Fails: `if (count)` skipping a legitimate 0.
- `JS.01.04` **null vs undefined** [P0] · Why: intent and defaults differ. Apply: `undefined` = absent, `null` = deliberately empty; use `??` for defaults. Fails: `||` replacing 0 and "" with a fallback.
- `JS.01.05` **Implicit coercion** [P0] · Why: the source of surprising comparisons. Apply: prefer `===`; explicit `Number()`, `String()`, `Boolean()`. Fails: `"5" - 2 === 3` but `"5" + 2 === "52"`.
- `JS.01.06` **Equality algorithms** [P0] · Why: `==` has a 100-line spec. Apply: always `===` except for `value == null` (both nullish). Fails: `[] == false` truthy comparisons.
- `JS.01.07` **SameValue and Object.is** [P1] · Why: NaN and -0 edge cases. Apply: `Object.is(NaN, NaN)` true, `Object.is(0, -0)` false. Fails: dedupe logic that drops NaN.
- `JS.01.08` **Number precision** [P0] · Why: floats are binary. Apply: never compare floats directly; use integer cents, epsilon, or a decimal library. Fails: `0.1 + 0.2 !== 0.3` in a price total.
- `JS.01.09` **Safe integers and BigInt** [P1] · Why: IDs above 2^53 lose precision. Apply: `Number.isSafeInteger`, `BigInt` for large IDs, serialize as strings. Fails: a 19-digit ID silently rounded.
- `JS.01.10` **NaN** [P1] · Why: it poisons arithmetic and comparisons. Apply: `Number.isNaN` (not global `isNaN`), validate input early. Fails: a NaN propagates through a chart and blanks it.
- `JS.01.11` **String methods** [P1] · Why: text is the main UI payload. Apply: `trim`, `includes`, `startsWith`, `padStart`, `slice`; be explicit about `substring` vs `slice`. Fails: negative index handled differently between methods.
- `JS.01.12` **Template literals** [P1] · Why: safe readable strings. Apply: interpolation, `String.raw` for backslashes, tag functions for escaping. Fails: injecting user text into HTML templates unescaped.
- `JS.01.13` **Symbols** [P2] · Why: unique keys and well-known protocols. Apply: `Symbol.iterator`, `Symbol.asyncIterator`, private-ish keys. Fails: symbols lost through JSON serialization.
- `JS.01.14` **Type conversion in forms** [P0] · Why: inputs always return strings. Apply: convert at the boundary with validation; keep `""` distinct from `0`. Fails: a zero quantity treated as empty.
- `JS.01.15` **Structured clone** [P1] · Why: deep copy differs from JSON round-trip. Apply: `structuredClone` for Dates, Maps, Sets, ArrayBuffers. Fails: JSON cloning turning Dates into strings.

## §2 Variables, scope, hoisting — 12

- `JS.02.01` **let vs const vs var** [P0] · Why: scope and hoisting change behavior. Apply: `const` default, `let` when reassigned, never `var`. Fails: function-scoped `var` leaking out of a block.
- `JS.02.02` **Block scope** [P0] · Why: least-privilege variables. Apply: `{}` creates scope for `let`/`const`; avoid shadowing outer names. Fails: a loop variable captured unexpectedly.
- `JS.02.03` **Temporal dead zone** [P1] · Why: accessing before declaration throws. Apply: declare at the top of the scope; the TDZ ends at the declaration line. Fails: `ReferenceError` inside a callback that runs early.
- `JS.02.04` **Hoisting** [P1] · Why: declarations move, initializations do not. Apply: function declarations hoist fully, `let/const` do not. Fails: calling a function expression before its assignment.
- `JS.02.05` **Function scope** [P1] · Why: legacy patterns rely on it. Apply: understand closure capture per function, prefer block scope. Fails: callbacks sharing one `var i`.
- `JS.02.06` **Global scope pollution** [P1] · Why: collisions and hard-to-trace state. Apply: modules, IIFE only for scripts, explicit globals on `window` when required. Fails: two widgets defining `data`.
- `JS.02.07` **Module scope** [P0] · Why: each module has its own top level. Apply: export explicitly, import what you use. Fails: assuming a helper is globally available.
- `JS.02.08` **Shadowing** [P2] · Why: name resolution surprises. Apply: rename rather than shadow; lint for it. Fails: an inner `user` hiding the outer one.
- `JS.02.09` **Destructuring defaults** [P0] · Why: the cleanest option handling. Apply: `const { size = "md", onClick } = props`. Fails: `??` and defaults both applied, double-fallback bugs.
- `JS.02.10` **Closures over loops** [P0] · Why: the classic stale-value bug. Apply: `let` per iteration, or pass the value into a function. Fails: every handler reporting the last item.
- `JS.02.11` **Strict mode** [P1] · Why: turns silent failures into errors. Apply: modules are strict by default; add `"use strict"` for scripts. Fails: accidental global from an undeclared assignment.
- `JS.02.12` **Environment boundaries** [P1] · Why: browser, worker, Node differ. Apply: guard `window`/`document` access, use `typeof` checks. Fails: SSR crashing on `localStorage`.

## §3 Functions, closures, this — 15

- `JS.03.01` **Declaration vs expression** [P1] · Why: hoisting and naming differ. Apply: declarations for top-level helpers, expressions for callbacks assigned to names. Fails: anonymous functions with useless stack traces.
- `JS.03.02` **Arrow functions** [P0] · Why: lexical `this` and terse callbacks. Apply: arrows for callbacks, regular functions for methods and constructors. Fails: an arrow method that cannot access its instance.
- `JS.03.03` **Parameters and arguments** [P1] · Why: arity affects APIs. Apply: defaults, rest, destructured options object for 3+ args. Fails: positional booleans at call sites.
- `JS.03.04` **Closures** [P0] · Why: the core of state and encapsulation. Apply: inner function retains outer bindings; use for factories and memoization. Fails: accidental retention of large objects in memory.
- `JS.03.05` **Lexical scope** [P0] · Why: determines what a function can see. Apply: resolution at definition site, not call site. Fails: expecting a callback to see the caller's variables.
- `JS.03.06` **this binding rules** [P0] · Why: four rules, one confusion. Apply: new > explicit (`call/apply/bind`) > method call > default (undefined in strict, window otherwise). Fails: a detached method losing `this`.
- `JS.03.07` **call, apply, bind** [P1] · Why: explicit receiver control. Apply: `bind` for handlers, `call/apply` for borrowing methods. Fails: rebinding a bound function (no effect).
- `JS.03.08` **Higher-order functions** [P0] · Why: composition and reuse. Apply: functions that take or return functions; keep them small and named. Fails: a 5-level `pipe` nobody can debug.
- `JS.03.09` **Pure functions** [P0] · Why: predictable and testable. Apply: same input → same output, no side effects; isolate I/O. Fails: a formatter that mutates its argument.
- `JS.03.10` **Side effects** [P1] · Why: they must be visible and bounded. Apply: isolate at edges (DOM, network, storage); name functions for what they change. Fails: a "getter" that writes to localStorage.
- `JS.03.11` **Recursion** [P1] · Why: elegant for trees, dangerous for depth. Apply: base case first, tail-call thinking, convert deep recursion to a stack/loop. Fails: stack overflow walking a deep comment tree.
- `JS.03.12` **Memoization** [P1] · Why: avoids repeated expensive work. Apply: cache by stable key, bound the cache size. Fails: unbounded cache keyed by full objects.
- `JS.03.13` **Debounce and throttle** [P0] · Why: protects rendering and APIs. Apply: debounce for input/search, throttle for scroll/resize, cancel on unmount. Fails: a fetch per keystroke.
- `JS.03.14` **Partial application and currying** [P2] · Why: reusable configured functions. Apply: `const fmt = (locale) => (value) => …`; keep arity low. Fails: curry chains that obscure the call site.
- `JS.03.15` **Function length and defaults** [P2] · Why: affects introspection and `bind`. Apply: defaults reduce `fn.length`; do not rely on it for API contracts. Fails: a library misdetecting callback arity.

## §4 Objects, prototypes, classes — 13

- `JS.04.01` **Object literals** [P0] · Why: the default data shape. Apply: shorthand, computed keys, trailing commas. Fails: duplicate keys silently overwriting.
- `JS.04.02` **Property descriptors** [P2] · Why: control enumeration and mutation. Apply: `writable`, `enumerable`, `configurable` via `Object.defineProperty`. Fails: a config object showing up in `for...in`.
- `JS.04.03` **Prototype chain** [P0] · Why: property lookup and inheritance. Apply: own properties shadow prototype; `Object.getPrototypeOf` to inspect. Fails: `for...in` iterating inherited enumerables.
- `JS.04.04` **Object.create and null prototype** [P2] · Why: dictionary objects without pollution. Apply: `Object.create(null)` for maps of user keys. Fails: `__proto__` injection from user input.
- `JS.04.05` **Classes** [P1] · Why: syntax sugar with real semantics. Apply: `constructor`, methods on prototype, `#private` fields, `static`. Fails: expecting `this` to bind in a detached method.
- `JS.04.06` **extends and super** [P1] · Why: framework base classes and custom errors. Apply: `super()` before `this`, override deliberately. Fails: forgetting `super` and crashing on instantiation.
- `JS.04.07` **Private fields** [P1] · Why: true encapsulation. Apply: `#field`, `#method()`; not accessible outside the class. Fails: convention-based `_field` read by other code.
- `JS.04.08` **Object spread and assign** [P0] · Why: immutable updates. Apply: spread for shallow copies, explicit overrides after the spread. Fails: nested objects still shared between copies.
- `JS.04.09` **Object.keys/values/entries** [P1] · Why: safe iteration of own enumerables. Apply: `Object.entries` for transforms, `Object.fromEntries` to rebuild. Fails: `for...in` picking up prototype keys.
- `JS.04.10` **Shallow vs deep copy** [P0] · Why: shared nested references cause state bugs. Apply: `structuredClone` when deep, document immutability otherwise. Fails: mutating a "copied" settings object and changing the original.
- `JS.04.11` **Property order** [P2] · Why: integer keys come first. Apply: do not rely on order; sort explicitly when it matters. Fails: a serialized object whose fields reorder unexpectedly.
- `JS.04.12` **JSON round-trip limits** [P1] · Why: Dates, Maps, undefined vanish. Apply: custom serializers, revive functions, stable schema. Fails: a Date becoming a string after persistence.
- `JS.04.13` **Object freezing** [P2] · Why: runtime immutability. Apply: `Object.freeze` shallow only, in dev for config and constants. Fails: assuming freeze deep-freezes nested objects.

## §5 Arrays & iteration — 12

- `JS.05.01` **Array creation** [P1] · Why: holes change behavior. Apply: `[]`, `Array.from({length}, fn)`, `Array.of`; avoid `new Array(n)` with holes. Fails: `map` skipping empty slots.
- `JS.05.02` **map, filter, reduce** [P0] · Why: the core data pipeline. Apply: one responsibility per pass, return new arrays, keep reduce readable. Fails: a 60-line reducer doing five jobs.
- `JS.05.03` **find, some, every, includes** [P0] · Why: predicate clarity beats index math. Apply: `some` for existence, `find` for the item, `every` for validation. Fails: `filter(...).length > 0` allocating an array to answer a boolean.
- `JS.05.04` **sort stability and comparator** [P0] · Why: default sort is lexicographic. Apply: always pass a comparator; numeric `(a,b) => a-b`; stable since ES2019. Fails: `[10, 9, 80].sort()` producing 10, 80, 9.
- `JS.05.05` **Mutating methods** [P0] · Why: they break React state and shared references. Apply: `push/pop/splice/sort/reverse/fill` mutate; copy first. Fails: sorting a prop array in place and mutating the parent.
- `JS.05.06` **Non-mutating alternatives** [P0] · Why: safe updates. Apply: `toSorted`, `toSpliced`, `with`, `concat`, spread. Fails: `slice().sort()` when `toSorted` exists.
- `JS.05.07` **forEach vs for...of** [P1] · Why: control flow differs. Apply: `for...of` supports break/continue/await; `forEach` does not. Fails: `await` inside `forEach` running in parallel unintentionally.
- `JS.05.08` **Sparse arrays and holes** [P2] · Why: iteration semantics differ. Apply: avoid holes; `new Array(n).fill()` to initialize. Fails: `map` producing holes and `join` rendering blanks.
- `JS.05.09` **Array destructuring** [P1] · Why: clean positional access. Apply: `const [first, , third] = arr`, defaults for missing. Fails: destructuring undefined and throwing.
- `JS.05.10` **Chunking and grouping** [P1] · Why: common UI transforms. Apply: `Object.groupBy` or `reduce` into a Map; return stable keys. Fails: grouping by display label instead of ID.
- `JS.05.11` **Sparse performance** [P2] · Why: repeated `find` in a render is O(n²). Apply: build a `Map` index once, then look up. Fails: a 5,000-row table doing `find` per row.
- `JS.05.12` **ArrayBuffers and typed arrays** [P2] · Why: binary data and canvas. Apply: `Uint8Array` for bytes, `DataView` for mixed types, mind endianness. Fails: reading a binary payload as a UTF-8 string.

## §6 Modules (ESM/CJS) — 10

- `JS.06.01` **ESM syntax** [P0] · Why: the standard for frontend code. Apply: `import`/`export`, named exports preferred, default sparingly. Fails: default export renamed differently in every file.
- `JS.06.02` **Static analysis** [P1] · Why: enables tree shaking and early errors. Apply: top-level imports only, no conditional require. Fails: dynamic bundling from a `require` inside a function.
- `JS.06.03` **Live bindings** [P1] · Why: imports are references, not copies. Apply: mutating exported objects is visible to importers. Fails: reassigning an imported binding (throws).
- `JS.06.04` **CJS interop** [P1] · Why: many packages still ship CJS. Apply: `module.exports`, `require`, default interop caveats in bundlers. Fails: `import pkg from "cjs"` returning `{ default: … }`.
- `JS.06.05` **Tree shaking** [P0] · Why: bundle size is a product feature. Apply: named exports, side-effect-free modules, `"sideEffects": false`. Fails: a barrel file importing the entire library.
- `JS.06.06` **Barrel files** [P1] · Why: convenient but can defeat tree shaking. Apply: import from the deep path in hot paths. Fails: one icon import pulls 2MB of icons.
- `JS.06.07` **Circular imports** [P1] · Why: produce partially initialized modules. Apply: break cycles with a third module or dependency injection. Fails: an undefined value at module init.
- `JS.06.08` **Dynamic import** [P1] · Why: code splitting and lazy routes. Apply: `await import()`, handle rejection, prefetch on intent. Fails: a blank screen while a chunk downloads with no fallback.
- `JS.06.09` **Import maps** [P2] · Why: bare specifiers without a bundler. Apply: `importmap` for CDN or no-build setups. Fails: specifier resolution differing between dev and prod.
- `JS.06.10` **Module boundaries** [P1] · Why: architecture is enforced by imports. Apply: public entry per feature, no deep imports across features, lint rules. Fails: every module importing everything.

## §7 Async: callbacks → promises — 15

- `JS.07.01` **Callback pattern** [P1] · Why: legacy APIs and event handlers. Apply: error-first convention, always call exactly once. Fails: a callback invoked twice on retry.
- `JS.07.02` **Callback hell** [P1] · Why: nesting destroys error handling. Apply: flatten with promises or async/await. Fails: four nested levels with no single error path.
- `JS.07.03` **Promise states** [P0] · Why: pending, fulfilled, rejected are final. Apply: attach handlers once; state never changes after settlement. Fails: expecting a rejected promise to be retried by re-awaiting.
- `JS.07.04` **then/catch/finally** [P1] · Why: explicit chaining. Apply: return values from `then`, `catch` handles upstream rejections. Fails: a `catch` that swallows and returns undefined.
- `JS.07.05` **async/await** [P0] · Why: readable sequential async. Apply: `await` inside `try/catch`, do not mix with `.then` unnecessarily. Fails: forgot `await`, receives a Promise and renders `[object Promise]`.
- `JS.07.06` **Error propagation** [P0] · Why: async errors are easy to lose. Apply: `try/catch` around awaits, rethrow with context, handle at the boundary. Fails: unhandled rejection logged only in the console.
- `JS.07.07` **Promise.all** [P0] · Why: parallel independent work. Apply: fail-fast on first rejection; ensure all-or-nothing semantics. Fails: one failed avatar request blanking the profile.
- `JS.07.08` **Promise.allSettled** [P0] · Why: partial results are usually acceptable. Apply: map results to fulfilled/rejected and render per item. Fails: an entire dashboard showing an error because one widget failed.
- `JS.07.09` **Promise.race and any** [P1] · Why: timeouts and fallbacks. Apply: `race` settles with the first settlement; `any` fulfills with the first fulfillment and rejects with `AggregateError` if all reject; neither cancels losers — abort the request and clear the timer. Fails: a leaked request or an unhandled rejection.
- `JS.07.10` **Sequential vs parallel** [P0] · Why: waterfall requests dominate perceived latency. Apply: `await` in a loop = sequential; collect then `Promise.all`. Fails: 6 independent calls taking 1.2s instead of 200ms.
- `JS.07.11` **Timeout pattern** [P0] · Why: networks hang. Apply: `AbortController` + timer, clear the timer in `finally`. Fails: a spinner forever on a dropped connection.
- `JS.07.12` **Retry with backoff** [P1] · Why: transient failures are common. Apply: bounded attempts, exponential backoff + jitter, idempotent calls only. Fails: retrying a payment POST three times.
- `JS.07.13` **Cancellation** [P0] · Why: stale responses overwrite fresh ones. Apply: abort prior requests, check a request ID before setting state. Fails: typing "ab" then "abc" and seeing results for "ab".
- `JS.07.14` **Unhandled rejections** [P1] · Why: silent failures in production. Apply: a global handler that logs and reports; fix the source. Fails: a rejected promise in an event handler with no trace.
- `JS.07.15` **Top-level await** [P2] · Why: module initialization that needs async. Apply: only in ESM, keep it fast, avoid blocking critical modules. Fails: a slow import delaying the whole app.

## §8 Event loop, microtasks, concurrency — 12

- `JS.08.01` **Single-threaded model** [P0] · Why: explains every freeze. Apply: keep tasks under 50ms, move heavy work to workers. Fails: a 400ms JSON parse janking scroll.
- `JS.08.02` **Call stack** [P1] · Why: synchronous execution order. Apply: instrument with `console.trace` when order is unclear. Fails: stack overflow from infinite recursion.
- `JS.08.03` **Task queue (macrotasks)** [P0] · Why: timers and events are batched. Apply: `setTimeout`, I/O, UI events queue as tasks. Fails: expecting `setTimeout(0)` before a promise callback.
- `JS.08.04` **Microtask queue** [P0] · Why: promises drain before the next paint. Apply: promise callbacks and `queueMicrotask` run first, to exhaustion. Fails: a microtask loop starving rendering.
- `JS.08.05` **Rendering steps** [P0] · Why: when paint happens relative to JS. Apply: microtasks → rAF → style/layout/paint; batch DOM writes in rAF. Fails: writing layout in a loop and reading it again.
- `JS.08.06` **setTimeout clamping** [P1] · Why: minimum delays and background throttling. Apply: do not rely on exact timing; `0` is really ~4ms+. Fails: an animation driven by 16ms timeouts drifting.
- `JS.08.07` **requestAnimationFrame** [P0] · Why: frame-aligned visual updates. Apply: animate here, cancel on cleanup, read time from the argument. Fails: rAF loops continuing after unmount.
- `JS.08.08` **requestIdleCallback** [P2] · Why: low-priority background work. Apply: with a timeout, feature-detect, keep chunks small. Fails: analytics blocking interaction.
- `JS.08.09` **Long tasks** [P0] · Why: > 50ms blocks input. Apply: split work, yield with `scheduler.yield()` or `setTimeout`, measure with PerformanceObserver. Fails: a 900ms initial render with a frozen tab.
- `JS.08.10` **Web Workers** [P1] · Why: true parallelism off the main thread. Apply: structured-clone data, keep messages small, one worker pool. Fails: posting a 50MB object per message.
- `JS.08.11` **SharedArrayBuffer** [P2] · Why: zero-copy sharing. Apply: requires cross-origin isolation, use Atomics for coordination. Fails: silent unavailability without COOP/COEP.
- `JS.08.12` **Starvation and fairness** [P2] · Why: one hot loop blocks everything. Apply: time-slice with `performance.now()` checks. Fails: an autocomplete that freezes while indexing.

## §9 Errors & control flow — 10

- `JS.09.01` **try/catch/finally** [P0] · Why: controlled failure. Apply: narrow try blocks, `finally` for cleanup, never swallow. Fails: a `catch {}` hiding a broken app.
- `JS.09.02` **Error types** [P1] · Why: callers branch on type. Apply: `TypeError`, `RangeError`, `SyntaxError`; custom subclasses with `cause`. Fails: string throws that lose the stack.
- `JS.09.03` **Custom errors** [P1] · Why: domain-specific handling. Apply: `class ApiError extends Error { constructor(msg, { cause, status }) }`. Fails: matching on message text that later changes.
- `JS.09.04` **Rethrowing** [P1] · Why: handle only what you understand. Apply: catch to add context, then `throw new X(msg, { cause: err })`. Fails: a generic catch converting a 401 into a 500.
- `JS.09.05` **Error boundaries in UI** [P0] · Why: one component failure should not blank the page. Apply: boundary per region, fallback with retry, report the error. Fails: a broken widget taking down the whole dashboard.
- `JS.09.06` **Guard clauses** [P0] · Why: reduces nesting and clarifies preconditions. Apply: return early on invalid input, then the happy path. Fails: a 5-level `if` pyramid.
- `JS.09.07` **Optional chaining** [P0] · Why: safe deep access. Apply: `a?.b?.c`, combine with `??` for defaults; do not hide unexpected missing data. Fails: a typo silently yielding undefined.
- `JS.09.08` **Nullish coalescing** [P1] · Why: correct defaults for 0 and "". Apply: `value ?? fallback` instead of `||`. Fails: a valid 0 replaced by 10.
- `JS.09.09` **Assertions** [P1] · Why: fail fast at boundaries. Apply: validate API payloads and props in dev; strip in production. Fails: a malformed response crashing deep in a render.
- `JS.09.10` **Result pattern** [P2] · Why: explicit success/failure without exceptions. Apply: `{ ok: true, value } | { ok: false, error }` for expected failures. Fails: exceptions used for ordinary validation flow.

## §10 Iterators, generators, collections — 10

- `JS.10.01` **Iterable protocol** [P1] · Why: `for...of`, spread, and destructuring depend on it. Apply: implement `[Symbol.iterator]` returning `{ next }`. Fails: a custom collection that cannot be spread.
- `JS.10.02` **Generator functions** [P1] · Why: lazy sequences and state machines. Apply: `function*`, `yield`, `return`, `throw`. Fails: a generator consumed twice and empty the second time.
- `JS.10.03` **Lazy evaluation** [P1] · Why: process only what is needed. Apply: generators for pagination, infinite lists, pipelines. Fails: building a 10,000-item array to show 20.
- `JS.10.04` **Async generators** [P2] · Why: streaming data. Apply: `for await (const chunk of stream)`. Fails: an unclosed stream keeping the page busy.
- `JS.10.05` **Map** [P0] · Why: keyed lookup with any key type and insertion order. Apply: object keys, frequent add/delete, size checks. Fails: using an object and losing non-string keys.
- `JS.10.06` **Set** [P0] · Why: uniqueness and membership. Apply: dedupe primitives, `has` checks, convert with spread. Fails: deduping objects by reference and keeping both.
- `JS.10.07` **WeakMap and WeakSet** [P2] · Why: metadata without leaks. Apply: associate DOM nodes or instances with data, no enumeration. Fails: expecting `size` or iteration.
- `JS.10.08` **Map vs object** [P0] · Why: performance and key semantics. Apply: `Map` for dynamic keys and frequent changes, object for fixed records. Fails: prototype pollution from user-controlled keys.
- `JS.10.09` **Iteration helpers** [P1] · Why: iterator utilities are now standard. Apply: `map`, `filter`, `take`, `drop` on iterators where available; fall back to arrays. Fails: assuming support without checking the target.
- `JS.10.10` **Collection performance** [P1] · Why: algorithmic choice dominates. Apply: `Set`/`Map` for O(1) membership; avoid repeated `includes` in loops. Fails: O(n²) filtering of a 5,000-item list.

## §11 Functional patterns & immutability — 13

- `JS.11.01` **Immutability** [P0] · Why: predictable state and cheap change detection. Apply: create new objects/arrays on update, freeze in dev. Fails: mutating an array that a memoized selector depends on.
- `JS.11.02` **Structural sharing** [P1] · Why: immutable updates without copying everything. Apply: spread only the changed branches. Fails: deep-cloning the whole store per keystroke.
- `JS.11.03` **Pure update helpers** [P1] · Why: reusable state transitions. Apply: `updateById(items, id, patch)` returning a new array. Fails: every reducer reimplementing the same map.
- `JS.11.04` **Composition** [P0] · Why: small functions combined beat large ones. Apply: `pipe`, `compose`, named steps. Fails: a 200-line transform with no testable units.
- `JS.11.05` **Point-free style** [P2] · Why: concise but often unreadable. Apply: only when the data flow stays obvious. Fails: `compose(map(f), filter(g))` with no names.
- `JS.11.06` **Referential transparency** [P2] · Why: enables caching and reasoning. Apply: pure functions + stable inputs. Fails: a formatter that reads the current locale from a global.
- `JS.11.07` **Immutability and React** [P0] · Why: reference equality drives re-render. Apply: new references for changed data, stable references for unchanged. Fails: mutating state and seeing no update.
- `JS.11.08` **Memoized selectors** [P1] · Why: avoids recomputation and re-renders. Apply: derive with cached inputs, one selector per concern. Fails: a selector returning a new array every call.
- `JS.11.09` **Event sourcing and reducers** [P2] · Why: auditable state transitions. Apply: `(state, action) => state`, events as facts. Fails: state mutated in three places with no history.
- `JS.11.10` **Dependency injection** [P1] · Why: testable boundaries. Apply: pass clients and clocks as parameters, default to real implementations. Fails: a module importing `fetch` and `Date.now` directly.
- `JS.11.11` **Error as value** [P2] · Why: explicit failure in pipelines. Apply: return a result object, handle at the edge. Fails: exceptions crossing five layers untyped.
- `JS.11.12` **Lenses and updates** [P2] · Why: deep immutable updates. Apply: small get/set helpers per path, or `immer`. Fails: 6-level spreads that are easy to get wrong.
- `JS.11.13` **Functional core, imperative shell** [P1] · Why: most logic testable without DOM or network. Apply: pure domain functions, thin adapters at the edges. Fails: business rules entangled in event handlers.

## §12 Modern syntax & idioms — 13

- `JS.12.01` **Optional chaining chains** [P1] · Why: safe access without `&&` pyramids. Apply: optional only where absence is expected. Fails: hiding a genuine data bug.
- `JS.12.02` **Logical assignment** [P2] · Why: concise defaults and flags. Apply: `??=`, `||=`, `&&=`. Fails: `||=` overwriting 0.
- `JS.12.03` **Destructuring in parameters** [P0] · Why: self-documenting APIs. Apply: options objects with defaults. Fails: a function with 6 positional booleans.
- `JS.12.04` **Spread for rest** [P1] · Why: variadic APIs. Apply: `(...args)`, `{ ...rest }` to omit props. Fails: spreading a DOM collection that is not iterable in old browsers.
- `JS.12.05` **Template tag functions** [P2] · Why: safe HTML/SQL construction. Apply: escape interpolations, return trusted wrappers. Fails: raw strings concatenated into innerHTML.
- `JS.12.06` **Labels and break** [P2] · Why: exit nested loops deliberately. Apply: rare, name meaningfully. Fails: `break` only exiting the inner loop.
- `JS.12.07` **switch and exhaustive checks** [P1] · Why: readable multi-branch logic. Apply: `default` throwing on unknown, `never` check in TS. Fails: a new enum value silently rendering nothing.
- `JS.12.08` **Comma and sequence** [P2] · Why: rarely worth it. Apply: avoid except in `for` headers. Fails: an accidental comma operator discarding a result.
- `JS.12.09` **Getters and setters** [P2] · Why: computed properties with side-effect risk. Apply: pure derivations only; never trigger I/O in a getter. Fails: a getter causing infinite recursion.
- `JS.12.10` **Proxy and Reflect** [P2] · Why: metaprogramming and reactive state. Apply: narrow traps, keep invariants, document behavior. Fails: a proxy that breaks `Array.isArray` assumptions.
- `JS.12.11` **Intl APIs** [P1] · Why: correct localization without dependencies. Apply: `NumberFormat`, `DateTimeFormat`, `RelativeTimeFormat`, `Collator`, `Segmenter`. Fails: manual currency formatting that ignores locale.
- `JS.12.12` **URL and URLSearchParams** [P1] · Why: safe URL construction. Apply: `new URL(path, base)`, `searchParams.set`, `toString`. Fails: hand-concatenated query strings missing encoding.
- `JS.12.13` **AbortSignal composition** [P1] · Why: one cancellation for many operations. Apply: `AbortSignal.timeout`, `any`, pass the same signal to fetch and listeners. Fails: listeners left attached after navigation.
