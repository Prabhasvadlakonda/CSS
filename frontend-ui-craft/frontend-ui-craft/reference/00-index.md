# Master index - 22 domains · 160 sections · 1,528 concept entries

The skill's completeness ledger. Every concept is owned by the domain in its ID
prefix; the Cross-domain ownership table names the owner for five recurring
themes. Related domains may restate a rule in their own context as deliberate
reinforcement. When two reference copies differ, the owner's version wins;
`SKILL.md` and its verification gates always take precedence over any reference.
Read sections on demand, never the whole set.

Counts are concept entries, not a deduplicated rule count. Cross-domain
reinforcement means a few rules appear in two domains with local context.

## Budget summary

| # | Prefix | Domain | § | Concepts | File |
|---|---|---|---:|---:|---|
| 01 | WEB | Web platform basics | 8 | 60 | `01-web-platform.md` |
| 02 | HTML | HTML & semantics | 6 | 50 | `02-html-semantics.md` |
| 03 | CSS | CSS core | 10 | 123 | `03-css-core.md` |
| 04 | LAY | Layout & responsive | 8 | 90 | `04-layout-responsive.md` |
| 05 | JS | JavaScript core | 12 | 150 | `05-javascript-core.md` |
| 06 | API | Browser APIs & runtime | 8 | 70 | `06-browser-apis.md` |
| 07 | TS | TypeScript | 6 | 60 | `07-typescript.md` |
| 08 | TOOL | Tooling & build | 8 | 70 | `08-tooling-build.md` |
| 09 | FW | Frameworks | 10 | 110 | `09-frameworks.md` |
| 10 | DATA | State & data | 7 | 60 | `10-state-data.md` |
| 11 | ARCH | Architecture & patterns | 6 | 50 | `11-architecture.md` |
| 12 | PERF | Performance | 7 | 60 | `12-performance.md` |
| 13 | A11Y | Accessibility | 6 | 50 | `13-accessibility.md` |
| 14 | SEC | Security | 6 | 45 | `14-security.md` |
| 15 | TEST | Testing & quality | 6 | 50 | `15-testing.md` |
| 16 | VIS | Visual design fundamentals | 10 | 110 | `16-visual-design.md` |
| 17 | UX | UX research & process | 8 | 80 | `17-ux-research.md` |
| 18 | IXD | Interaction design & motion | 6 | 55 | `18-interaction-motion.md` |
| 19 | DS | Design systems | 6 | 55 | `19-design-systems.md` |
| 20 | IA | IA & content | 5 | 40 | `20-ia-content.md` |
| 21 | PROD | Product strategy & metrics | 5 | 40 | `21-product-metrics.md` |
| 22 | EMG | Specialized & emerging | 6 | 50 | `22-emerging.md` |
| | | **Total** | **160** | **1,528** | |

## Section map

### WEB — 8 § · 60
1. Request lifecycle & DNS — 8
2. HTTP semantics, methods, status codes — 9
3. Headers, cookies, caching primitives — 8
4. Rendering pipeline: DOM → CSSOM → layout → paint → composite — 9
5. DOM, BOM, and the window model — 7
6. Origins, same-origin policy, CORS — 8
7. Modern delivery: CDN, compression, HTTP/2–3 — 6
8. Encoding, charsets, internationalization — 5

### HTML — 6 § · 50
1. Document structure & metadata — 8
2. Semantic elements & landmark structure — 10
3. Forms & input types — 10
4. Media: img, picture, video, audio — 8
5. Tables, lists, details/dialog — 7
6. SEO, social metadata, structured data — 7

### CSS — 10 § · 123
1. Syntax, selectors, combinators — 15
2. Cascade, specificity, inheritance, layers — 14
3. Box model & sizing — 12
4. Units, values, functions — 12
5. Typography properties — 12
6. Color, backgrounds, gradients — 12
7. Borders, radius, shadows, filters — 11
8. Custom properties & theming — 11
9. Transforms, transitions, animations — 13
10. Stacking, containment, overflow, clipping — 11

### LAY — 8 § · 90
1. Normal flow, display, formatting contexts — 11
2. Flexbox — 14
3. Grid — 14
4. Positioning & containing blocks — 11
5. Responsive strategy & breakpoints — 12
6. Container queries, subgrid, :has() — 11
7. Fluid sizing and intrinsic layout — 9
8. Page shells: sidebar, holy grail, dashboard — 8

### JS — 12 § · 150
1. Types, coercion, equality — 15
2. Variables, scope, hoisting — 12
3. Functions, closures, this — 15
4. Objects, prototypes, classes — 13
5. Arrays & iteration — 12
6. Modules (ESM/CJS) — 10
7. Async: callbacks → promises — 15
8. Event loop, microtasks, concurrency — 12
9. Errors & control flow — 10
10. Iterators, generators, collections — 10
11. Functional patterns & immutability — 13
12. Modern syntax & idioms — 13

### API — 8 § · 70
1. Events & propagation — 10
2. DOM manipulation & render performance — 10
3. Fetch, streams, AbortController — 10
4. Storage: cookies, localStorage, IndexedDB — 9
5. Observers: Intersection/Resize/Mutation — 8
6. Workers & off-main-thread work — 8
7. History, navigation, URL, clipboard, drag — 8
8. Permissions, notifications, device APIs — 7

### TS — 6 § · 60
1. Types, inference, annotations — 11
2. Unions, narrowing, discriminated unions — 11
3. Generics & constraints — 11
4. Utility, mapped, conditional types — 10
5. Modules, declaration files, config — 9
6. Type-safe UI & data patterns — 8

