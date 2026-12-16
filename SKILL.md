---
name: frontend-ui-craft
description: Design and build production-grade frontend interfaces with real art direction instead of generic AI UI. Use for landing pages, marketing sites, dashboards, admin panels, settings and auth screens, pricing pages, component libraries, design systems, CSS layout and typography, design tokens, UX flows, accessibility, responsive behavior, motion, and visual review or redesign of an existing UI. Covers the full 22-domain frontend and UI/UX body of knowledge in 160 sections and 1,525 concept entries.
---

# Frontend UI Craft

An operating manual for making frontend design decisions, not an encyclopedia.
The always-loaded part is this file: procedure and judgment. Depth lives in
`reference/` and is read only when a task needs it.

## How to use this skill

1. Read this whole file. It is the law: the references never override it.
2. Pick the reference files the Router names — typically 1–4; the marked
   deep-build and whole-domain rows may load more. Read the **named sections
   only**; never a whole file unless the row marks it as a whole-domain pass.
3. Follow the Workflow below in order. Do not start with code.
4. Before claiming done, run the Verification Gates and score `assets/rubric.md`.

Concept lines in the references have the form:

```
- `CSS.04.07` **Container queries** [P0] · Why: … · Apply: … · Fails: …
```

`P0` = must apply when relevant · `P1` = apply by default · `P2` = long-tail,
use on demand. IDs are stable: `DOMAIN.SECTION.NN`.

## Non-negotiables

Violating any of these means the work is not done.

1. **Choose an archetype first.** State the visual direction in one sentence
   before layout. No archetype means you will produce the generic AI look.
2. **Tokens, not magic numbers.** Every color, space, radius, shadow, and type
   size comes from a named scale. No `#3b82f6`, `13px`, `margin: 27px`.
3. **Real copy.** No lorem ipsum, no "Empower your workflow", no "Unlock the
   power of X", no placeholder names. Write copy that could ship.
4. **Every interactive component ships all seven interaction states:** default,
   hover, focus-visible, active, disabled, loading, error. Content states —
   empty, partial, offline, overlong, zero/many — are designed at the screen
   level. Missing states are the most visible sign of machine-generated UI.
5. **Keyboard complete.** Full tab order, visible focus, Escape closes, focus
   is trapped in modals and restored on close. Never `outline: none` without a
   replacement.
6. **Contrast and meaning.** 4.5:1 body text, 3:1 large text and UI boundaries.
   Never encode meaning in color alone.
7. **Responsive by default.** Verify at 360, 768, 1024, 1280, and 1920. No
   horizontal scroll, no clipped controls, no unreadable tables.
8. **Motion with restraint.** 100–150ms for micro-interactions, 150–250ms for
   UI transitions, 300–500ms for entrances and page reveals. Transform/opacity
   only, and honor `prefers-reduced-motion`.
9. **One primary action per view.** Hierarchy must survive the squint test:
   blur the page and the primary action and the title still lead.
10. **Verify in a browser.** Screenshot at each breakpoint, test the keyboard
    path, check the console. Code that "should work" is unverified work.

## Intake

Ask these before designing. If the answer is unavailable, state the assumption
and proceed — do not stall.

1. What is this screen for, and what is the single action that matters?
2. Who uses it: consumer, prosumer, enterprise operator, developer?
3. What is the content reality: how much, how structured, how variable?
4. What is the brand posture: quiet, confident, playful, technical, premium?
5. What stack and constraints: framework, design system, browser targets, a11y level?
6. What exists already: brand assets, tokens, components, screenshots?
7. What is the trust level: does it handle money, health, identity, or data?
8. What does success look like: conversion, task completion, comprehension, speed?

## Art direction

Pick exactly one archetype, then make every choice consistent with it. Mixing
archetypes is the second most common failure after having none.

| Archetype | Signals | Type | Color | Space/Shape | Motion |
|---|---|---|---|---|---|
| **Editorial** | content-led, authority, calm | serif display + grotesque body, large scale jumps | near-neutral + one accent | asymmetric grid, generous margins, 0–4px radius | slow, minimal |
| **Soft product** | SaaS, friendly, trustworthy | geometric sans, 5–7 scale steps (3–4 per screen) | low saturation, tinted neutrals | 12–20px radius, soft shadows, 8pt rhythm | gentle, 150–250ms UI |
| **Data-dense** | ops, admin, finance, devtools | compact sans + tabular numerals | neutral + semantic status colors | 4–8px radius, dense 4pt grid, hairline borders | near-instant |
| **Brand-forward** | marketing, consumer, culture | expressive display, tight tracking | saturated brand color as structure | large type, full-bleed media, bold shapes | confident, 300–500ms entrances |
| **Brutalist** | portfolios, statement, editorial tech | mono + heavy grotesque | black/white + one loud accent | hard edges, visible grid, no shadow | abrupt, linear |
| **Precision** | devtools, AI, infra, security | mono accents + clean sans | dark canvas, one luminous accent | thin lines, 2–6px radius, glow sparingly | crisp, 150–180ms UI (100–150ms micro) |

