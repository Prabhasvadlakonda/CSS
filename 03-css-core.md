# D03 · CSS core — 10 sections · 120 concepts

> Load sections on demand. IDs are stable; never renumber.

## §1 Syntax, selectors, combinators — 12

- `CSS.01.01` **Rule anatomy** [P1] · Why: the parser recovers instead of throwing, so malformed rules fail silently. Apply: selector list + `{}` block; one declaration per line with a trailing `;`; confirm the rule exists in DevTools before debugging the cascade. Fails: a missing `}` mid-file swallows every following rule; a missing `;` also kills the declaration above it.
  - **Anatomy:** prelude (selector list = who) + `{}` block; declaration = `property: value`; statement at-rule ends at `;` (`@import`), block at-rule ends at `{}` (`@media`, `@font-face`).
  - **How it works:** parse → grammar-check. Parsing never aborts: it drops the smallest recoverable unit and auto-closes open blocks/strings at EOF. Grammar-check then drops unknown properties and wrong value types. Both look identical in the browser.
  - **Blast radius:** bad property/value = 1 declaration; missing `;` = that declaration **and the one above**; invalid selector in a list = whole rule; missing `}` mid-file = swallowed until next `}` (with native nesting it may be re-scoped as nested rules); missing `}` at EOF = usually auto-closed, still valid; unclosed `/*`, `"`, or `(` = everything after it can be swallowed.
  - **Exception — `var()`:** a bad substituted value is not dropped at parse time; it is invalid at computed-value time → property becomes `unset` (inherited or initial), **not** the previous declaration. Use a fallback: `var(--brand, #2563eb)`.
  - **Fast check (30s):** absent in Styles pane → parser dropped it, scan upward for `{`, `"`, `/*`; present but unmatched → selector is wrong; present but struck through → invalid value or lost cascade. Survivors only: `[...document.styleSheets].flatMap(s=>[...s.cssRules])`.
  - **Useful consequence:** `display:block; display:grid;` works only because unsupported declarations drop individually — this is progressive enhancement.
- `CSS.01.02` **Type, class, ID selectors** [P1] · Why: the kind you pick sets reuse and override cost at once — specificity compares (IDs, classes, types) left to right, so one ID outranks any stack of classes. Apply: type for element defaults, classes for all styling, IDs only for identity (fragment + `:target`, `label for`, ARIA IDREFs, `getElementById`, SVG `<use>`); prefer `[id="x"]` (0,1,0) or `:where(#x)` (0,0,0) if an ID must be styled. Fails: `#submit` cannot be overridden by classes at any count — only another ID, an inline style, a later layer, or `!important` (which inverts layers) wins; on duplicate IDs CSS matches all copies while JS, fragments, and ARIA see only the first.
  - **Core:** type `p` = kind of element, `(0,0,1)`; class `.card` = role/token in `class="…"`, `(0,1,0)`, equivalent to `[class~="card"]`; ID `#main` = one specific node, `(1,0,0)`. Lists charge the heaviest *matching* selector: `:is(em,#foo)` = `(1,0,0)` even for a plain `<em>`.
  - **Use:** type = defaults/resets/base typography; class = all styling, variants, states (reusable, composable, JS-toggleable); ID = identity only — `href="#setup"` + `:target`, `label for`, `aria-labelledby/describedby/controls`, `getElementById`, SVG `<use href="#icon">`.
  - **Cascade order matters:** relevance → origin+importance → `@layer` → specificity → `@scope` proximity → source order. An ID wins only inside the same origin/layer — an unlayered `.button` beats a layered `#submit`.
  - **Traps:** duplicate IDs are non-conforming but not stripped: CSS styles all copies, JS/fragment/ARIA use only the first. Leading-digit/punctuation IDs are legal HTML but need escapes (`#\31 23item`, `#item\?one`) or the whole rule is dropped. Standards-mode class/ID matching is case-sensitive (quirks mode is not).
  - **Efficient escapes (in order):** use a class → `[id="x"]` `(0,1,0)` → `:where(#x)` `(0,0,0)` → move rule to a later `@layer` → `!important` last (note: `!important` reverses layer order, earliest layer wins).
  - **Fast test:** `#a{color:red}` vs `.a.b.c.d{color:blue}` → red. Change to `:where(#a){color:red}` → blue wins. That one test proves the whole concept.
