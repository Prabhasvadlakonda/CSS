# D08 · Tooling & build — 8 sections · 70 concepts

> Load sections on demand. IDs are stable; never renumber.

## §1 Package management & semver — 9

- `TOOL.01.01` **Dependency vs devDependency** [P0] · Why: affects install size and audit surface. Apply: runtime code in `dependencies`, build/test tooling in `devDependencies`. Fails: a bundler shipped to production.
- `TOOL.01.02` **Lockfiles** [P0] · Why: reproducible installs. Apply: commit one lockfile per package manager; never mix managers. Fails: CI installing different versions than local.
- `TOOL.01.03` **Semver ranges** [P1] · Why: controls upgrade risk. Apply: `^` for apps, exact pins for critical tooling, `~` for patch-only. Fails: a minor bump breaking the build overnight.
- `TOOL.01.04` **Peer dependencies** [P1] · Why: plugin version alignment. Apply: declare a range, let the app choose, test the supported matrix. Fails: two copies of React in one bundle.
- `TOOL.01.05` **Overrides and resolutions** [P2] · Why: fixes transitive vulnerabilities. Apply: `overrides` with a comment and a follow-up removal. Fails: a permanent fork of a patched dependency.
- `TOOL.01.06` **Deduplication** [P1] · Why: duplicate packages bloat bundles. Apply: `npm ls pkg`, dedupe, align ranges. Fails: five copies of the same date library.
- `TOOL.01.07` **Supply chain hygiene** [P0] · Why: install scripts execute code. Apply: lockfile review, `--ignore-scripts` where possible, provenance, audit in CI. Fails: a typosquatted package exfiltrating env tokens.
- `TOOL.01.08` **Package exports** [P1] · Why: controls what consumers can import. Apply: `exports` map with `import`/`require`/`types`, `sideEffects: false` when true. Fails: deep imports bypassing the public API.
- `TOOL.01.09` **Versioning strategy** [P1] · Why: coordination across apps. Apply: semantic versioning, changesets, one release process. Fails: a breaking change shipped as a patch.

## §2 Bundlers & dev servers — 10

- `TOOL.02.01` **Why a bundler** [P0] · Why: modules must become deployable assets. Apply: resolve, transform, bundle, split, hash. Fails: shipping 200 unbundled module requests.
- `TOOL.02.02` **Vite dev model** [P0] · Why: instant server start. Apply: native ESM in dev, dependency pre-bundling, Rollup build. Fails: CJS-only packages failing to pre-bundle.
- `TOOL.02.03` **Entry points** [P1] · Why: defines the graph. Apply: one entry per app, explicit secondary entries for workers. Fails: dead code pulled in from a barrel.
- `TOOL.02.04` **Code splitting** [P0] · Why: faster first load. Apply: route-level dynamic imports, vendor chunk strategy, preload next route. Fails: a single 2MB bundle.
- `TOOL.02.05` **Chunk naming and hashing** [P1] · Why: long-term caching. Apply: content hash in filenames, stable vendor chunks. Fails: every deploy invalidating all caches.
- `TOOL.02.06` **Tree shaking** [P0] · Why: removes unused exports. Apply: ESM, side-effect-free modules, avoid dynamic namespace imports. Fails: importing `* as _` defeating elimination.
- `TOOL.02.07` **Asset handling** [P1] · Why: images, fonts, and SVGs need rules. Apply: inline small assets under ~4KB, emit hashed files, set `publicPath`. Fails: fonts 404ing from a nested route.
- `TOOL.02.08` **Source maps** [P0] · Why: production debugging. Apply: hidden source maps uploaded to the error tracker, not served publicly. Fails: minified stack traces with no mapping.
- `TOOL.02.09` **Bundle analysis** [P0] · Why: you cannot fix what you do not see. Apply: `rollup-plugin-visualizer` or `webpack-bundle-analyzer` in CI, budget check. Fails: a 300KB chart library added for one sparkline.
- `TOOL.02.10` **Build determinism** [P1] · Why: reproducible artifacts and cache hits. Apply: pin tool versions, sort output, avoid timestamps in the bundle. Fails: every CI run producing a different hash.

## §3 Transpilation & browser targets — 8