### TOOL — 8 § · 70
1. Package management & semver — 9
2. Bundlers & dev servers — 10
3. Transpilation & browser targets — 8
4. Linting, formatting, type checking — 8
5. Git workflow & code review — 9
6. CI/CD & deployment — 9
7. Env config, secrets, feature flags — 9
8. Monorepos & workspace structure — 8

### FW — 10 § · 110
1. Rendering models: CSR/SSR/SSG/ISR/streaming — 12
2. Components, props, composition — 12
3. State & reactivity model — 12
4. Effects & lifecycle — 11
5. Lists, keys, reconciliation — 10
6. Forms & controlled inputs — 10
7. Routing & navigation — 10
8. Data fetching & caching layer — 12
9. Framework comparison & selection — 10
10. Hydration, islands, partial rendering — 11

### DATA — 7 § · 60
1. State taxonomy (local/shared/server/URL/form) — 10
2. State libraries & patterns — 9
3. Server state & cache invalidation — 10
4. Optimistic updates & offline — 8
5. URL as state & deep linking — 8
6. Realtime: WebSocket/SSE/polling — 8
7. Data modeling & normalization — 7

### ARCH — 6 § · 50
1. Component boundaries & design — 10
2. Module structure & dependency rules — 9
3. Composition: compound, slots, HOC, render props — 10
4. Cross-cutting: config, logging, error boundaries — 8
5. Theming & white-labeling — 7
6. Legacy migration & incremental adoption — 6

### PERF — 7 § · 60
1. Core Web Vitals & measurement — 10
2. Loading strategy & critical path — 9
3. JS performance & bundle budgets — 9
4. Images, video, fonts — 9
5. CSS performance & rendering cost — 8
6. Caching & network strategy — 8
7. Runtime: memory, long tasks, profiling — 7

### A11Y — 6 § · 50
1. WCAG model, levels, legal — 9
2. Semantics & screen-reader flow — 9
3. Keyboard & focus management — 9
4. Contrast, color independence, motion — 8
5. Forms, errors, live regions — 8
6. Audit tooling + manual testing — 7

### SEC — 6 § · 45
1. Threat model & trust boundaries — 8
2. XSS, output encoding, CSP — 9
3. CSRF, CORS, cookies, sessions — 8
4. AuthN/AuthZ in the UI — 8
5. Secrets, storage, supply chain — 7
6. Privacy, PII, third-party risk — 5

### TEST — 6 § · 50
1. Test strategy: pyramid vs trophy — 9
2. Unit & component tests — 9
3. Integration & contract tests — 8
4. E2E & browser automation — 9
5. Visual regression & a11y automation — 8
6. Quality gates, flake control, fixtures — 7

### VIS — 10 § · 110
1. Art direction & visual concept — 11
2. Layout & composition — 12
3. Spacing & rhythm systems — 11
4. Typography: scale, pairing, hierarchy — 13
5. Color theory & color systems — 13
6. Contrast, hierarchy, focal point — 11
7. Iconography & illustration — 10
8. Imagery & photography — 9
9. Depth: elevation, shadow, radius, texture — 10
10. Brand expression & personality — 10

### UX — 8 § · 80
1. Discovery & problem framing — 11
2. Research methods — 12
3. Personas, JTBD, mental models — 10
4. Journey maps & service blueprints — 10
5. Information architecture & flows — 10
6. Prototyping & fidelity choices — 9
7. Usability testing & synthesis — 9
8. Process, critique, handoff — 9

### IXD — 6 § · 55
1. Interaction states & feedback — 10
2. Micro-interactions & affordances — 9
3. Motion principles & easing — 11
4. Transitions & page choreography — 9
5. Gestures, touch, hover intent — 8
6. Motion specs & prototypes — 8

### DS — 6 § · 55
1. Design tokens & naming — 11
2. Component API design — 10
3. Documentation & usage guidance — 9
4. Theming, modes, density — 9
5. Governance, versioning, contribution — 8
6. Adoption, drift, audits — 8

### IA — 5 § · 40
1. Navigation models & wayfinding — 9
2. Labeling, taxonomy, search — 8
3. Microcopy & UI writing — 9
4. Content structure & scanning patterns — 7
5. Localization & i18n UX — 7

### PROD — 5 § · 40
1. Product framing & value proposition — 9
2. Metrics: funnels, retention, HEART — 9
3. Experimentation & A/B testing — 8
4. Conversion & pricing psychology — 7
5. Stakeholders, prioritization, roadmap — 7

### EMG — 6 § · 50
1. PWA & offline-first — 9
2. Mobile & cross-platform — 9
3. 3D, WebGL, canvas, immersive — 8
4. Data visualization & dashboards — 9
5. AI-native UX: chat, agents, streaming, trust — 9
6. Voice, AR, emerging input — 6

## Cross-domain ownership

Five cross-domain themes have one authoritative reference owner. This table is
not the full ownership map: every other concept is owned by its ID-prefix
domain. Other domains restate these themes for local context; the owner's copy
wins if reference copies conflict, while `SKILL.md` always overrides both.

| Theme | Owner | Canonical sections | Also referenced in |
|---|---|---|---|
| Accessibility mechanics | `13` A11Y | §1–6 | 02, 16, 18, 19 |
| Responsive mechanics | `04` LAY | §1–8 | 03, 16, 22 |
| Motion mechanics | `18` IXD | §1–6 | 03, 16, 19 |
| Tokens & theming | `19` DS | §1–6 | 03, 16, 18 |
| Content/copy | `20` IA | §1–5 | 16, 17, 18, 21 |

## Reading protocol

1. Router picks files and sections.
2. Read only those sections; stop when the decision is answerable.
3. If a concept references another ID, load that section only if the decision
   depends on it.
4. Never read a whole reference file for a single concept. Use search.
5. If a needed concept is missing, note the gap instead of inventing one.