Rules that apply to all archetypes:

- **Type scale ratio** 1.2 (dense) / 1.25 (product) / 1.333 (editorial) / 1.5 (brand).
- **Spacing** 4pt base for dense, 8pt for product/marketing.
- **Radii** one value plus one pill; never four different radii.
- **Shadows** 2–3 levels max; use borders before shadows.
- **Color** one accent used for action, plus a semantic set (success, warning,
  danger, info); neutrals carry the layout.
- **Density** is a decision, not a default: pick comfortable or compact and
  apply it everywhere.
- **Motion** follows the category budget in the Motion budget table; the
  archetype values above only tune within those categories.

## Workflow

Each step has an exit condition. Do not skip forward.

1. **Brief** — answer Intake; write one sentence: *"A ___ for ___ that helps
   them ___."* Exit: you can name the primary action.
2. **Archetype** — pick from the table; write the one-line direction. Exit:
   the direction explains type, color, spacing, and motion choices.
3. **Content inventory** — list the real headings, labels, data fields, and
   actions. Exit: no lorem remains; edge cases named (empty, long, error).
4. **Tokens** — define color roles, type scale, space scale, radii, shadows,
   motion durations, and z-index layers using `assets/tokens.css`. Exit: no
   raw values anywhere else.
5. **Skeleton** — layout boxes and grid at 360/768/1280 before styling. Exit:
   content fits at 360 without scroll; hierarchy is legible as wireframe.
6. **Components** — build the smallest set that covers the screen. Exit: each
   has its 7 interaction states, its content states where relevant, and a
   documented API (variants, sizes, slots).
7. **States and edge cases** — empty, loading, partial, error, offline,
   permission-denied, overlong text, missing image, zero and many rows.
8. **Copy** — headings, labels, helper text, errors, empty-state text. Exit:
   every error says what happened and what to do next.
9. **Motion** — only where it teaches hierarchy or causality. Exit: reduced
   motion preserves all meaning.
10. **Accessibility and performance pass** — semantics, focus, contrast,
    labels, alt text, then budgets: LCP < 2.5s, CLS < 0.1, INP < 200ms.
11. **Verify** — browser screenshots at 5 widths (360/768/1024/1280/1920),
    keyboard run-through, console clean, rubric ≥ 20/24, no zero, item 7 = 2.

## Decision tables

### Page type → layout skeleton

| Page | Skeleton | Must have | Must avoid |
|---|---|---|---|
| Landing | hero + proof + features + CTA, max 5 sections | one promise, real screenshot/product, single CTA repeated | 3 identical feature cards, emoji icons, gradient blob |
| Pricing | 3 tiers, middle emphasized, comparison table | per-tier "who it's for", annual/monthly clarity, FAQ | fake discount, hidden fees, 6+ tiers |
| Dashboard | shell + KPI row + primary chart + table | time range control, empty and loading states, drill-down | rainbow charts, unbounded tables, no units |
| Settings | left nav + grouped form sections | save semantics, destructive confirm, inline validation | auto-save without feedback, full-page reloads |
| Auth | single column, 420–480px, minimal | error recovery, password visibility, SSO placement | marketing clutter, mystery-meat icons |
| List/table | toolbar + filters + table + pagination | sort affordance, sticky header, row actions, bulk select | truncation without tooltip, no result count |
| Detail | breadcrumb + title + meta + primary action + tabs | back path, status, related actions | tabs that hide the primary action |
| Empty | illustration or icon + explanation + one action | why it's empty, how to fix | dead end with no CTA |
| Error | plain language + cause + recovery | retry, support path, preserved input | stack traces, blame, dead end |

### Density → spacing and type

| Density | Base unit | Section gap | Body | Row height | Use |
|---|---|---|---|---|---|
| Comfortable | 8px | 64–96px | 16–18px | 48–56px | marketing, consumer |
| Standard | 8px | 48–64px | 14–16px | 40–44px | product UI |
| Compact | 4px | 24–32px | 13–14px | 32–36px | admin, data tables |
| Ultra-dense | 4px | 16px | 12–13px | 28px | trading, monitoring |

### Brand posture → shape and surface

| Posture | Radius | Shadow | Borders | Saturation |
|---|---|---|---|---|
| Quiet/premium | 2–6px | minimal, 1 level | hairline, low contrast | low, one accent |
| Friendly/consumer | 12–20px | soft, 2 levels | none or tinted | medium |
| Technical | 4–8px | none, use borders | 1px visible | low + status |
| Expressive | 0 or full pill | bold, offset | optional thick | high |