- `CSS.01.03` **Descendant vs child** [P1] · Why: space matches at any depth and leaks into nested components, `>` matches a direct child only — with identical specificity. Apply: `>` when parenthood is structural, space for containment/theming regions; no combinator (`.a.b`) when both conditions are on the same element. Fails: `.card a` also styles links inside nested cards; `.card > a` silently stops matching after an intermediate wrapper `<div>` is added.
  - **Core:** `.card a` = `a` with a `.card` ancestor at any depth (parent, grandparent, …); `.card > a` = `a` whose parent is `.card`. Whitespace around `>` is optional (`E>F` = `E > F`); whitespace itself (`E F`, incl. newline/tab/comments) *is* the descendant combinator — remove it and you get a compound selector.
  - **Decision rule:** ask “parenthood or region?” Parenthood/content-model/direct-children layout (`ul > li`, `.stack > *`, `figure > figcaption`) → `>`. Region/scope/theming (`.prose p`, `.theme-dark a`, `.card a` when *all* inner links are intended) → space. Same element → compound `.a.b`, never `.a .b`.
  - **Specificity/perf:** combinators add `0` — `.card a` and `.card > a` are both `(0,1,1)`. Choose by correctness and coupling, not weight or micro-performance (see `CSS.01.10`); the rightmost (key) selector dominates matching cost.
  - **Traps:** descendant leaks into nested cards/components placed inside (but not across iframe/shadow boundaries); child breaks if a CMS/theme/framework inserts a wrapper. `.a .b` (descendant) ≠ `.a > .b` (child) ≠ `.a.b` (same element) — the most common reading error.
  - **Modern nesting:** inside `.card { … }`, bare `a {}` / `& a {}` = `.card a` (descendant), `> a {}` / `& > a {}` = `.card > a` (child), `&.is-active {}` = `.card.is-active` (same element). For encapsulation prefer own classes or `@scope { :scope > … }` over deep descendant chains.
  - **Fast test:** with a direct `<a>`, a wrapped `<div><a>`, and a nested-card `<a>`: `.card a` matches 3, `.card > a` matches 1. Verify: `document.querySelectorAll(".card a").length` vs `document.querySelectorAll(".card > a").length`.
- `CSS.01.04` **Sibling combinators** [P1] · Why: one element can style its following brothers/sisters by state, with no JavaScript. Apply: `A + B` = only the next element right after A. `A ~ B` = all matching elements after A. Both need the same parent. Fails: one element between A and B breaks `+`; `~` can style too many later elements; neither can style an element before A.
  - **Simple idea:** Elements under the same parent are siblings. Read them left to right, like a line.
  - **Plus `+`:** right after only. Example: `h2 + p` = first paragraph right after a heading.
  - **Tilde `~`:** anywhere after. Example: `p ~ span` = every `span` after a paragraph, same parent.
  - **Two gate rules:** 1) Same parent only. 2) Forward only — never self, never before.
  - **Best use — state without JS:** Put the trigger first. Put the proof/message after it, same parent. Examples: `input:focus + .hint {}` and `input:invalid ~ .error { display: block; }`.
  - **Spacing trick:** `.stack > * + * { margin-top: 1rem; }` means “every child except the first.” If the parent is flex/grid, prefer `gap` instead.
  - **Traps:** `+` breaks if an icon or hint sits between. `~` is too broad if you wanted only the first following paragraph. Different parents = no match, even if they look side by side.
  - **Need the previous element?** Sibling selectors cannot go backward. Fix the HTML order (trigger first), or use modern `:has()`, e.g. `li:has(+ li:last-of-type) {}`.
  - **Fast test:** In `.field` with `input`, `.hint`, `.error` in that order: `input + .hint` = hint only · `input ~ span` = hint + error · `.error ~ input` = nothing.
- `CSS.01.05` **Attribute selectors** [P2] · Why: style by state or data already on the element — no extra class needed. Apply: choose the operator by match type (has / exact / one word in a list / starts / ends / contains); add `i` to ignore letter case. Fails: an exact match misses a changed value; wrong letter case fails; an unquoted value with spaces or special characters can break the rule.
  - **Simple idea:** Every tag has name/value pairs, like `type="checkbox"`. The selector checks that text.
  - **Basic checks:** `[attr]` = attribute is present (any value) · `[attr="v"]` = full value is exactly `v`.
  - **String checks:** `[attr~="v"]` = `v` is one word in a space-separated list · `[attr|="v"]` = `v`, or `v` followed by `-` · `[attr^="v"]` = starts with · `[attr$="v"]` = ends with · `[attr*="v"]` = contains anywhere.
  - **Quotes and case:** Quotes are optional for a simple word (`[type=checkbox]`), but always quote values with spaces/special chars (`[href^="https://"]`) — quoting always is safest. Many values care about capital/lowercase letters. Add `i` before `]` to ignore case (ASCII letters only), e.g. `[href$=".pdf" i]`; `s` forces case-sensitive.
  - **Best uses:** state/data that already changes in HTML or JS: `button[aria-expanded="true"]`, `[data-state="open"]`, `input[type="checkbox"]`, `a[href$=".pdf"]` for file links.
  - **Traps:** Exact means the *whole* string: `[class="card"]` misses `class="card big"` — use `.card` or `[class~="card"]`. A dynamic value only matches the exact text you wrote: when JS flips `aria-expanded` to `"false"`, `[aria-expanded="true"]` stops matching (by design — write both states if needed).
  - **Weight bonus:** Each attribute selector counts as one class-level point `(0,1,0)`. So `[id="main"]` finds the same element as `#main`, but with class-level weight, not ID weight (recap of `CSS.01.02`).
  - **Fast test:** links `#top`, `https://ex.com/f.pdf`, `report.PDF` → `a[href^="#"]` = 1 · `a[href$=".pdf"]` = 1 · `a[href$=".pdf" i]` = 2.
