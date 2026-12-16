# D09 · Frameworks — 10 sections · 110 concepts

> Load sections on demand. IDs are stable; never renumber.

## §1 Rendering models: CSR/SSR/SSG/ISR/streaming — 12

- `FW.01.01` **CSR** [P0] · Why: simple hosting, poor first paint. Apply: app shells and authenticated tools where SEO is irrelevant. Fails: a marketing page that shows blank HTML to crawlers.
- `FW.01.02` **SSR** [P0] · Why: HTML arrives ready, better LCP and SEO. Apply: per-request render, hydrate for interactivity. Fails: hydrating a 400KB tree for a static page.
- `FW.01.03` **SSG** [P0] · Why: fastest delivery, no server cost. Apply: content pages, docs, blogs; rebuild on content change. Fails: 10,000 pages rebuilt on every deploy.
- `FW.01.04` **ISR** [P1] · Why: static speed with fresh data. Apply: revalidate windows, on-demand revalidation, stale-while-revalidate semantics. Fails: pricing stale for 24 hours.
- `FW.01.05` **Streaming SSR** [P1] · Why: shows the shell before slow data resolves. Apply: Suspense boundaries around slow regions, shell and critical data first. Fails: a 3s TTFB because one query blocks the whole page.
- `FW.01.06` **Client-side transitions** [P1] · Why: instant navigation after hydration. Apply: prefetch on intent, optimistic UI, route-level code splitting. Fails: every click a full document reload.
- `FW.01.07` **Server components** [P1] · Why: keeps data and dependencies off the client. Apply: server by default for data-heavy trees, client only for interactivity. Fails: shipping database code to the browser.
- `FW.01.08` **Partial prerendering** [P2] · Why: static shell plus dynamic holes. Apply: cache the shell, stream personalized regions. Fails: entire page deoptimized because one component is dynamic.
- `FW.01.09` **Rendering and SEO** [P0] · Why: content must exist in HTML. Apply: SSR/SSG primary content, real links, metadata per route. Fails: client-only product pages indexing as empty.
- `FW.01.10` **TTFB vs LCP trade-off** [P1] · Why: slower TTFB can still win on LCP. Apply: stream the shell, prioritize the hero, don't block on data. Fails: optimizing server time while hero images lazy-load.
- `FW.01.11` **Rendering and personalization** [P1] · Why: personalized pages cannot be fully cached. Apply: cache shell + client-fetch personal data, or edge personalization. Fails: a CDN cache serving one user's name to everyone.
- `FW.01.12` **Choosing per route** [P0] · Why: one strategy for the whole app is wrong. Apply: static marketing, SSR product, CSR admin, streaming for slow data. Fails: a dashboard forced through SSG.

## §2 Components, props, composition — 12

- `FW.02.01` **Component as function** [P0] · Why: the mental model for all modern frameworks. Apply: props in, UI out; keep them pure during render. Fails: side effects in render causing loops.
- `FW.02.02` **Props are read-only** [P0] · Why: mutation breaks one-way flow. Apply: derive new values, lift state, pass callbacks. Fails: mutating a prop array and confusing the parent.
- `FW.02.03` **Children and slots** [P0] · Why: composition over configuration. Apply: `children`, named slots, render props for flexible layout components. Fails: a 20-boolean Card component.
- `FW.02.04` **Composition over inheritance** [P1] · Why: inheritance creates rigid trees. Apply: small components combined; variants via props and wrappers. Fails: `BaseButton` → `IconButton` → `PrimaryIconButton`.
- `FW.02.05` **Presentational vs container** [P1] · Why: separates data from rendering. Apply: data hooks in a container, pure components underneath. Fails: fetch logic inside every presentational card.
- `FW.02.06` **Component size** [P1] · Why: large components are untestable. Apply: one responsibility, split at ~150 lines or when prop count exceeds 8. Fails: a 600-line page component.
- `FW.02.07` **Prop drilling** [P1] · Why: deep threading couples layers. Apply: context for cross-cutting, composition for structure, state library for wide state. Fails: `user` passed through 7 layers.
- `FW.02.08` **Default props and fallbacks** [P2] · Why: predictable APIs. Apply: defaults in the signature, required props explicit. Fails: `undefined` rendered as "undefined".
- `FW.02.09` **Compound components** [P1] · Why: expressive APIs like Tabs/Panel. Apply: context inside the family, `displayName`, document usage. Fails: children allowed outside the parent and crashing.
- `FW.02.10` **Headless components** [P1] · Why: behavior reused with any styling. Apply: hooks/primitives for a11y and state, styling in the app. Fails: three modal implementations with different keyboard behavior.
- `FW.02.11` **Controlled vs uncontrolled** [P0] · Why: determines who owns state. Apply: controlled for validation and sync, uncontrolled for simple forms. Fails: mixing both and losing input values.
- `FW.02.12` **Component API stability** [P1] · Why: shared components are contracts. Apply: additive changes, deprecation warnings, codemods. Fails: a rename breaking 80 call sites.