- `TOOL.03.01` **Target baseline** [P0] · Why: determines syntax output and polyfills. Apply: define supported browsers, then `browserslist` or esbuild target. Fails: shipping optional chaining to a browser that cannot parse it.
- `TOOL.03.02` **Polyfills vs transforms** [P1] · Why: syntax can be compiled, APIs cannot. Apply: core-js for missing APIs, transform for syntax; load conditionally. Fails: `Promise` undefined on an old browser with no polyfill.
- `TOOL.03.03` **Differential serving** [P2] · Why: modern browsers get smaller code. Apply: `type="module"` plus a legacy nomodule bundle, or accept a modern baseline. Fails: 40% extra bytes for browsers nobody uses.
- `TOOL.03.04` **CSS targets** [P1] · Why: nesting and modern functions need fallbacks. Apply: Lightning CSS or PostCSS with the same browserslist. Fails: `oklch()` rendering black in older Safari.
- `TOOL.03.05` **TypeScript transpile-only** [P1] · Why: speed, but no type checking. Apply: bundler transpiles, `tsc --noEmit` in CI. Fails: type errors discovered only in review.
- `TOOL.03.06` **JSX transform** [P2] · Why: affects imports and bundle size. Apply: automatic runtime, no `React` import needed. Fails: `React is not defined` from a classic transform mismatch.
- `TOOL.03.07` **Minification** [P1] · Why: smaller payload. Apply: esbuild/terser, keep names for error tracking or map them. Fails: class names mangled and broke string-based selectors.
- `TOOL.03.08` **Feature detection at runtime** [P1] · Why: not everything is compile-time. Apply: `CSS.supports`, dynamic import for optional heavy features. Fails: a syntax error from a parser that cannot skip unknown syntax.

## §4 Linting, formatting, type checking — 8

- `TOOL.04.01` **ESLint role** [P0] · Why: catches bugs and enforces conventions. Apply: flat config, typed rules for app code, framework plugins. Fails: rules enabled that nobody intends to follow.
- `TOOL.04.02` **Rule severity** [P1] · Why: warnings get ignored. Apply: errors for correctness, warnings for style, zero for deprecated. Fails: 400 warnings and no one reading them.
- `TOOL.04.03` **Formatter separation** [P0] · Why: style debates waste reviews. Apply: Prettier or Biome formats, ESLint does not. Fails: two tools fighting over the same line.
- `TOOL.04.04` **Editor integration** [P1] · Why: fast feedback. Apply: format on save, lint on save, share `.vscode/settings.json`. Fails: formatting churn in every commit.
- `TOOL.04.05` **Type checking in CI** [P0] · Why: types are a test suite. Apply: `tsc --noEmit` on every PR, fail the build. Fails: `any` accumulating until the check is disabled.
- `TOOL.04.06` **Pre-commit hooks** [P1] · Why: stop broken code entering history. Apply: lint-staged on changed files, keep it under 5s. Fails: a 40s hook that everyone bypasses with `--no-verify`.
- `TOOL.04.07` **Custom rules** [P2] · Why: encode project-specific invariants. Apply: forbid deep imports, raw colors, and `dangerouslySetInnerHTML`. Fails: conventions documented but never enforced.
- `TOOL.04.08` **Incremental checks** [P1] · Why: repo-wide checks get slow. Apply: cache ESLint/TS, check only changed packages, `tsc --incremental`. Fails: a 6-minute PR check that developers skip.

## §5 Git workflow & code review — 9

- `TOOL.05.01` **Branch strategy** [P1] · Why: coordinates work and releases. Apply: trunk-based with short-lived branches, or release branches for versioned products. Fails: a two-week branch that conflicts everywhere.
- `TOOL.05.02` **Commit hygiene** [P1] · Why: history is documentation. Apply: imperative subject ≤72 chars, body explains why, one logical change. Fails: "fix stuff" commits.
- `TOOL.05.03` **Rebase vs merge** [P2] · Why: history shape and conflict handling. Apply: rebase local, merge to main, never rewrite shared branches. Fails: force-pushing a branch someone else pulled.
- `TOOL.05.04` **PR scope** [P0] · Why: review quality degrades with size. Apply: one concern per PR, under ~400 changed lines, screenshots for UI. Fails: a 3,000-line PR approved without reading.
- `TOOL.05.05` **Review checklist** [P0] · Why: consistency across reviewers. Apply: correctness, states, a11y, responsive, tests, naming, security. Fails: reviews that only check formatting.
- `TOOL.05.06` **Draft PRs** [P2] · Why: early feedback. Apply: draft for direction, ready for line review. Fails: review comments on code that will be rewritten.
- `TOOL.05.07` **Conflicts** [P1] · Why: resolution errors ship bugs. Apply: resolve with the author, rerun tests, review the merged result. Fails: a silently dropped import during conflict resolution.
- `TOOL.05.08` **Revert strategy** [P1] · Why: fast recovery beats perfect fixes. Apply: revert the merge, then fix forward with a test. Fails: hotfixing forward at 2am with no test.
- `TOOL.05.09` **Conventional commits and changelog** [P2] · Why: automated releases. Apply: `feat:`, `fix:`, `chore:`, generated changelog. Fails: a user-facing feature missing from release notes.

## §6 CI/CD & deployment — 9

