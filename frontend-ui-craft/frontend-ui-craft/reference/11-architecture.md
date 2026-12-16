# D11 · Architecture & patterns — 6 sections · 50 concepts

> Load sections on demand. IDs are stable; never renumber.

## §1 Component boundaries & design — 10

- `ARCH.01.01` **Single responsibility** [P0] · Why: components that do one thing compose. Apply: split rendering, data, and layout concerns. Fails: a component that fetches, formats, and owns a modal.
- `ARCH.01.02` **Boundary by change** [P1] · Why: modules should change for one reason. Apply: group by feature, not by file type. Fails: a `utils/` folder everyone edits.
- `ARCH.01.03` **Public API per component** [P0] · Why: internals change; contracts should not. Apply: props in, events out, no imports of internal files. Fails: an app importing `Button/styles.css`.
- `ARCH.01.04` **Container vs presentational** [P1] · Why: separates data from pixels. Apply: one connected wrapper per screen, pure children. Fails: fetch hooks scattered across leaf components.
- `ARCH.01.05` **Size thresholds** [P1] · Why: large components hide complexity. Apply: split at ~150 lines, >8 props, or nested conditionals >3 deep. Fails: a 700-line page nobody can review.
- `ARCH.01.06` **Composability** [P0] · Why: flexible without boolean explosion. Apply: children/slots/render props instead of `showHeader`, `showFooter`, `showIcon`. Fails: a Card with 14 boolean props.
- `ARCH.01.07` **Coupling** [P1] · Why: tight coupling makes change expensive. Apply: depend on props and interfaces, not concrete modules. Fails: a date picker importing the app store.
- `ARCH.01.08` **Cohesion** [P1] · Why: related code should live together. Apply: feature folder with component, hook, types, tests. Fails: a feature spread across 6 top-level folders.
- `ARCH.01.09` **State placement** [P0] · Why: the most common architectural mistake. Apply: as local as possible, lifted only when shared. Fails: form state in a global store for one page.
- `ARCH.01.10` **Dependency direction** [P0] · Why: prevents cycles. Apply: UI → hooks → domain → data access; never the reverse. Fails: a data layer importing a React component.

## §2 Module structure & dependency rules — 9

- `ARCH.02.01` **Feature-first structure** [P0] · Why: scales with the product. Apply: `features/billing/`, `features/auth/`, shared in `ui/` and `lib/`. Fails: `components/` with 200 unrelated files.
- `ARCH.02.02` **Layering** [P1] · Why: keeps business rules independent. Apply: presentation, application, domain, infrastructure. Fails: SQL strings inside a button component.
- `ARCH.02.03` **Barrel files** [P1] · Why: convenience vs tree shaking and cycles. Apply: one public barrel per feature; deep imports inside the feature. Fails: cross-feature imports through internal paths.
- `ARCH.02.04` **Import boundaries** [P0] · Why: architecture decays without enforcement. Apply: lint rules forbidding feature→feature and app→internal imports. Fails: a graph that is effectively one module.
- `ARCH.02.05` **Shared code threshold** [P1] · Why: premature abstraction is worse than duplication. Apply: extract on the third use with a known shape. Fails: a generic `DataTable` used by two screens.
- `ARCH.02.06` **Circular dependencies** [P1] · Why: runtime undefined values and broken HMR. Apply: move shared types to a leaf module, invert the dependency. Fails: `A imports B imports A` and one export is `undefined`.
- `ARCH.02.07` **Naming conventions** [P1] · Why: discoverability. Apply: domain vocabulary, consistent suffixes (`Page`, `Panel`, `Dialog`, `use*`). Fails: `Helper`, `Manager`, `Thing` names.
- `ARCH.02.08` **Colocation** [P0] · Why: locality of change. Apply: tests, styles, stories next to the component. Fails: a test folder mirroring the entire tree.
- `ARCH.02.09` **Public entry points** [P1] · Why: supports refactors. Apply: `index.ts` exporting only the supported API. Fails: every internal helper becoming a dependency.

## §3 Composition: compound, slots, HOC, render props — 10

- `ARCH.03.01` **Children as composition** [P0] · Why: the simplest and most flexible pattern. Apply: layout components accept children; let callers decide content. Fails: a `Layout` component with hard-coded sections.
- `ARCH.03.02` **Named slots** [P1] · Why: multiple insertion points. Apply: `header`, `footer`, `actions` props as nodes/fragments. Fails: 5 boolean props controlling what renders.
- `ARCH.03.03` **Compound components** [P1] · Why: expressive related APIs. Apply: `Tabs`, `TabList`, `Tab`, `TabPanel` sharing context. Fails: children used outside the family and crashing.
- `ARCH.03.04` **Render props** [P2] · Why: share behavior with full control. Apply: `children: (state) => ReactNode`, keep the render lightweight. Fails: nested render props four levels deep.
- `ARCH.03.05` **HOCs** [P2] · Why: legacy cross-cutting wrappers. Apply: prefer hooks; if used, forward refs and static properties. Fails: wrapper hell with unknown prop origins.
- `ARCH.03.06` **Custom hooks** [P0] · Why: the default reuse mechanism. Apply: one concern per hook, return a stable object, name after the capability. Fails: a `useEverything` hook.
- `ARCH.03.07` **Context as composition** [P1] · Why: avoids prop drilling inside a family. Apply: provider at the family root, `useX` throws outside. Fails: context used for global app state.
- `ARCH.03.08` **Controlled composition** [P1] · Why: the parent keeps control. Apply: value + onChange contract, no internal duplication. Fails: a child that keeps its own copy and desyncs.
- `ARCH.03.09` **Inversion of control** [P1] · Why: libraries should not own policy. Apply: accept callbacks, renderers, and config rather than hard-coding. Fails: a component that cannot be reused outside one screen.
- `ARCH.03.10` **Polymorphism** [P2] · Why: semantic flexibility. Apply: `as` prop with typed element, forward refs and props. Fails: a button rendered as an `<a>` without href semantics.