## §3 State & reactivity model — 12

- `FW.03.01` **Local state** [P0] · Why: the default and cheapest option. Apply: `useState`/`ref` for UI-local values. Fails: global state for a dropdown's open flag.
- `FW.03.02` **Derived state** [P0] · Why: duplicates drift. Apply: compute from source during render; do not store both. Fails: `filteredItems` out of sync with `items` and `query`.
- `FW.03.03` **Lifting state** [P0] · Why: siblings need one source of truth. Apply: move to the nearest common parent, pass down. Fails: two copies of a selected ID.
- `FW.03.04` **State updates are snapshots** [P0] · Why: batching and stale closures. Apply: functional updates, read state during render not after set. Fails: `setCount(count + 1)` twice updates once.
- `FW.03.05` **Batching** [P1] · Why: fewer renders. Apply: batched in event handlers and async in modern React; flush deliberately when needed. Fails: a layout read before the update applied.
- `FW.03.06` **Fine-grained reactivity** [P1] · Why: signals/Svelte update only dependents. Apply: subscribe at the leaf, derive with memos. Fails: a signal read in a parent re-rendering the whole tree.
- `FW.03.07` **Context and providers** [P1] · Why: avoids drilling. Apply: split contexts by concern, memoize the value. Fails: one context object recreating every render.
- `FW.03.08` **External stores** [P1] · Why: shared state outside the tree. Apply: `useSyncExternalStore` for subscriptions, selector-based reads. Fails: tearing in concurrent rendering.
- `FW.03.09` **Server state is different** [P0] · Why: caching, staleness, and invalidation are not UI state. Apply: a query library with keys, not a global store. Fails: hand-rolled loading flags per component.
- `FW.03.10` **URL state** [P0] · Why: shareable and restorable. Apply: filters, sort, page, tab in search params. Fails: a deep link that opens the default view.
- `FW.03.11` **Form state** [P1] · Why: high-frequency updates and validation. Apply: a form library or uncontrolled refs for large forms. Fails: re-rendering 40 fields per keystroke.
- `FW.03.12` **State machine state** [P2] · Why: complex flows have impossible states. Apply: explicit states and transitions (XState or a reducer). Fails: `isLoading && isError` both true.

## §4 Effects & lifecycle — 11

- `FW.04.01` **Effects are for synchronization** [P0] · Why: not for derivation or event handling. Apply: subscribe to external systems only. Fails: an effect that sets state derived from props.
- `FW.04.02` **Dependency arrays** [P0] · Why: controls re-run and stale closures. Apply: include every reactive value; derive values outside the effect. Fails: a missing `userId` serving another user's data.
- `FW.04.03` **Cleanup** [P0] · Why: prevents leaks and duplicate subscriptions. Apply: return a cleanup; abort fetches, clear timers, remove listeners. Fails: a socket opened on every re-render.
- `FW.04.04` **Effect ordering** [P1] · Why: parent/child order and StrictMode double-invoke. Apply: expect mount effects to run twice in dev; make them idempotent. Fails: a duplicate analytics event in dev confusing QA.
- `FW.04.05` **StrictMode** [P1] · Why: surfaces unsafe effects. Apply: keep it on, fix double-invoke issues instead of disabling it. Fails: disabling StrictMode and hiding real bugs.
- `FW.04.06` **Layout effects** [P2] · Why: measure before paint. Apply: `useLayoutEffect` for DOM measurement that affects layout. Fails: visible flicker from measuring in `useEffect`.
- `FW.04.07` **Async effects** [P0] · Why: race conditions. Apply: a cancellation flag or AbortController, ignore stale results. Fails: an older response overwriting the current one.
- `FW.04.08` **Event handlers vs effects** [P0] · Why: handlers have intent and context. Apply: do work in the handler; effects only reflect state to the outside. Fails: an effect watching `submitted` to fire a request.
- `FW.04.09` **Reactive dependencies** [P1] · Why: framework-specific tracking (Vue, Svelte, Solid). Apply: read registered sources inside the reactive scope. Fails: destructuring a reactive object and losing reactivity.
- `FW.04.10` **Lifecycle events (Vue/Angular)** [P1] · Why: mount/update/unmount work. Apply: `onMounted`, `onUnmounted`, `ngOnDestroy` for teardown. Fails: a timer surviving route changes.
- `FW.04.11` **Avoiding effect chains** [P1] · Why: cascading effects are hard to reason about. Apply: derive in render, handle in events, lift computation. Fails: effect A sets state that triggers effect B that refetches.