- `TOOL.06.01` **Pipeline stages** [P0] · Why: catches issues before users do. Apply: install → lint → typecheck → test → build → deploy preview → deploy prod. Fails: deploying without a build step.
- `TOOL.06.02` **Caching** [P1] · Why: CI time is developer time. Apply: cache package manager and build outputs keyed by lockfile hash. Fails: a 12-minute install on every push.
- `TOOL.06.03` **Preview deployments** [P0] · Why: review the real thing. Apply: per-PR URL with seeded data, linked in the PR. Fails: approving UI from screenshots only.
- `TOOL.06.04` **Environment promotion** [P1] · Why: same artifact across stages. Apply: build once, promote the artifact, config via env vars. Fails: rebuilding per environment and drifting.
- `TOOL.06.05` **Atomic deploy and rollback** [P0] · Why: partial deploys break users. Apply: immutable releases, health checks, instant rollback. Fails: half the CDN serving new HTML with old JS.
- `TOOL.06.06` **Cache invalidation** [P1] · Why: stale HTML references missing chunks. Apply: short HTML TTL, immutable hashed assets, purge on release. Fails: "Failed to fetch dynamically imported module".
- `TOOL.06.07` **Smoke tests post-deploy** [P1] · Why: catches environment-only failures. Apply: hit key routes, assert status and a known string. Fails: a broken prod login discovered by users.
- `TOOL.06.08` **Observability hooks** [P1] · Why: you need to know before users complain. Apply: error tracking, RUM, release tags, alerts on error rate. Fails: a blank screen with no signal.
- `TOOL.06.09` **Secrets in CI** [P0] · Why: leaked tokens are permanent. Apply: scoped secrets, no echo, mask in logs, rotate on exposure. Fails: a token printed in a failed build log.

## §7 Env config, secrets, feature flags — 9

- `TOOL.07.01` **Build-time vs runtime config** [P0] · Why: wrong choice blocks deploys. Apply: public build constants inlined, environment-specific values fetched at runtime. Fails: one bundle per environment rebuilt from scratch.
- `TOOL.07.02` **Public env vars** [P0] · Why: anything in the bundle is readable. Apply: only non-secret values, prefix conventions (`VITE_`, `NEXT_PUBLIC_`). Fails: an API key in client JS.
- `TOOL.07.03` **Config validation** [P1] · Why: fail at boot, not mid-flow. Apply: schema-validate env on startup, list missing keys. Fails: `undefined` base URL causing silent 404s.
- `TOOL.07.04` **Feature flags** [P0] · Why: decouple deploy from release. Apply: server-evaluated flags, typed keys, default off, remove after rollout. Fails: 60 permanent flags and untested combinations.
- `TOOL.07.05` **Kill switches** [P1] · Why: incident response without a deploy. Apply: a flag that disables a risky feature instantly. Fails: a broken integration requiring a 20-minute release.
- `TOOL.07.06` **Flag debt** [P1] · Why: stale flags rot. Apply: owner and expiry per flag, cleanup task at rollout. Fails: dead branches nobody dares remove.
- `TOOL.07.07` **Experiments vs flags** [P2] · Why: different lifecycles and analysis. Apply: flags for rollout, experiments for measurement with assignment and exposure. Fails: an experiment with no control group.
- `TOOL.07.08` **Local development parity** [P1] · Why: "works on my machine" wastes days. Apply: `.env.example`, docker or devcontainer, seeded fixtures. Fails: prod-only bugs from a different Node version.
- `TOOL.07.09` **Secret rotation** [P1] · Why: reduces blast radius. Apply: short-lived credentials, dual-key rotation, no secrets in git history. Fails: a leaked key valid for years.

## §8 Monorepos & workspace structure — 8

- `TOOL.08.01` **When a monorepo** [P1] · Why: enables shared code but adds tooling cost. Apply: multiple deployables with shared packages; skip it for a single app. Fails: a monorepo with one package and three tools.
- `TOOL.08.02` **Workspace layout** [P0] · Why: boundaries prevent spaghetti. Apply: `apps/*` for deployables, `packages/*` for libraries, clear ownership. Fails: importing app code from another app.
- `TOOL.08.03` **Task orchestration** [P1] · Why: builds must be parallel and cached. Apply: Turborepo/Nx pipeline graph, remote cache. Fails: rebuilding every package on every change.
- `TOOL.08.04` **Internal package versioning** [P1] · Why: publishing and consuming shared code. Apply: workspace protocol, changesets, or always-latest internal resolution. Fails: two versions of the UI kit in one app.
- `TOOL.08.05` **Boundary enforcement** [P0] · Why: architecture erodes without rules. Apply: lint rules on import paths, public entry files, dependency graph checks. Fails: a shared package importing UI that imports the app.
- `TOOL.08.06` **Shared configuration** [P1] · Why: consistency across packages. Apply: `tsconfig.base.json`, shared ESLint config, one browserslist. Fails: five TS strictness levels.
- `TOOL.08.07` **CI scoping** [P0] · Why: monorepo CI becomes unbearable. Apply: affected-only builds, path filters, required checks per app. Fails: a docs typo rebuilding six apps.
- `TOOL.08.08` **Release independence** [P2] · Why: deploy one app without the rest. Apply: per-app pipelines, independent version tags. Fails: a marketing copy change forcing a full-platform release.