### Motion budget

| Context | Duration | Easing | Allowed |
|---|---|---|---|
| Hover/press | 100–150ms | ease-out | color, transform |
| Enter/exit UI | 150–250ms | ease-out / ease-in | opacity, translate, scale |
| Page/section reveal | 300–500ms | cubic-bezier(.2,.7,.2,1) | opacity + 8–16px translate |
| Data change | 150–200ms | linear | number tween, highlight |
| Ambient/decorative | 2s+ | linear | must be pausable, off by default |

This table is authoritative. The rubric and `assets/tokens.css` use these same
categories; archetype values only tune within them.

## Component contract

Any component you ship must answer:

- **Variants**: primary, secondary, ghost, destructive — and when to use each.
- **Sizes**: sm/md/lg with consistent height, padding, and type.
- **States**: default, hover, focus-visible, active, disabled, loading, error.
- **Content rules**: min/max label length, icon-only requires `aria-label`.
- **Layout rules**: behavior with 0, 1, 3, and 50 instances; wrapping rules.
- **A11y**: role, accessible name, keyboard behavior, announcements.
- **Tokens**: no local colors or spacings outside the scale.

## Copy rules

- Write the sentence a real person would say. Short, specific, active.
- Buttons are verbs: "Create project", not "Submit" or "Get started".
- Errors: what happened + why + what to do. Never "Something went wrong."
- Empty states: what goes here + why it matters + the action to fill it.
- Numbers carry units and formatting; dates are unambiguous ("12 Mar 2026").
- Sentence case for UI labels; title case only for proper nouns and brands.
- No exclamation marks, no "simply/just/easy", no anthropomorphizing.

## Anti-patterns (the AI-slop list)

Reject these on sight:

1. Centered hero + gradient blob + three equal feature cards + emoji icons.
2. Purple-to-blue gradient as the entire brand identity.
3. Glassmorphism used without a functional reason.
4. Every card with the same radius, same shadow, same padding regardless of role.
5. Icon set mixed from three libraries, or icons used as decoration in every heading.
6. 12 shades of gray with no semantic roles; borders and backgrounds nearly identical.
7. Type scale with 9 sizes, all between 14 and 22px.
8. Motion on everything, or entrance animations that block reading.
9. Tables without alignment rules, units, or empty states.
10. Forms with placeholder-as-label and no visible error text.
11. "Dashboard" that is six KPI cards and no decisions to make.
12. Dark mode implemented as inverted light mode with blown-out accents.
13. Lorem ipsum, "John Doe", "Acme Corp", `example@example.com` in a deliverable.
14. Fixed pixel layouts that break at 360 or stretch to 2560.
15. Loading states that shift layout, or spinners with no timeout message.

## Verification gates

Run all of these before saying the work is done.

1. **Archetype gate** — direction stated, and every choice traceable to it.
2. **Token gate** — grep the output for raw hex, px values outside tokens, and
   font families not in the scale.
3. **State gate** — every interactive component has all 7 interaction states.
   For each screen, capture or describe every relevant content state: empty,
   loading, partial, error, offline, permission-denied, overlong, missing media,
   zero/many. Mark any that do not apply and why.
4. **Keyboard gate** — reach and operate every control with Tab/Enter/Space/
   Escape/Arrows; focus visible at every stop; modal focus trapped and restored.
5. **A11y gate** — contrast checked, landmarks present, one h1, labels wired,
   images have alt, no `div` used as a button.
6. **Responsive gate** — 360/768/1024/1280/1920 screenshots; no horizontal
   scroll; tables and nav adapted, not merely shrunk.
7. **Performance gate** — LCP < 2.5s, CLS < 0.1, INP < 200ms; images sized and
   lazy where appropriate; no layout shift from fonts.
8. **Taste gate** — rubric ≥ 20/24 with no zero and item 7 = 2 from
   `assets/rubric.md`; squint test passes.
9. **Copy gate** — zero placeholders; every error actionable; buttons are verbs.
10. **Console gate** — no errors or warnings in the browser console.

## Router

Load only the listed files and sections; deep-build rows are the exception.
Stop when the decision is answerable.

Shorthand: `NN` means `reference/NN-<domain>.md` — see the Reference index below
for the full name. For an unlisted task, open `reference/00-index.md` to locate
the domain and section.