## §5 Lists, keys, reconciliation — 10

- `FW.05.01` **Why keys** [P0] · Why: identity across renders. Apply: stable database IDs; never array index for reorderable lists. Fails: input values jumping to the wrong row after delete.
- `FW.05.02` **Reconciliation** [P0] · Why: explains surprising state retention. Apply: same type + key reuses the instance; type change remounts. Fails: a modal keeping the previous form after switching records.
- `FW.05.03` **Index keys** [P0] · Why: breaks with insert, delete, or sort. Apply: only for static lists that never reorder. Fails: a checkbox state attached to the wrong task.
- `FW.05.04` **List rendering performance** [P1] · Why: thousands of rows kill the frame. Apply: virtualization, memoized rows, stable callbacks. Fails: a 2,000-row table re-rendering on every keystroke.
- `FW.05.05` **Virtualization** [P0] · Why: render only visible rows. Apply: fixed or measured heights, overscan, keyboard and scroll sync. Fails: search-in-page only finding visible rows.
- `FW.05.06` **Stable row components** [P1] · Why: avoids unnecessary re-renders. Apply: `memo` with primitive props, callbacks from the row's own ID. Fails: inline object props defeating memo.
- `FW.05.07` **Empty and loading lists** [P0] · Why: the first-run experience. Apply: skeleton rows matching final height, empty state with action. Fails: a spinner that collapses the layout.
- `FW.05.08` **Sorting and filtering** [P1] · Why: users expect instant feedback. Apply: derive with memo, keep the source order immutable, show active sort. Fails: sorting mutates the original array.
- `FW.05.09` **Animating lists** [P2] · Why: add/remove is jarring without motion. Apply: FLIP or layout animations, reduced-motion fallback. Fails: items teleporting and focus lost after delete.
- `FW.05.10` **Key collisions** [P1] · Why: duplicate keys corrupt identity. Apply: guarantee uniqueness, prefix composite keys, validate in dev. Fails: two rows sharing an ID from a paginated merge.

## §6 Forms & controlled inputs — 10

- `FW.06.01` **Controlled inputs** [P0] · Why: validation and formatting need the value. Apply: value + onChange, single state shape, no local duplicates. Fails: an input that will not clear because state never updates.
- `FW.06.02` **Uncontrolled inputs** [P1] · Why: performance for large forms and file inputs. Apply: refs + `defaultValue`, read on submit. Fails: trying to set a file input's value programmatically.
- `FW.06.03` **Form libraries** [P1] · Why: validation, errors, and dirty state are complex. Apply: react-hook-form/formik or framework equivalent, schema resolver. Fails: hand-rolled validation diverging from the server.
- `FW.06.04` **Schema validation** [P0] · Why: one contract for client and server. Apply: Zod/Yup/Valibot, parse on submit, map errors to fields. Fails: client allows what the server rejects with a generic toast.
- `FW.06.05` **Validation timing** [P0] · Why: early errors feel hostile. Apply: validate on blur, re-validate on change once errored, always on submit. Fails: "invalid email" while the user types the first character.
- `FW.06.06` **Async validation** [P1] · Why: usernames, coupons, availability. Apply: debounce, show pending, handle race with a request ID. Fails: "available" shown for a username just taken.
- `FW.06.07` **Dirty and touched state** [P1] · Why: save affordances and warnings. Apply: track per field, disable save when pristine, warn on leave. Fails: a save button enabled with no changes.
- `FW.06.08` **Submission state** [P0] · Why: double submits and uncertainty. Apply: disable + spinner, one request in flight, preserve input on failure. Fails: duplicate records from double-click.
- `FW.06.09` **Multi-step forms** [P1] · Why: long forms abandon. Apply: progress, per-step validation, back preserves data, summary before submit. Fails: losing all fields when going back a step.
- `FW.06.10` **Server error mapping** [P0] · Why: field errors must land on fields. Apply: 422 `{ field, message }` to form errors, form-level for the rest. Fails: "Invalid input" with no indication which field.