- `CSS.01.06` **Pseudo-classes** [P0] · Why: encodes interaction state. Apply: `:hover`, `:focus-visible`, `:active`, `:disabled`, `:checked`, `:invalid`, `:first-child`, `:nth-child()`. Fails: hover-only affordances that vanish on touch.
- `CSS.01.07` **Pseudo-elements** [P1] · Why: decoration without extra DOM. Apply: `::before/::after` need `content`, `::placeholder`, `::selection`, `::marker`, `::file-selector-button`. Fails: decorative content read by screen readers.
- `CSS.01.08` **:is() and :where()** [P1] · Why: compress selector lists and control specificity. Apply: `:where()` zero specificity for resets, `:is()` inherits the highest argument's specificity. Fails: a reset that outranks component styles.
- `CSS.01.09` **:not()** [P1] · Why: style the exception instead of every case. Apply: `.field:not(.is-valid)`, chain carefully; specificity follows the argument. Fails: negation so broad it catches states you did not intend.
- `CSS.01.10` **Selector performance** [P2] · Why: mostly a non-issue now, but structure still matters. Apply: keep depth shallow, prefer classes; avoid `*` in hot animation selectors. Fails: `body div ul li a` chains that are unreadable and brittle.
- `CSS.01.11` **Nesting** [P1] · Why: native nesting replaces preprocessor habits. Apply: nest one level for state and children, use `&` for modifiers; never mirror the whole DOM. Fails: 6-level nesting that is harder to read than flat CSS.
- `CSS.01.12` **Invalid selectors** [P2] · Why: one invalid selector drops the whole rule. Apply: `:is()` forgives, selector lists do not; test new syntax against targets. Fails: a vendor pseudo-class silently disables an entire block.

## §2 Cascade, specificity, inheritance, layers — 14

