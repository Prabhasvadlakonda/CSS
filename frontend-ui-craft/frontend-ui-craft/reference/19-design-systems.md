# D19 · Design systems — 6 sections · 55 concepts

> Owner of tokens and theming. Other domains reference §1, §4.
> IDs are stable; never renumber.

## §1 Design tokens & naming — 11

- `DS.01.01` **Token definition** [P0] · Why: the atom of a design system. Apply: named values for color, space, type, radius, shadow, motion, z-index. Fails: a "design system" that is only components.
- `DS.01.02` **Three tiers** [P0] · Why: separates brand from meaning from usage. Apply: primitive → semantic → component. Fails: components referencing `blue-500` directly.
- `DS.01.03` **Primitive tokens** [P1] · Why: the raw palette. Apply: `gray-100`, `space-4`, `font-size-2`; not used by UI code. Fails: 14 one-off hex values.
- `DS.01.04` **Semantic tokens** [P0] · Why: enables theming and intent. Apply: `color-text-muted`, `color-bg-subtle`, `color-danger`. Fails: `red-text-when-error`.
- `DS.01.05` **Component tokens** [P1] · Why: local overrides without touching globals. Apply: `--button-bg`, `--card-padding`. Fails: component token names mirroring CSS properties.
- `DS.01.06` **Naming conventions** [P1] · Why: discoverability. Apply: `category-role-variant-state` (`color-bg-danger-hover`). Fails: `blue1`, `darkText`, `thing`.
- `DS.01.07` **Token formats** [P1] · Why: one source for CSS, JS, and design tools. Apply: JSON/W3C format, generated outputs, checked into the repo. Fails: hand-synced Figma and CSS values.
- `DS.01.08` **Token scales** [P1] · Why: limits choice. Apply: one space scale, one type scale, 3 shadow levels. Fails: 40 spacing tokens that are all used once.
- `DS.01.09` **Deprecation** [P1] · Why: old tokens live forever otherwise. Apply: rename with aliases, codemod usage, remove after a release. Fails: `color-brand-old` still used in 30 files.
- `DS.01.10` **Token validation** [P0] · Why: bad values break accessibility. Apply: contrast checks in CI, lint against raw values. Fails: a brand token failing 4.5:1.
- `DS.01.11` **Token documentation** [P1] · Why: tokens need meaning, not just values. Apply: rendered swatches, usage guidance, do/don't. Fails: a JSON file as the only documentation.

## §2 Component API design — 10

- `DS.02.01` **API as contract** [P0] · Why: components are used more than written. Apply: explicit props, sensible defaults, no hidden required state. Fails: a component that needs 5 providers.
- `DS.02.02` **Variant and size props** [P0] · Why: covers use cases without duplication. Apply: `variant`, `size`, `tone`; a fixed set. Fails: `primaryBlueLarge` and `primaryBlueLargeRounded` components.
- `DS.02.03` **Boolean prop explosion** [P0] · Why: 2^n states are untestable. Apply: replace booleans with variants or composition. Fails: `isLoading, isError, hasIcon, isCompact, isFullWidth`.
- `DS.02.04` **Slots and children** [P1] · Why: flexibility without new props. Apply: `icon`, `actions`, `footer` as nodes. Fails: `leftIcon` + `rightIcon` + `iconOnly` props.
- `DS.02.05` **Ref forwarding** [P1] · Why: focus and measurement need the DOM node. Apply: forward refs, merge with internal refs, type them. Fails: a modal that cannot focus its first input.
- `DS.02.06` **Prop passthrough** [P1] · Why: users need ARIA, data, and events. Apply: spread rest props on the root, document it. Fails: a component that swallows `aria-describedby`.
- `DS.02.07` **Controlled/uncontrolled** [P1] · Why: both use cases exist. Apply: support `value` + `defaultValue`, warn on switching. Fails: a select that cannot be reset.
- `DS.02.08` **Polymorphic API** [P2] · Why: semantic flexibility. Apply: typed `as` prop, forward all valid props. Fails: a Button that can only be a `<button>`.
- `DS.02.09` **Accessibility baked in** [P0] · Why: consumers forget. Apply: roles, keyboard, focus, and labels handled by the component. Fails: every dialog reimplementing focus trap.
- `DS.02.10` **Breaking changes** [P0] · Why: shared components multiply breakage. Apply: deprecation warnings, codemods, major version. Fails: a prop rename breaking 200 call sites silently.

## §3 Documentation & usage guidance — 9

- `DS.03.01` **Docs as product** [P1] · Why: unused components are waste. Apply: searchable, example-led, copy-paste ready. Fails: a README with a prop table only.
- `DS.03.02` **Live examples** [P0] · Why: behavior is easier to see than describe. Apply: interactive stories with variants, states, and content extremes. Fails: screenshots that cannot be inspected.
- `DS.03.03` **Do and don't** [P1] · Why: prevents misuse. Apply: paired examples with a one-line reason. Fails: "use responsibly".
- `DS.03.04` **Usage guidance** [P0] · Why: components are chosen, not just styled. Apply: when to use and when not, alternatives. Fails: three components solving the same problem with no guidance.
- `DS.03.05` **Accessibility notes** [P0] · Why: consumers must preserve it. Apply: keyboard behavior, ARIA expectations, known limits. Fails: a custom wrapper breaking announcement.
- `DS.03.06` **Code examples** [P1] · Why: the fastest path to correct usage. Apply: real copy, all imports, no pseudo-code. Fails: snippets missing required props.
- `DS.03.07` **Changelog** [P1] · Why: consumers need to plan upgrades. Apply: per-version, breaking changes called out, migration notes. Fails: silent visual changes.
- `DS.03.08` **Search and IA** [P1] · Why: findability. Apply: by component name, by task, by pattern. Fails: only alphabetical listing.
- `DS.03.09` **Docs freshness** [P0] · Why: stale docs are worse than none. Apply: examples built from the real package in CI. Fails: a deprecated prop still documented.