## §7 Routing & navigation — 10

- `FW.07.01` **Route definition** [P0] · Why: the app's URL contract. Apply: nested routes, dynamic params, typed params where possible. Fails: `/users/:id` colliding with `/users/new`.
- `FW.07.02` **Nested layouts** [P0] · Why: persistent chrome without re-render. Apply: layout routes with `<Outlet>`/slots. Fails: the whole shell remounting on every navigation.
- `FW.07.03` **Route params and search** [P0] · Why: state lives in the URL. Apply: parse and validate params, invalid → not-found, search params for filters. Fails: an invalid ID crashing the page.
- `FW.07.04` **Lazy routes** [P1] · Why: initial bundle size. Apply: route-level dynamic import with a loading fallback and error boundary. Fails: a blank screen while a chunk loads on a slow network.
- `FW.07.05` **Prefetching** [P1] · Why: perceived speed. Apply: prefetch on hover/focus/viewport, cache the result briefly. Fails: prefetching 30 routes on the home page.
- `FW.07.06` **Navigation guards** [P1] · Why: auth and unsaved changes. Apply: redirect unauthenticated users, confirm before leaving dirty forms. Fails: losing a half-written review with no warning.
- `FW.07.07` **404 and error routes** [P0] · Why: every URL can be wrong or broken. Apply: a real not-found page with search/nav, error boundary per route. Fails: an infinite spinner for a missing record.
- `FW.07.08` **Scroll and focus on navigation** [P0] · Why: SPA navigation otherwise confuses. Apply: scroll to top for new pages, move focus to the heading, restore on back. Fails: screen readers never announcing the new page.
- `FW.07.09` **Link semantics** [P0] · Why: real links enable open-in-new-tab and crawl. Apply: `<a href>` with client interception, never a div with onClick. Fails: no middle-click support.
- `FW.07.10` **Deep linking** [P0] · Why: sharing an exact view. Apply: encode view state (tab, filter, selection) in the URL. Fails: a shared link opening the default dashboard.

## §8 Data fetching & caching layer — 12

- `FW.08.01` **Query keys** [P0] · Why: the cache identity. Apply: arrays that include every input, stable ordering. Fails: cached data shown for a different filter.
- `FW.08.02` **Stale-while-revalidate** [P0] · Why: instant paint plus freshness. Apply: serve cached, fetch in background, update. Fails: a spinner covering content you already have.
- `FW.08.03` **Cache invalidation** [P0] · Why: mutations must reflect in reads. Apply: invalidate by prefix or set query data on success. Fails: creating an item and not seeing it in the list.
- `FW.08.04` **Background refetch** [P1] · Why: keeps data current. Apply: on focus, on reconnect, on interval for critical data only. Fails: a polling storm across 10 tabs.
- `FW.08.05` **Deduplication** [P1] · Why: three components requesting the same data. Apply: the library dedupes by key; otherwise share the promise. Fails: three identical requests on mount.
- `FW.08.06` **Suspense and transitions** [P1] · Why: coordinated loading UI. Apply: Suspense boundaries per region, `useTransition` for navigation. Fails: the whole page replaced by a skeleton on tab change.
- `FW.08.07` **Error and retry** [P0] · Why: network failures are normal. Apply: error state with retry, exponential backoff, no infinite retry. Fails: a permanently failing query with no UI escape.
- `FW.08.08` **Pagination and infinite scroll** [P1] · Why: large datasets. Apply: cursor pagination, stable keys across pages, explicit "load more" for control. Fails: duplicate items from offset pagination.
- `FW.08.09` **Mutations** [P0] · Why: writes need optimistic or confirmed flows. Apply: `mutate` with optimistic update and rollback, or pending state. Fails: UI showing success before the server confirmed.
- `FW.08.10` **Request waterfalls** [P0] · Why: latency compounds. Apply: parallel fetch, prefetch on intent, server-side aggregation. Fails: 4 sequential requests for one screen.
- `FW.08.11` **Cache lifetime** [P1] · Why: freshness vs speed. Apply: per-resource `staleTime`, infinite for immutable data. Fails: a 5-minute cache on a balance page.
- `FW.08.12` **Offline and retry queue** [P2] · Why: mobile networks drop. Apply: queue mutations, sync on reconnect, conflict notice. Fails: a "saved" note that never reached the server.