- `CSS.02.01` **Cascade order** [P0] · Why: explains why a rule "doesn't work". Apply: relevance → origin+importance → context (shadow DOM) → inline style (normal vs `!important`) → layer → specificity → scope proximity → order; animations outrank normal declarations, transitions outrank everything. Fails: adding `!important` before understanding the cascade.
- `CSS.02.02` **Specificity calculation** [P0] · Why: predicts the winner. Apply: (IDs, classes/attrs/pseudo-classes, types/pseudo-elements); inline style is a separate step above all selectors but below author `!important`, while inline `!important` beats it; engines clamp each column (Chromium: 255). Fails: `.a .b .c` losing to a single ID.
- `CSS.02.03` **Specificity wars** [P0] · Why: ratcheting specificity makes code unmaintainable. Apply: one class per component, flat selectors, `:where()` for resets (it zeroes nested arguments too), layers for overrides; avoid IDs for styling. Fails: five nested overrides to change one padding.
- `CSS.02.04` **!important** [P1] · Why: breaks the cascade and theming. Apply: import third-party CSS into a layer instead; reserve `!important` for accessibility utilities and a first-declared layer, documented; unlayered `!important` is the weakest important author band; never in components. Fails: dark mode tokens cannot override an `!important` color.
- `CSS.02.05` **Inheritance** [P0] · Why: some properties flow, most do not. Apply: inherit text properties (color, font, line-height); non-inherited need explicit `inherit`; a direct declaration beats any inherited value, even an inherited `!important`; `@property { inherits: false }` opts out. Fails: expecting `padding` or `border` to inherit.
- `CSS.02.06` **inherit/initial/unset/revert** [P1] · Why: explicit resets prevent surprises. Apply: `all: unset` sparingly; `revert` to the previous origin (usually UA), `revert-layer` to the previous layer (reversed for `!important`), `initial` to the spec default; `all` skips `direction`, `unicode-bidi`, custom properties. Fails: `all: initial` stripping button styling and native affordances.
- `CSS.02.07` **@layer** [P0] · Why: cascade control without specificity hacks. Apply: `reset, base, components, utilities` in that order; unlayered normal declarations win over layered normal ones; order is fixed by first declaration, nested layers sort inside the parent, conditional layers can move it. Fails: utilities losing to an unlayered component selector, or to a layer declared after them.
- `CSS.02.08` **Layer ordering** [P1] · Why: first-declared layer has the lowest normal priority and the highest `!important` priority. Apply: declare all layer names up front, then fill them. Fails: adding a layer later raises its normal priority and lowers its important priority.
- `CSS.02.09` **Scoping with layers and :where** [P1] · Why: keeps third-party CSS from leaking. Apply: wrap vendor CSS in a low layer (`@import … layer()`), override in a higher one; for vendor `!important`, use a first-declared important-override layer. Fails: a widget library repainting your buttons.
- `CSS.02.10` **User-agent styles** [P1] · Why: defaults differ across browsers. Apply: a minimal reset (margin, box-sizing, media, forms), not a full erase. Fails: form controls and native widgets look different on Safari.
- `CSS.02.11` **Presentational hints** [P2] · Why: HTML and SVG attributes are zero-specificity author rules inserted before all other author styles, and can never be `!important`. Apply: a `width` attribute is overridden by any CSS rule; `revert` rolls past hints, `revert-layer` does not; keep SVG fills in CSS or attributes, not both. Fails: SVG icons that ignore `currentColor`.
- `CSS.02.12` **Cascade and theming** [P1] · Why: theme swaps must win predictably. Apply: `:root[data-theme="dark"]` on the root, base and theme tokens in the same layer, components consume roles; the theme wins by specificity, not order. Fails: a hard-coded color that survives dark mode.
- `CSS.02.13` **Specificity of :is/:where** [P2] · Why: non-obvious winner. Apply: `:where()` is zero; `:is()`, `:not()`, and `:has()` take the max argument; only `:is()`/`:where()` forgive bad arguments, and `:has()` cannot nest. Fails: a "low specificity" helper that actually outranks components.
- `CSS.02.14` **Debugging the cascade** [P0] · Why: guessing wastes hours. Apply: DevTools lists matched rules in cascade order, strikes losers, groups inherited declarations, labels layers; check parser errors before the cascade, logical-property aliases after. Fails: rewriting CSS when a typo invalidated one declaration.

## §3 Box model & sizing — 12

- `CSS.03.01` **content-box vs border-box** [P0] · Why: changes what `width` means. Apply: `box-sizing: border-box` globally. Fails: padding makes a 100%-width input overflow its parent.
- `CSS.03.02` **Width and height** [P1] · Why: fixed sizes break content. Apply: prefer `min-height`, `max-width`, and intrinsic sizing; avoid fixed heights on text containers. Fails: a translated label clipped at 32px height.
- `CSS.03.03` **Padding** [P1] · Why: internal space defines hit area and rhythm. Apply: logical properties (`padding-inline`, `padding-block`), consistent scale. Fails: 44px touch target promised but padding gives 28px.
- `CSS.03.04` **Margin** [P1] · Why: external space, with collapse rules. Apply: prefer `gap` in flex/grid; use margins for flow only. Fails: double spacing from margin + gap.
- `CSS.03.05` **Margin collapsing** [P1] · Why: vertical margins of adjacent blocks merge. Apply: use flex/grid or padding to avoid; collapse is suppressed by overflow, padding, or borders. Fails: a section that refuses to get the expected 48px gap.
- `CSS.03.06` **min/max-width and height** [P0] · Why: constraints survive content changes. Apply: `max-width` for media and prose, `min-height` for skeletons. Fails: a wide table blows out the page.
- `CSS.03.07` **aspect-ratio** [P0] · Why: reserves space without JS. Apply: `aspect-ratio: 16/9` on media wrappers, plus `object-fit: cover`. Fails: CLS from images that resize on load.
- `CSS.03.08` **Overflow** [P0] · Why: content escaping its box is a layout bug. Apply: `overflow: hidden` to clip, `auto` to scroll, `clip` to prevent scroll chaining. Fails: a rounded card with square image corners bleeding out.
- `CSS.03.09` **Logical properties** [P0] · Why: RTL support without a second stylesheet. Apply: `margin-inline-start`, `inset-inline`, `padding-block`, `border-inline-end`. Fails: LTR-only spacing mirrored incorrectly.
- `CSS.03.10` **Percentage resolution** [P1] · Why: percentages resolve against different bases. Apply: width against containing block, padding/margin inline against width even vertically, height against height. Fails: a vertical padding that scales with width unexpectedly.
- `CSS.03.11` **Intrinsic sizing keywords** [P1] · Why: content-driven sizing beats magic numbers. Apply: `min-content`, `max-content`, `fit-content()`, `auto`. Fails: a button narrower than its label.
- `CSS.03.12` **Box model debugging** [P1] · Why: most "misalignment" is box math. Apply: inspect computed box model in DevTools before touching CSS. Fails: adding negative margins to fix a padding problem.