| Task | Load |
|---|---|
| Build a landing/marketing page | `16` §1–6; `18` §2–4; `20` §3–4; `12` §1–2 |
| Build a dashboard/admin (deep build) | `16` §2,4,6; `09` §2–3,8; `10` §1–7; `22` §4; `12` §3,7; `19` §2,4 |
| Build auth/settings forms | `02` §3; `13` §5; `18` §1; `20` §3 |
| Build pricing page | `21` §4; `16` §4–6; `20` §3 |
| Choose colors/type/spacing | `16` §3–5,9; `03` §4–8; `19` §1,4 |
| Fix layout bugs / responsive | `04` §1–8; `03` §2–3,10 |
| Build a component library (deep build) | `19` §1–6; `11` §1–3; `13` §2–3; `18` §1; `07` §1–6 |
| Implement dark mode/theming | `03` §8; `19` §4; `16` §5,9 |
| Add motion/interactions | `18` §1–6; `03` §9 |
| Review an existing UI (whole-domain pass) | `16` §1–10; `13` §1–6; `18` §1–6; `20` §3; `12` §1–2 |
| Design a user flow/IA | `17` §1–5; `20` §1–2,4 |
| Write UI copy | `20` §3–4; `17` §3 |
| Framework/data architecture | `09` §1–10; `10` §1–7; `11` §1–6 |
| Performance tuning | `12` §1–7; `05` §8; `06` §2 |
| Security review | `14` §1–6; `15` §3 |
| Accessibility audit | `13` §1–6; `02` §2; `18` §1 |
| AI/chat interface | `22` §5; `18` §1,4; `16` §1 |
| Data visualization | `22` §4; `16` §5–6 |
| Language/framework depth (whole-domain pass) | `05` §1–12; `07` §1–6; `09` §1–10; `04` §1–8 |
| Testing strategy | `15` §1–6; `11` §4 |
| Product/metrics decisions | `21` §1–5; `17` §1,7 |
| Web platform / HTTP / CORS / caching | `01` §1–8; `14` §3 |
| Tooling / build / CI | `08` §1–8 |
| PWA / offline | `22` §1; `12` §7 |
| Mobile / cross-platform | `22` §2; `04` §5; `18` §5 |
| 3D / WebGL / canvas | `22` §3; `12` §4 |
| Voice / AR / emerging input | `22` §6; `13` §5 |
| Unlisted task | `00-index.md` to locate the domain and section |

## Reference index

The folder holds 22 domain references plus `00-index.md`, the master matrix.

| # | File | Domain | § | Concepts |
|---|---|---|---:|---:|
| 00 | `00-index.md` | master matrix, budgets, reading map | 160 | 1525 |
| 01 | `01-web-platform.md` | Web platform basics | 8 | 60 |
| 02 | `02-html-semantics.md` | HTML & semantics | 6 | 50 |
| 03 | `03-css-core.md` | CSS core | 10 | 120 |
| 04 | `04-layout-responsive.md` | CSS layout & responsive | 8 | 90 |
| 05 | `05-javascript-core.md` | JavaScript core | 12 | 150 |
| 06 | `06-browser-apis.md` | Browser APIs & runtime | 8 | 70 |
| 07 | `07-typescript.md` | TypeScript | 6 | 60 |
| 08 | `08-tooling-build.md` | Tooling & build | 8 | 70 |
| 09 | `09-frameworks.md` | Frameworks | 10 | 110 |
| 10 | `10-state-data.md` | State & data | 7 | 60 |
| 11 | `11-architecture.md` | Architecture & patterns | 6 | 50 |
| 12 | `12-performance.md` | Performance | 7 | 60 |
| 13 | `13-accessibility.md` | Accessibility | 6 | 50 |
| 14 | `14-security.md` | Security | 6 | 45 |
| 15 | `15-testing.md` | Testing & quality | 6 | 50 |
| 16 | `16-visual-design.md` | Visual design fundamentals | 10 | 110 |
| 17 | `17-ux-research.md` | UX research & process | 8 | 80 |
| 18 | `18-interaction-motion.md` | Interaction design & motion | 6 | 55 |
| 19 | `19-design-systems.md` | Design systems | 6 | 55 |
| 20 | `20-ia-content.md` | IA & content | 5 | 40 |
| 21 | `21-product-metrics.md` | Product strategy & metrics | 5 | 40 |
| 22 | `22-emerging.md` | Specialized & emerging | 6 | 50 |

## Assets

- `assets/intake.md` — the 8 brief questions, copyable.
- `assets/tokens.css` — starting token set for both light and dark.
- `assets/rubric.md` — 12-criterion design scorecard (0–2 each, max 24), pass
  at 20/24 with no zero and item 7 = 2.
- `assets/p0-core.md` — compact index of the 602 P0 entries, grouped by domain.
  Scan names here, then read the concept in its reference file.

## Boundaries

- This skill governs visual and interaction craft. Backend, infrastructure, and
  non-UI business strategy are out of scope. Pricing/conversion UX and product
  framing/metrics that inform UI decisions are in scope via domain 21.
- It does not override a project's design system, brand guidelines, or linter.
  When they conflict, follow the project and note the tension.
- Do not load all 22 references. The router exists to prevent that.