## §4 Theming, modes, density — 9

- `DS.04.01` **Theme as token remap** [P0] · Why: no component conditionals. Apply: swap semantic token values per theme. Fails: `if (dark) className="bg-gray-900"`.
- `DS.04.02` **Light and dark** [P0] · Why: table stakes. Apply: both designed, not inverted; test both. Fails: a dark mode with unreadable secondary text.
- `DS.04.03` **System preference** [P1] · Why: respect the OS. Apply: `prefers-color-scheme` default, manual override persisted. Fails: forced light mode at night.
- `DS.04.04` **High contrast** [P1] · Why: accessibility beyond AA. Apply: stronger borders, no subtle grays, test with forced-colors. Fails: borders disappearing in Windows high contrast.
- `DS.04.05` **Density modes** [P1] · Why: same system, different contexts. Apply: comfortable/compact tokens for rows and padding. Fails: a data grid with 64px rows.
- `DS.04.06` **Multi-brand** [P1] · Why: white-label products. Apply: brand layer over semantic tokens, runtime load. Fails: a rebuild per customer.
- `DS.04.07` **Theme switching mechanics** [P0] · Why: avoid flashes and wrong states. Apply: inline boot script, `data-theme` on root, persist choice. Fails: a white flash on dark-mode load.
- `DS.04.08` **Theme testing** [P0] · Why: second themes rot. Apply: visual tests per theme and density, contrast checks. Fails: a modal white-on-white in dark mode.
- `DS.04.09` **Theme boundaries** [P2] · Why: embedding and third parties. Apply: scope tokens under a root selector, reset at boundaries. Fails: an embedded widget inheriting the host brand.

## §5 Governance, versioning, contribution — 8

- `DS.05.01` **Ownership** [P0] · Why: systems without owners decay. Apply: a named team, triage rotation, SLAs for requests. Fails: a "community maintained" system with no maintainer.
- `DS.05.02` **Contribution model** [P1] · Why: scales beyond the core team. Apply: proposal, design review, implementation, docs, release. Fails: everyone adding components with no review.
- `DS.05.03` **Admission criteria** [P0] · Why: prevents one-off components. Apply: used in 2+ products, stable API, accessible, documented. Fails: a component for one modal.
- `DS.05.04` **Versioning** [P0] · Why: consumers need stability. Apply: semver, deprecation policy, codemods for majors. Fails: breaking changes in patch releases.
- `DS.05.05` **Release process** [P1] · Why: predictability. Apply: changesets, preview builds, automated changelog. Fails: manual publishing from a laptop.
- `DS.05.06` **Design-engineering parity** [P1] · Why: Figma and code drift. Apply: tokens shared, component names aligned, parity reviews. Fails: Figma says 12px, code ships 14px.
- `DS.05.07` **Contribution docs** [P1] · Why: lowers the barrier. Apply: templates, local setup, review checklist. Fails: a contributor spending a week discovering conventions.
- `DS.05.08` **Decision records** [P2] · Why: prevents re-litigating. Apply: ADRs for API and token decisions. Fails: the same prop debate every quarter.

## §6 Adoption, drift, audits — 8

- `DS.06.01` **Adoption metric** [P1] · Why: an unused system is a cost. Apply: percentage of screens using system components, tracked over time. Fails: 30% adoption after two years.
- `DS.06.02` **Migration path** [P0] · Why: old patterns persist without one. Apply: codemods, lint rules, per-release quotas. Fails: "please use the new button" with no enforcement.
- `DS.06.03` **Drift detection** [P1] · Why: local overrides accumulate. Apply: scan for raw colors, custom radii, duplicated components. Fails: 12 button variants in the app.
- `DS.06.04` **Lint enforcement** [P0] · Why: conventions need teeth. Apply: forbid raw hex, off-scale spacing, direct component internals. Fails: a documented rule broken everywhere.
- `DS.06.05` **Visual audit** [P1] · Why: drift is visual before it is technical. Apply: quarterly screenshot review across key screens. Fails: three generations of card styles.
- `DS.06.06` **Adoption incentives** [P2] · Why: teams choose the path of least resistance. Apply: easy imports, good docs, migration help. Fails: the system harder to use than copy-paste.
- `DS.06.07` **System health metrics** [P1] · Why: measure what you maintain. Apply: bundle size, a11y violations, open issues, adoption. Fails: no signal until consumers complain.
- `DS.06.08` **Sunset policy** [P1] · Why: old components must die. Apply: deprecate, announce, remove after a major. Fails: five button components forever.