## §4 Units, values, functions — 12

- `CSS.04.01` **px** [P1] · Why: predictable but ignores user font scaling. Apply: borders, hairlines, and small radii; avoid for body text. Fails: 12px text that ignores the user's larger default.
- `CSS.04.02` **rem** [P0] · Why: scales with the root font size, honoring user settings. Apply: all font sizes and most spacing in rem. Fails: text that stays tiny when the user zooms text only.
- `CSS.04.03` **em** [P1] · Why: relative to the current font size, compounds. Apply: component-internal spacing tied to type; avoid nested ems. Fails: padding doubling inside a nested smaller element.
- `CSS.04.04` **%** [P1] · Why: fluid but base-dependent. Apply: widths, images, and grid tracks; not for vertical rhythm. Fails: a 50% height that collapses without a set parent height.
- `CSS.04.05` **vw/vh and dynamic viewport** [P0] · Why: mobile browser chrome makes `100vh` wrong. Apply: `100dvh` for full-height, `svh/lvh` when stability matters, `vw` with care for scrollbars. Fails: a bottom CTA hidden behind the mobile address bar.
- `CSS.04.06` **ch and ex** [P2] · Why: content-relative measure. Apply: `max-width: 65ch` for prose; `ch` for input widths. Fails: a 120ch paragraph that is unreadable.
- `CSS.04.07` **Container units** [P2] · Why: sizing relative to a container. Apply: `cqw/cqh/cqi/cqb` with `container-type`. Fails: units with no query container fall back to the small viewport.
- `CSS.04.08` **calc()** [P1] · Why: mixes units safely. Apply: `calc(100% - var(--sidebar))`, keep expressions short and parenthesized. Fails: invalid unit arithmetic silently ignored.
- `CSS.04.09` **clamp()** [P0] · Why: fluid type and space with bounds. Apply: `clamp(1rem, 0.9rem + 0.5vw, 1.25rem)`. Fails: unbounded fluid type that is huge at 2560px.
- `CSS.04.10` **min()/max()** [P1] · Why: caps without media queries. Apply: `width: min(100%, 72rem)`, `padding: max(1rem, 2vw)`. Fails: nested clamps that are impossible to reason about.
- `CSS.04.11` **Color functions** [P0] · Why: modern spaces give perceptual control. Apply: `oklch()` for palettes, `color-mix()` for states, `rgb()` with alpha, `currentColor`. Fails: hand-tuned hover colors that drift from the base hue.
- `CSS.04.12` **Custom functions and math** [P2] · Why: reduces repetition where supported. Apply: `@function`/`round()`, `mod()`, `pow()` with fallbacks. Fails: shipping unsupported syntax with no fallback declaration.

## §5 Typography properties — 12

- `CSS.05.01` **font-family stacks** [P0] · Why: fallback determines rendering before webfont load. Apply: brand face → system fallbacks → generic; metrics-matched fallback via `size-adjust`. Fails: invisible text during font swap.
- `CSS.05.02` **font-size** [P0] · Why: sets the scale root. Apply: rem scale, 5–6 sizes max, body 16px minimum. Fails: 13px body text on a 27-inch monitor.
- `CSS.05.03` **line-height** [P0] · Why: the biggest lever on readability. Apply: unitless 1.5 body, 1.15–1.25 headings, 1.6 long-form. Fails: headings with 1.5 line height looking detached.
- `CSS.05.04` **font-weight** [P1] · Why: hierarchy and rendering. Apply: 400/500/600/700 only, load only used weights. Fails: faux-bold from a missing weight.
- `CSS.05.05` **letter-spacing** [P1] · Why: large type needs tightening, small caps need opening. Apply: `-0.02em` at 32px+, normal at body, `0.02–0.06em` for all-caps. Fails: display headings that look loose and amateur.
- `CSS.05.06` **text-transform** [P2] · Why: presentation without changing content. Apply: uppercase for labels, capitalize sparingly; do not destroy meaning for SR. Fails: "USA" read letter by letter.
- `CSS.05.07` **font-variant-numeric** [P1] · Why: alignment in tables and metrics. Apply: `tabular-nums` for columns and timers, `slashed-zero` for codes. Fails: numbers that jitter as they update.
- `CSS.05.08` **font-feature-settings** [P2] · Why: ligatures, stylistic sets, small caps. Apply: `"liga"`, `"ss01"`, `"case"` per brand; test at small sizes. Fails: ligatures breaking code samples.
- `CSS.05.09` **text-wrap: balance/pretty** [P1] · Why: removes orphans and ragged headlines. Apply: `balance` on headings, `pretty` on body, with fallbacks. Fails: a five-word last line in a hero.
- `CSS.05.10` **Hyphens and overflow-wrap** [P1] · Why: long words break layouts. Apply: `overflow-wrap: anywhere` for user content, `hyphens: auto` with `lang`. Fails: a URL or German compound word overflowing a card.
- `CSS.05.11` **font-display and loading** [P0] · Why: controls invisible-text and layout shift. Apply: `swap` for body, `optional` for decorative, preload the one critical face. Fails: FOIT blank text for 2s on slow connections.
- `CSS.05.12` **Variable fonts** [P1] · Why: one file, many weights and widths. Apply: `font-variation-settings` or registered axes, subset the file. Fails: a 400KB font for two weights.

