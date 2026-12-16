# D15 · Testing & quality — 6 sections · 50 concepts

> Load sections on demand. IDs are stable; never renumber.

## §1 Test strategy: pyramid vs trophy — 9

- `TEST.01.01` **Test pyramid** [P1] · Why: cost per test rises with scope. Apply: many unit, fewer integration, few E2E. Fails: 400 E2E tests that take 90 minutes.
- `TEST.01.02` **Testing trophy** [P1] · Why: frontend value concentrates in integration. Apply: heavy integration, light unit, focused E2E. Fails: unit-testing implementation details that break on refactor.
- `TEST.01.03` **What to test** [P0] · Why: coverage percentage is not quality. Apply: user-visible behavior, business rules, edge cases, error paths. Fails: 100% coverage of getters.
- `TEST.01.04` **Test behavior, not implementation** [P0] · Why: refactors should not break tests. Apply: query by role/label/text, assert outcomes. Fails: tests failing after renaming an internal state variable.
- `TEST.01.05` **Risk-based prioritization** [P1] · Why: effort is finite. Apply: money, auth, and data loss get the deepest coverage. Fails: exhaustive tests for a footer.
- `TEST.01.06` **Confidence vs cost** [P1] · Why: every test is maintenance. Apply: delete tests that never fail or duplicate coverage. Fails: a slow suite nobody trusts.
- `TEST.01.07` **Regression tests for bugs** [P0] · Why: a fixed bug must stay fixed. Apply: write the failing test first, then fix. Fails: the same bug returning in three months.
- `TEST.01.08` **Test data** [P1] · Why: fixtures determine realism. Apply: factories with overrides, boundary values, no production data. Fails: tests passing with a 10-item list but failing at 10,000.
- `TEST.01.09` **Coverage meaning** [P2] · Why: misleading if treated as a target. Apply: use for gaps, not as a KPI; track critical-path coverage. Fails: gaming coverage with assertion-free tests.

## §2 Unit & component tests — 9

- `TEST.02.01` **Unit scope** [P0] · Why: fast feedback on logic. Apply: pure functions, formatters, reducers, validators. Fails: unit tests mocking six modules to test a button.
- `TEST.02.02` **Component tests** [P1] · Why: verifies rendering and interaction. Apply: render with providers, interact as a user, assert DOM. Fails: snapshot-only tests that never assert behavior.
- `TEST.02.03` **Query priority** [P0] · Why: accessible queries double as a11y checks. Apply: role → label → text → test id last. Fails: `data-testid` everywhere, hiding broken labels.
- `TEST.02.04` **User events** [P1] · Why: real interaction semantics. Apply: `userEvent` over `fireEvent` for typing, clicking, keyboard. Fails: a click test that misses focus behavior.
- `TEST.02.05` **Async assertions** [P0] · Why: flakiness comes from timing. Apply: `findBy*`, `waitFor`, never arbitrary sleeps. Fails: a test that passes only on fast CI machines.
- `TEST.02.06` **Mocking boundaries** [P1] · Why: mock the network, not your own modules. Apply: MSW/fetch mock at the boundary, real component logic. Fails: mocking a hook and testing nothing.
- `TEST.02.07` **Snapshots** [P2] · Why: they rot and get approved blindly. Apply: small, intentional snapshots; never for whole pages. Fails: a 2,000-line snapshot updated without review.
- `TEST.02.08` **State variations** [P0] · Why: the UI has more states than the happy path. Apply: test loading, empty, error, long content, disabled. Fails: an empty state that crashes in production.
- `TEST.02.09` **Test isolation** [P0] · Why: order dependence destroys trust. Apply: fresh state per test, no shared mutable globals, cleanup. Fails: a suite passing alone and failing together.

## §3 Integration & contract tests — 8

- `TEST.03.01` **Integration scope** [P0] · Why: catches wiring bugs unit tests miss. Apply: route + data + UI together against a test server. Fails: a form that validates but never submits.
- `TEST.03.02` **API contract tests** [P1] · Why: frontend and backend drift. Apply: schema validation against real responses, generated types. Fails: a renamed field rendering blank.
- `TEST.03.03` **MSW and network mocking** [P1] · Why: deterministic and fast. Apply: handlers per test, realistic latency and errors. Fails: tests that assume instant responses.
- `TEST.03.04` **Database integration** [P1] · Why: queries fail in ways mocks cannot show. Apply: ephemeral DB, migrations, seed, rollback per test. Fails: a query that works only on the dev dataset.
- `TEST.03.05` **Auth flows** [P0] · Why: the highest-risk path. Apply: login, refresh, expiry, logout, forbidden access. Fails: a session refresh broken in production.
- `TEST.03.06` **Error path integration** [P0] · Why: failures are the untested majority. Apply: 401, 403, 404, 422, 429, 500, timeout, offline. Fails: a 500 rendering a blank screen.
- `TEST.03.07` **Boundary validation** [P1] · Why: untrusted input is the norm. Apply: malformed payloads, missing fields, wrong types, oversized. Fails: `JSON.parse` of an HTML error page crashing the app.
- `TEST.03.08` **Test environment parity** [P1] · Why: "works in tests" means little otherwise. Apply: same runtime version, same env shape, seeded config. Fails: a date test passing in UTC and failing locally.