## §9 Framework comparison & selection — 10

- `FW.09.01` **React** [P1] · Why: largest ecosystem and hiring pool. Apply: choose for component-heavy products and broad library support. Fails: adding three state libraries because none is prescribed.
- `FW.09.02` **Vue** [P1] · Why: approachable SFCs and strong tooling. Apply: choose for teams wanting batteries-included reactivity and templates. Fails: relying on undocumented reactivity edges.
- `FW.09.03` **Svelte** [P2] · Why: compiled, small runtime, concise. Apply: choose for performance-sensitive content apps. Fails: a small ecosystem blocking a needed integration.
- `FW.09.04` **Angular** [P2] · Why: opinionated structure and DI. Apply: choose for large enterprise teams needing conventions. Fails: fighting the framework with custom patterns.
- `FW.09.05` **Next/Nuxt/SvelteKit** [P1] · Why: routing plus rendering modes in one. Apply: choose when SEO and server rendering matter. Fails: an admin app paying SSR complexity for no benefit.
- `FW.09.06` **Astro** [P2] · Why: content-first with islands. Apply: marketing and docs with selective interactivity. Fails: a highly interactive dashboard on an island architecture.
- `FW.09.07` **Selection criteria** [P0] · Why: framework choice is a 3-year commitment. Apply: team skill, ecosystem, rendering needs, hiring, bundle budget. Fails: choosing by GitHub stars alone.
- `FW.09.08` **Migration cost** [P1] · Why: rewrites rarely pay off. Apply: incremental adoption, micro-frontends or per-route migration. Fails: a big-bang rewrite that ships nothing for a year.
- `FW.09.09` **Ecosystem health** [P1] · Why: dead dependencies become security debt. Apply: check release cadence, maintainers, issue response, license. Fails: a critical library abandoned two years ago.
- `FW.09.10` **Server framework coupling** [P1] · Why: hosting and runtime constraints. Apply: verify deployment targets, edge support, vendor lock-in. Fails: a framework feature unavailable on the chosen host.

## §10 Hydration, islands, partial rendering — 11

- `FW.10.01` **Hydration** [P0] · Why: makes server HTML interactive. Apply: same tree on both sides, deterministic output, minimal client JS. Fails: event handlers attached to nothing.
- `FW.10.02` **Hydration mismatch** [P0] · Why: React discards and re-renders, causing flicker. Apply: no `Date.now()` or random in render, match locale/timezone, suppress carefully. Fails: a timestamp differing between server and client.
- `FW.10.03` **Progressive hydration** [P1] · Why: interactive sooner on priority regions. Apply: hydrate above-the-fold first, defer the rest. Fails: nothing interactive until the full bundle loads.
- `FW.10.04` **Islands architecture** [P1] · Why: ship JS only for interactive parts. Apply: static HTML with hydrated islands, `client:visible`/`client:idle`. Fails: hydrating the whole page for one menu.
- `FW.10.05` **Server components boundaries** [P1] · Why: `"use client"` marks the interactive surface. Apply: keep boundaries low, pass serializable props. Fails: passing functions from server to client.
- `FW.10.06` **Serialization boundary** [P0] · Why: only serializable data crosses. Apply: plain objects, dates as strings, no class instances. Fails: a `Map` arriving as an empty object.
- `FW.10.07` **Streaming and Suspense** [P1] · Why: progressive HTML. Apply: fallback per slow region, flush the shell early. Fails: the fallback replacing content that already streamed.
- `FW.10.08` **Selective hydration** [P2] · Why: prioritize interaction. Apply: hydrate on interaction (`client:only`-like) for heavy widgets. Fails: a chart hydrating before it is visible.
- `FW.10.09` **Double render cost** [P1] · Why: SSR renders twice (server + client). Apply: keep components cheap, memoize heavy derived data server-side. Fails: a 200ms component rendered twice on every request.
- `FW.10.10` **No-JS baseline** [P1] · Why: resilience and SEO. Apply: core content and navigation work without JS, forms degrade to POST. Fails: a blank page when the bundle fails.
- `FW.10.11` **Hydration error recovery** [P1] · Why: a mismatch can blank the app. Apply: error boundary around the root, log mismatch details, fix the source. Fails: a white screen from one bad locale format.