## §6 Color, backgrounds, gradients — 12

- `CSS.06.01` **Color notation** [P1] · Why: consistency and precision. Apply: hex for tokens, `oklch()` for perceptual ramps, `rgb()` with alpha for overlays. Fails: three notations for the same brand blue.
- `CSS.06.02` **Perceptual color space** [P0] · Why: HSL lightness lies about perceived brightness. Apply: build ramps in OKLCH with even lightness steps. Fails: a "500" that reads brighter than "600" in a chart.
- `CSS.06.03` **Semantic color roles** [P0] · Why: enables theming and consistency. Apply: `bg`, `surface`, `border`, `text`, `accent`, `success/warning/danger/info`; components never use raw ramps. Fails: dark mode patched per component.
- `CSS.06.04` **Alpha and overlays** [P1] · Why: translucency lets backgrounds show through. Apply: `color-mix()` or rgb alpha; check contrast against the worst backdrop. Fails: white text on a 40% overlay over a bright image.
- `CSS.06.05` **linear-gradient** [P1] · Why: depth and brand surfaces. Apply: two stops, subtle angle, never as the only identity; add grain or a second layer. Fails: the purple-blue AI-slop hero.
- `CSS.06.06` **radial/conic gradients** [P2] · Why: glow and spotlight effects. Apply: radial for focus, conic for charts or spinners; keep off text backgrounds. Fails: a conic gradient repainting on scroll.
- `CSS.06.07` **background-size and position** [P1] · Why: controls image cropping. Apply: `cover` for heroes, `contain` for logos, `center` default, explicit for focal points. Fails: a face cropped out on mobile.
- `CSS.06.08` **Multiple backgrounds** [P2] · Why: layered texture without extra elements. Apply: comma-separated layers, first on top; combine gradient + image + noise. Fails: an unreadable text overlay from a busy photo.
- `CSS.06.09` **backdrop-filter** [P2] · Why: blur behind translucent surfaces. Apply: pair with a solid fallback, limit area, test performance. Fails: a full-screen blurred nav that janks on scroll.
- `CSS.06.10` **Dark mode color strategy** [P0] · Why: inverting light tokens looks wrong. Apply: remap roles, use near-black not pure black, desaturate surfaces, lift accent lightness. Fails: pure white text on pure black with halation.
- `CSS.06.11` **Opacity vs alpha** [P1] · Why: `opacity` affects the whole subtree. Apply: alpha color for one element, `opacity` only for the whole group or animation. Fails: a child that cannot become opaque again.
- `CSS.06.12` **Color contrast mechanics** [P0] · Why: accessibility and legibility. Apply: compute WCAG ratio, 4.5:1 body, 3:1 large and UI; test the actual rendered backdrop. Fails: gray-on-gray helper text at 2.8:1.

## §7 Borders, radius, shadows, filters — 11