## §4 Cross-cutting: config, logging, error boundaries — 8

- `ARCH.04.01` **Config module** [P1] · Why: one validated source. Apply: parse env at startup, export typed config, never read `process.env` in components. Fails: a missing key discovered at click time.
- `ARCH.04.02` **Logging levels** [P0] · Why: signal vs noise. Apply: warn for handled problems, error for stopped operations, no debug in production. Fails: console flooded with render logs.
- `ARCH.04.03` **Error boundaries** [P0] · Why: isolate failures. Apply: one per route region, friendly fallback, report with context. Fails: a broken widget blanking the app.
- `ARCH.04.04` **Global error handling** [P1] · Why: catch what boundaries miss. Apply: `window.onerror`, `unhandledrejection`, report once, avoid loops. Fails: the same error reported 50 times.
- `ARCH.04.05` **Correlation IDs** [P2] · Why: trace one action across client and server. Apply: generate per request, log and return it, show it in error details. Fails: support unable to find a user's failed request.
- `ARCH.04.06` **Telemetry boundaries** [P1] · Why: PII must not leak into logs. Apply: redact fields at the logger, no request bodies, no tokens. Fails: an email address in an error report.
- `ARCH.04.07` **Feature configuration** [P1] · Why: behavior differs per tenant and environment. Apply: config object per deployment, defaults in code. Fails: `if (tenant === "acme")` scattered across components.
- `ARCH.04.08` **Abstraction for third parties** [P1] · Why: vendors change. Apply: wrap analytics, auth, and payments behind an internal interface. Fails: 200 files importing a vendor SDK directly.

## §5 Theming & white-labeling — 7

- `ARCH.05.01` **Theme as data** [P0] · Why: enables runtime and per-tenant changes. Apply: a theme object or CSS variable set, no conditionals in components. Fails: hard-coded brand colors in 40 files.
- `ARCH.05.02` **Token contract** [P0] · Why: the boundary between brand and components. Apply: document required semantic roles; components consume only those. Fails: a new brand missing a role and rendering black text.
- `ARCH.05.03` **Per-tenant theming** [P1] · Why: white-label products. Apply: load tenant tokens at runtime, scope via a data attribute or class. Fails: a rebuild per customer.
- `ARCH.05.04` **Theme validation** [P1] · Why: brand colors can break accessibility. Apply: compute contrast at build or load, warn on failures, provide safe fallbacks. Fails: white text on a yellow brand.
- `ARCH.05.05` **Dark/light/high-contrast** [P1] · Why: three modes, not two. Apply: token remaps, test each with real content, support system preference. Fails: high-contrast mode that only inverts.
- `ARCH.05.06` **Brand assets** [P1] · Why: logos and imagery differ per tenant. Apply: asset manifest with fallbacks, dimensions, and alt text. Fails: a missing logo breaking layout.
- `ARCH.05.07` **Theme testing** [P0] · Why: regressions hide in the second theme. Apply: visual tests in each theme, contrast checks in CI. Fails: a dark-mode modal with white-on-white text.

## §6 Legacy migration & incremental adoption — 6

- `ARCH.06.01` **Strangler pattern** [P0] · Why: rewrites fail; incremental replacement works. Apply: route or component replace behind a stable shell. Fails: a two-year rewrite with no shipped value.
- `ARCH.06.02` **Adapter layer** [P1] · Why: old and new must coexist. Apply: wrap legacy APIs behind the new interface, migrate consumers gradually. Fails: every new component importing the legacy store.
- `ARCH.06.03` **Migration order** [P1] · Why: sequencing determines risk. Apply: highest-churn screens first, shared foundations before pages. Fails: rewriting the design system while shipping no features.
- `ARCH.06.04` **Behavior preservation** [P0] · Why: the migration must not regress users. Apply: characterization tests or snapshots before the rewrite. Fails: a "cleaner" form that lost a required field.
- `ARCH.06.05` **Design debt tracking** [P2] · Why: migrations stall without visibility. Apply: a debt list with owners and a ratchet (no new violations). Fails: the old system growing while the new one is built.
- `ARCH.06.06` **Removal criteria** [P1] · Why: dead code persists without a finish line. Apply: delete the legacy path when usage hits zero and a release has passed. Fails: two systems maintained forever.