## §4 E2E & browser automation — 9

- `TEST.04.01` **E2E scope** [P0] · Why: only real browsers prove the whole path. Apply: critical journeys: signup, login, checkout, core task. Fails: 200 E2E tests duplicating unit coverage.
- `TEST.04.02` **Selector strategy** [P0] · Why: brittle selectors cause flake. Apply: role/label/text first, stable `data-testid` when necessary. Fails: `.css-1x2y3z` selectors changing daily.
- `TEST.04.03` **Waiting strategy** [P0] · Why: fixed sleeps are the flake factory. Apply: wait for UI state, network idle, or specific responses. Fails: `waitForTimeout(3000)` on every step.
- `TEST.04.04` **Test isolation** [P1] · Why: shared accounts and data collide. Apply: unique users per run, API setup, cleanup. Fails: parallel runs failing on the same record.
- `TEST.04.05` **Auth state reuse** [P1] · Why: login on every test is slow and flaky. Apply: storage state per role, refreshed when needed. Fails: 30 logins per suite.
- `TEST.04.06` **Visual assertions** [P2] · Why: catches layout regressions. Apply: stable screenshots, disable animations, mask dynamic regions. Fails: diffs from a clock or random avatar.
- `TEST.04.07` **Cross-browser** [P1] · Why: Safari and Firefox differ. Apply: run critical paths on Chromium, WebKit, Firefox. Fails: a date input broken only in Safari.
- `TEST.04.08` **Failure artifacts** [P1] · Why: debugging CI is otherwise blind. Apply: trace, video, screenshot, console logs on failure. Fails: "expected true, received false" with no context.
- `TEST.04.09` **Flake policy** [P0] · Why: flaky tests train people to ignore red. Apply: quarantine, fix or delete within a sprint, track rate. Fails: rerunning until green.

## §5 Visual regression & a11y automation — 8

- `TEST.05.01` **Visual regression value** [P1] · Why: CSS changes break layouts silently. Apply: screenshot key components and pages per breakpoint. Fails: a broken mobile nav merged because tests only ran at 1280.
- `TEST.05.02` **Determinism** [P1] · Why: visual diffs are noisy. Apply: fixed viewport, fonts loaded, animations off, masks for clocks/avatars. Fails: every run produces 12 diffs.
- `TEST.05.03` **Thresholds** [P1] · Why: anti-aliasing differs per platform. Apply: small pixel tolerance, run in a fixed container. Fails: baseline captured on macOS compared on Linux.
- `TEST.05.04` **Component vs page snapshots** [P1] · Why: blast radius. Apply: component-level for the design system, page-level for key routes. Fails: one page snapshot covering 40 components.
- `TEST.05.05` **Axe automation** [P0] · Why: catches real a11y defects cheaply. Apply: scan each route and component state, fail on serious/critical. Fails: only scanning the home page.
- `TEST.05.06` **Keyboard automation** [P1] · Why: tab order regressions are invisible to axe. Apply: script Tab/Enter/Escape flows for dialogs and menus. Fails: a modal that traps focus incorrectly.
- `TEST.05.07` **Contrast checks** [P1] · Why: token changes can break ratios. Apply: compute contrast on rendered colors, test both themes. Fails: a brand refresh failing 3:1.
- `TEST.05.08` **a11y in code review** [P0] · Why: automation misses semantics. Apply: a checklist item for labels, roles, and focus. Fails: a custom dropdown merged without keyboard support.

## §6 Quality gates, flake control, fixtures — 7

- `TEST.06.01` **Required checks** [P0] · Why: green must mean something. Apply: typecheck, lint, unit, integration, build, preview. Fails: merging with failing checks bypassed.
- `TEST.06.02` **Fast feedback** [P1] · Why: slow checks get skipped. Apply: parallel shards, affected-only runs, cache. Fails: a 40-minute PR pipeline.
- `TEST.06.03` **Flake metrics** [P1] · Why: invisible flake erodes trust. Apply: track failure rate per test, quarantine above threshold. Fails: a suite that fails 15% of runs.
- `TEST.06.04` **Fixtures and factories** [P1] · Why: realistic, maintainable data. Apply: one factory per entity with defaults and overrides. Fails: copy-pasted 60-line objects.
- `TEST.06.05` **Clock and randomness** [P0] · Why: tests must be deterministic. Apply: inject time, freeze clock, seed random. Fails: a test failing at month boundaries.
- `TEST.06.06` **Contract and schema drift** [P1] · Why: types lie at runtime. Apply: validate fixtures against the schema in CI. Fails: a test fixture missing a newly required field.
- `TEST.06.07` **Test review** [P2] · Why: tests are code. Apply: names state behavior, arrange-act-assert, no logic in tests. Fails: a 200-line test with conditionals.