- `CSS.07.01` **Border shorthand** [P1] · Why: ordering mistakes cause invisible borders. Apply: `1px solid var(--color-border)`; longhand for per-side control. Fails: `border: var(--color-border) 1px` silently invalid.
- `CSS.07.02` **Hairline borders** [P1] · Why: 1px looks heavy on retina. Apply: 1px is fine; for true hairlines use `outline` or a scaled pseudo-element. Fails: chunky 1px lines on dense UI at 2x.
- `CSS.07.03` **border-radius** [P1] · Why: shape language and clipping. Apply: one base radius + pill; `border-radius: inherit` on inner content, `overflow: hidden` interaction. Fails: 6 different radii across one page.
- `CSS.07.04` **Focus rings** [P0] · Why: the only keyboard affordance. Apply: `outline: 2px solid accent; outline-offset: 2px`, `:focus-visible` only. Fails: `outline: none` for aesthetics.
- `CSS.07.05` **box-shadow levels** [P1] · Why: depth hierarchy. Apply: 2–3 named levels, low opacity, larger blur for higher elevation; avoid on dense tables. Fails: 8 competing shadow values.
- `CSS.07.06` **Inner shadows and inset** [P2] · Why: inset wells and pressed states. Apply: `inset 0 1px 2px` for inputs; keep subtle. Fails: heavy inset that looks like a 2008 forum.
- `CSS.07.07` **drop-shadow vs box-shadow** [P2] · Why: only `drop-shadow` follows alpha shapes. Apply: `filter: drop-shadow()` for PNG/SVG cutouts. Fails: a square shadow behind a round logo.
- `CSS.07.08` **filter functions** [P2] · Why: image treatment without editing assets. Apply: `grayscale`, `brightness`, `contrast`, `blur`, `saturate`; animate sparingly. Fails: filters on a large scrolling layer causing repaint.
- `CSS.07.09` **mix-blend-mode** [P2] · Why: editorial and brand overlays. Apply: limit to hero art, test on all backgrounds, provide fallback. Fails: unreadable text where blend meets light content.
- `CSS.07.10` **clip-path** [P2] · Why: non-rectangular shapes and reveals. Apply: `clip-path: inset(...)`, `polygon()`, `circle()`; pair with radius for soft corners. Fails: content clipped with no accessible alternative.
- `CSS.07.11` **Surface hierarchy** [P0] · Why: layering must be readable at a glance. Apply: page bg → card surface → raised surface, each one step of lightness; rely on borders before shadows. Fails: modal and card at the same value, indistinguishable.

## §8 Custom properties & theming — 11

- `CSS.08.01` **Custom property syntax** [P0] · Why: the foundation of tokens. Apply: `--name: value` on `:root`, consume with `var(--name, fallback)`. Fails: a typo with no fallback silently empty.
- `CSS.08.02` **Cascade and custom properties** [P0] · Why: they inherit and can be overridden per subtree. Apply: define on `:root`, override on a component or `[data-theme]`. Fails: a token change that never reaches the component.
- `CSS.08.03` **Fallbacks** [P1] · Why: resilience and progressive enhancement. Apply: `var(--accent, #2563eb)`, nested fallbacks for themes. Fails: a blank color from an unset token.
- `CSS.08.04` **@property registration** [P1] · Why: gives type, default, and animation support. Apply: `syntax: "<color>"`, `inherits`, `initial-value`; register animated tokens. Fails: gradients and colors that cannot interpolate.
- `CSS.08.05` **Token layering** [P0] · Why: separates primitives from roles from component values. Apply: primitive → semantic role → component token; components read only the last. Fails: a rebrand requiring edits in 200 components.
- `CSS.08.06` **Scoped theming** [P1] · Why: different themes per region or tenant. Apply: `[data-theme="dark"]`, `.tenant-b` with token overrides, no JS. Fails: a theme swap that requires re-rendering components.
- `CSS.08.07` **Theme switching** [P0] · Why: flash of wrong theme is a visible defect. Apply: inline script sets `data-theme` before paint; persist preference; respect `prefers-color-scheme`. Fails: a white flash on every load in dark mode.
- `CSS.08.08` **System preference** [P1] · Why: users expect their OS choice respected. Apply: `@media (prefers-color-scheme: dark)` as the default, manual override wins. Fails: dark mode forced on users with light preference.
- `CSS.08.09` **Custom properties and JS** [P2] · Why: runtime theming and measurement. Apply: `style.setProperty('--x', value)`, read with `getComputedStyle`. Fails: values read once and never updated on resize.
- `CSS.08.10` **Token documentation** [P1] · Why: a token nobody uses is dead weight. Apply: one source of truth, generated docs, deprecation path. Fails: three tokens for the same gray.
- `CSS.08.11` **Token anti-patterns** [P0] · Why: bad tokens lock in bad design. Apply: no semantic names for raw values, no `--gray-1..20`, no component tokens that mirror CSS properties. Fails: `--button-padding-left-2` sprawl.

## §9 Transforms, transitions, animations — 13

- `CSS.09.01` **transform basics** [P1] · Why: compositor-friendly movement. Apply: `translate`, `scale`, `rotate`, `skew`; compose in one property. Fails: animating `left` instead of `translateX`.
- `CSS.09.02` **transform-origin** [P1] · Why: determines the pivot. Apply: default center; set explicitly for dropdowns and popovers. Fails: a menu that grows from the wrong corner.
- `CSS.09.03` **3D transforms** [P2] · Why: depth and perspective. Apply: `perspective` on the parent, `translateZ`, `rotateX`; keep subtle. Fails: a card flip that clips its content.
- `CSS.09.04` **transition syntax** [P0] · Why: the default for state changes. Apply: `transition: property duration easing delay`; list only what changes. Fails: `transition: all` causing layout jank and surprise fades.
- `CSS.09.05` **Easing curves** [P0] · Why: perceived quality. Apply: `ease-out` for entrances, `ease-in` for exits, custom cubic-beziers for brand feel. Fails: linear motion that feels mechanical.
- `CSS.09.06` **Duration budgets** [P0] · Why: too slow feels broken, too fast is invisible. Apply: 100–150ms hover, 150–250ms UI, 300–500ms entrances. Fails: a 600ms dropdown.
- `CSS.09.07` **@keyframes** [P1] · Why: multi-step animation. Apply: name it, keep 2–4 keyframes, animate transform/opacity. Fails: keyframes on `height` that jank.
- `CSS.09.08` **animation-fill-mode** [P1] · Why: controls state before and after. Apply: `both` for entrance animations that must persist the end state. Fails: content flashing back to its pre-animation position.
- `CSS.09.09` **Staggering** [P1] · Why: sequencing reads as intentional. Apply: `animation-delay` or `--i` custom property, 30–60ms apart, cap total. Fails: 12 items each delayed 200ms.
- `CSS.09.10` **prefers-reduced-motion** [P0] · Why: vestibular safety. Apply: disable transforms and parallax, keep opacity and instant state changes; loading indicators keep a slow opacity pulse with a text label. Fails: a full-page zoom on every route change.
- `CSS.09.11` **will-change** [P1] · Why: hints the compositor, but costs memory. Apply: apply just before animating, remove after; never globally. Fails: dozens of permanent layers exhausting GPU memory.
- `CSS.09.12` **View transitions** [P2] · Why: native cross-document/route animation. Apply: `view-transition-name` on shared elements, wrap in `@supports`. Fails: transitions that break focus or scroll restoration.
- `CSS.09.13` **Animation performance** [P0] · Why: jank is worse than no animation. Apply: transform/opacity only, test on a mid-range Android, avoid layout-triggering properties. Fails: 30fps card hover on a 4-year-old phone.

## §10 Stacking, containment, overflow, clipping — 11

- `CSS.10.01` **z-index requires positioning** [P1] · Why: `z-index` does nothing on static elements. Apply: position or flex/grid item with z-index; prefer semantic layers. Fails: z-index: 9999 that still loses.
- `CSS.10.02` **Stacking contexts** [P0] · Why: explains "impossible" z-index bugs. Apply: created by position+z-index, opacity<1, transform, filter, isolation, will-change. Fails: a modal trapped under a transformed parent.
- `CSS.10.03` **isolation: isolate** [P1] · Why: contains stacking without hacks. Apply: on card or section roots that contain overlays. Fails: badge z-index leaking above the modal.
- `CSS.10.04` **z-index scale** [P1] · Why: ad-hoc numbers collide. Apply: tokens `sticky 100, dropdown 200, overlay 300, modal 400, toast 500, tooltip 600`. Fails: two components both using 999.
- `CSS.10.05` **overflow values** [P1] · Why: controls scroll and clipping per axis. Apply: `hidden`, `auto`, `scroll`, `clip`, `visible`; `clip` avoids creating a scroll container. Fails: `overflow-x: hidden` also clipping `overflow-y`.
- `CSS.10.06` **Scroll containers** [P1] · Why: nested scroll traps users. Apply: one scroll region per context, `overscroll-behavior: contain` on modals and drawers. Fails: scrolling the modal scrolls the page behind it.
- `CSS.10.07` **contain** [P1] · Why: isolates layout and paint work for performance. Apply: `contain: layout paint` on complex cards, `content-visibility: auto` for long lists. Fails: contained elements that depend on outside sizing collapse.
- `CSS.10.08` **content-visibility** [P2] · Why: skips offscreen rendering. Apply: `content-visibility: auto` + `contain-intrinsic-size` to reserve space. Fails: huge scrollbar jumps without intrinsic size.
- `CSS.10.09` **clip vs clip-path** [P2] · Why: legacy vs modern clipping. Apply: `clip-path` for shapes and reveals, `overflow: clip` for boxes. Fails: deprecated `clip` used for non-positioned elements.
- `CSS.10.10` **Sticky positioning constraints** [P1] · Why: sticky fails silently. Apply: needs a scrolling ancestor, a threshold, and no `overflow: hidden` between. Fails: `position: sticky` header that never sticks.
- `CSS.10.11` **Paint order** [P1] · Why: later siblings paint above earlier ones. Apply: understand background → borders → content → outlines; use isolation instead of z-index wars. Fails: an absolutely positioned label hidden behind a sibling's background.
