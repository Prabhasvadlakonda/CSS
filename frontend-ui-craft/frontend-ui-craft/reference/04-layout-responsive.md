# D04 · CSS layout & responsive — 8 sections · 90 concepts

> Owner of responsive mechanics. Other domains reference these sections.
> IDs are stable; never renumber.

## §1 Normal flow, display, formatting contexts — 11

- `LAY.01.01` **Normal flow** [P0] · Why: the baseline every layout disrupts. Apply: block boxes stack, inline boxes run in lines; start here, add layout only where needed. Fails: absolute positioning used to place everything.
- `LAY.01.02` **display values** [P0] · Why: chooses the formatting context. Apply: `block`, `inline`, `inline-block`, `flex`, `grid`, `none`, `contents`. Fails: `display: none` used when `hidden` semantics were needed.
- `LAY.01.03` **Block formatting context** [P1] · Why: contains floats and margins. Apply: created by `flow-root`, overflow, flex/grid items; use `display: flow-root` to contain. Fails: a floated child escaping its parent.
- `LAY.01.04` **Inline formatting context** [P1] · Why: explains whitespace and vertical alignment. Apply: `vertical-align` only affects inline-level; use flex for alignment instead. Fails: mystery gaps under images (inline baseline).
- `LAY.01.05` **display: contents** [P2] · Why: removes a wrapper from layout but not semantics. Apply: use with care; accessibility support has historically been inconsistent. Fails: a list wrapper removed and its semantics lost.
- `LAY.01.06` **Anonymous boxes** [P2] · Why: the browser generates boxes you did not write. Apply: expect text nodes between flex items to become anonymous items. Fails: unexpected gaps from stray whitespace in flex containers.
- `LAY.01.07` **Writing modes** [P2] · Why: vertical and RTL layouts. Apply: `writing-mode: vertical-rl`, logical properties follow. Fails: hard-coded left/right that breaks in vertical text.
- `LAY.01.08` **Flow-relative spacing** [P0] · Why: one layout works in LTR and RTL. Apply: `margin-inline`, `padding-inline`, `inset-inline-start`. Fails: a mirrored layout with the icon on the wrong side.
- `LAY.01.09` **Overflow interaction with flow** [P1] · Why: flow containers can leak. Apply: `min-width: 0` on flex/grid children, `overflow-wrap` on text. Fails: a long token forcing the whole grid wider.
- `LAY.01.10` **Height: auto and percentage** [P1] · Why: percentages need a definite parent height. Apply: prefer `min-height`, `aspect-ratio`, or grid `1fr` rows. Fails: a full-height panel collapsing to content.
- `LAY.01.11` **Layout debugging** [P0] · Why: most bugs are one property, not the whole file. Apply: toggle outline, inspect computed display/position, check parent constraints. Fails: rewriting a grid when the parent had `overflow: hidden`.

## §2 Flexbox — 14

- `LAY.02.01` **Main axis vs cross axis** [P0] · Why: every flex property is relative to it. Apply: `flex-direction` sets the main axis; all alignment follows. Fails: `align-items` used expecting horizontal alignment in a row.
- `LAY.02.02` **justify-content** [P0] · Why: distributes along the main axis. Apply: `flex-start/end`, `center`, `space-between/around/evenly`. Fails: `space-between` with one item pinning it to the start.
- `LAY.02.03` **align-items** [P0] · Why: aligns on the cross axis. Apply: `stretch` default, `center`, `flex-start/end`, `baseline` for text rows. Fails: icons and labels not optically centered.
- `LAY.02.04` **align-self** [P1] · Why: per-item cross-axis override. Apply: on one child to break alignment. Fails: wrapper hacks to fix one misaligned item.
- `LAY.02.05` **flex-grow** [P1] · Why: distributes free space. Apply: `flex: 1 1 0` for equal columns, `flex-grow: 0` for fixed rails. Fails: `flex: 1` everywhere causing uneven content widths.
- `LAY.02.06` **flex-shrink** [P1] · Why: controls compression. Apply: `flex-shrink: 0` on icons and avatars, default 1 on text. Fails: a 16px icon squashed to 4px in a tight row.
- `LAY.02.07` **flex-basis** [P1] · Why: the initial main size. Apply: use with `grow`/`shrink`; `basis: 0` for equal distribution, `auto` for content. Fails: `width` and `flex-basis` fighting each other.
- `LAY.02.08` **flex shorthand** [P1] · Why: ambiguity causes bugs. Apply: `flex: 1 1 auto` (default-ish), `flex: 1` = `1 1 0%`, `flex: none` = `0 0 auto`. Fails: assuming `flex: 1` preserves content width.
- `LAY.02.09` **gap** [P0] · Why: spacing without margin hacks. Apply: `gap` and `row-gap` on flex; replaces negative-margin grids. Fails: doubled spacing from gap plus margins.
- `LAY.02.10` **Wrapping** [P1] · Why: reflow at narrow widths. Apply: `flex-wrap: wrap` + `flex-basis` for responsive rows, `min-width` on items. Fails: items shrinking to unreadable slivers instead of wrapping.
- `LAY.02.11` **min-width: 0** [P0] · Why: flex items refuse to shrink below content by default. Apply: set `min-width: 0` on text containers that need to truncate. Fails: ellipsis never appearing; the row just overflows.
- `LAY.02.12` **Order** [P2] · Why: visual reorder without DOM change. Apply: use sparingly; it breaks tab order. Fails: keyboard focus jumping around the page.
- `LAY.02.13` **Nested flex pitfalls** [P1] · Why: percentage and alignment compound. Apply: give each nested container its own `min-width: 0` and explicit axis. Fails: a nested row that overflows only when text is long.
- `LAY.02.14` **Flex vs grid choice** [P0] · Why: wrong tool creates fragile layout. Apply: flex for one-dimensional distribution, grid for two-dimensional structure. Fails: a flex row imitating a dashboard grid with percentage widths.

## §3 Grid — 14

- `LAY.03.01` **grid-template-columns** [P0] · Why: defines the column structure. Apply: `repeat(12, minmax(0, 1fr))`, `auto-fit`, named lines. Fails: bare `1fr` letting content force overflow.
- `LAY.03.02` **grid-template-rows** [P1] · Why: controls vertical structure. Apply: explicit rows for shells, `auto` for content, `minmax` for limits. Fails: implicit rows with no sizing control.
- `LAY.03.03` **fr units** [P0] · Why: proportional track sizing. Apply: `minmax(0, 1fr)` to allow shrinking, account for gaps. Fails: `1fr 1fr 1fr` + fixed sidebar overflowing.
- `LAY.03.04` **repeat() and auto-fit/auto-fill** [P0] · Why: responsive track counts without media queries. Apply: `repeat(auto-fit, minmax(16rem, 1fr))`; `auto-fill` keeps empty tracks. Fails: cards stretching to 900px on a wide screen.
- `LAY.03.05` **minmax()** [P0] · Why: bounds track sizes. Apply: `minmax(12rem, 1fr)`, `minmax(0, 1fr)`, `minmax(auto, 40ch)`. Fails: a sidebar that shrinks to 0 but never stops growing.
- `LAY.03.06` **grid-template-areas** [P1] · Why: readable page structure. Apply: name regions for shells and dashboards; align with DOM order. Fails: areas that reorder content away from reading order.
- `LAY.03.07` **Placement by line and span** [P1] · Why: precise composition. Apply: `grid-column: 1 / -1`, `span 2`, `grid-area: 2 / 1 / 3 / 3`. Fails: items landing in implicit tracks unexpectedly.
- `LAY.03.08` **Implicit tracks** [P1] · Why: unplaced items create rows you did not size. Apply: `grid-auto-rows: minmax(0, auto)` and explicit placement. Fails: a card forced into a 12-column implicit row.
- `LAY.03.09` **gap, row-gap, column-gap** [P0] · Why: native spacing. Apply: one gap value per grid, aligned to the spacing scale. Fails: mixed gap and margins producing uneven rhythm.
- `LAY.03.10` **Alignment in grid** [P1] · Why: two axes with per-track control. Apply: `justify-items/self`, `align-items/self`, `place-content`. Fails: a centered card also centering its internal text unexpectedly.
- `LAY.03.11` **Dense packing** [P2] · Why: fills holes but changes visual order. Apply: `grid-auto-flow: dense` only for galleries where order is not meaningful. Fails: reading order diverging from DOM order.
- `LAY.03.12` **Subgrid** [P1] · Why: aligns nested content to the parent's tracks. Apply: `grid-template-columns: subgrid` in children; progressive enhancement. Fails: cards with misaligned internal rows.
- `LAY.03.13` **Grid for page shell** [P0] · Why: the most maintainable app layout. Apply: `grid-template: "sidebar header" 64px "sidebar main" 1fr / 240px 1fr`. Fails: nested flex wrappers that break independently.
- `LAY.03.14` **Grid performance** [P2] · Why: very large grids can be expensive. Apply: virtualize huge data grids; avoid thousands of tracks. Fails: a 1,000-cell CSS grid that stalls style recalculation.

## §4 Positioning & containing blocks — 11

- `LAY.04.01` **static** [P1] · Why: the default and the reference frame. Apply: leave it unless repositioning is required. Fails: `position: relative` added everywhere with no offset.
- `LAY.04.02` **relative** [P0] · Why: offsets without leaving flow, and establishes a containing block. Apply: use as an anchor for absolute children; avoid offsets that shift layout visually. Fails: a "nudge" that leaves a gap behind.
- `LAY.04.03` **absolute** [P0] · Why: precise placement out of flow. Apply: needs a positioned ancestor; `inset: 0` fills, `inset-inline-end` anchors. Fails: anchoring to the viewport by accident.
- `LAY.04.04` **Containing block** [P0] · Why: absolute and fixed resolve against different ancestors. Apply: transform/filter/contain create one; verify with DevTools. Fails: a tooltip positioned relative to a transformed card.
- `LAY.04.05` **fixed** [P1] · Why: viewport-anchored chrome. Apply: headers, FABs, bottom bars; account for safe areas and mobile chrome. Fails: fixed footer covering the last form field.
- `LAY.04.06` **sticky** [P0] · Why: headers and table columns that follow scroll. Apply: `top: 0` in a scroll container with no `overflow: hidden` ancestor. Fails: sticky element that scrolls away because a parent clips.
- `LAY.04.07` **inset shorthand** [P1] · Why: concise anchoring that is RTL-safe. Apply: `inset: 0`, `inset-inline: 0 1rem`, `inset-block-start`. Fails: left/right pairs that break in RTL.
- `LAY.04.08` **Overlay positioning** [P0] · Why: dropdowns and tooltips must not clip or misplace. Apply: anchor to the trigger, flip when near the edge, use a portal or top layer. Fails: a dropdown clipped by `overflow: hidden`.
- `LAY.04.09` **Popover API and top layer** [P1] · Why: native escape from clipping and stacking. Apply: `popover` attribute + `showPopover()`, anchor positioning where supported. Fails: z-index escalation instead of the top layer.
- `LAY.04.10` **Safe area insets** [P2] · Why: notches and home indicators. Apply: `env(safe-area-inset-bottom)` + `viewport-fit=cover`. Fails: a bottom CTA under the iOS home bar.
- `LAY.04.11` **Positioning debugging** [P1] · Why: wrong containing block is the usual cause. Apply: check the nearest positioned/transformed ancestor, then offsets. Fails: adding `!important` where a parent transform was the cause.

## §5 Responsive strategy & breakpoints — 12

- `LAY.05.01` **Mobile-first** [P0] · Why: forces content priority and simpler defaults. Apply: base styles for small, add at `min-width`. Fails: desktop CSS with `max-width` patches that fight each other.
- `LAY.05.02` **Breakpoint selection** [P0] · Why: device widths are not design widths. Apply: start from 360/768/1024/1280/1920, break where the layout breaks; name them semantically. Fails: 15 breakpoints tuned to specific phones.
- `LAY.05.03` **Content-driven breakpoints** [P0] · Why: text length and data shape matter more than device. Apply: resize the container until it looks wrong, add the breakpoint there. Fails: perfect at 375 and 1440 but broken at 900.
- `LAY.05.04` **Fluid vs stepped layout** [P1] · Why: some regions should stretch, others snap. Apply: fluid type/space via clamp, stepped columns at breakpoints. Fails: a 12-column grid squeezed to one column with unreadable widths.
- `LAY.05.05` **Touch targets** [P0] · Why: thumb accuracy; WCAG 2.5.8 (AA) is 24×24 with exceptions, 2.5.5 (AAA) is 44×44. Apply: 44×44 design target, 24×24 AA floor, spacing between targets, full-row click where sensible. Fails: 24px icon buttons side by side.
- `LAY.05.06` **Mobile navigation patterns** [P0] · Why: desktop nav fails on small screens. Apply: bottom bar for 3–5 destinations, drawer for secondary, sticky search. Fails: a 9-item top nav collapsed into a mystery icon.
- `LAY.05.07` **Table adaptation** [P0] · Why: tables are the hardest responsive element. Apply: priority columns, stacked cards with labels, horizontal scroll with sticky key column. Fails: tiny text squeezed to fit instead of adapting.
- `LAY.05.08` **Responsive media** [P1] · Why: correct crop and bytes. Apply: `object-fit`, `aspect-ratio`, `picture` for art direction, `srcset` for density. Fails: a portrait hero cropped at the eyes.
- `LAY.05.09` **Container vs viewport queries** [P1] · Why: components live in slots, not pages. Apply: use container queries for components, media queries for page-level changes. Fails: a card designed for full width dropped into a sidebar.
- `LAY.05.10` **Zoom and text scaling** [P0] · Why: users zoom to 200% and set larger text. Apply: test at 200% zoom and 200% font; no fixed heights on text. Fails: clipped buttons at 200% zoom (WCAG 1.4.4).
- `LAY.05.11` **Landscape and split view** [P2] · Why: short viewports hide vertical content. Apply: test 360×640 landscape and 50/50 split; avoid 100vh heroes. Fails: a modal taller than the landscape viewport with no scroll.
- `LAY.05.12` **Responsive testing matrix** [P0] · Why: confidence requires evidence. Apply: 360, 768, 1024, 1280, 1920; check scroll, focus, and text at 200%. Fails: shipping after one desktop screenshot.

## §6 Container queries, subgrid, :has() — 11

- `LAY.06.01` **container-type** [P0] · Why: enables queries against the component's slot. Apply: `inline-size` on wrappers that change layout; `size` only for two-axis. Fails: container queries that never match without a container.
- `LAY.06.02` **@container syntax** [P0] · Why: the component adapts to its parent. Apply: `@container (min-width: 30rem) { ... }`, name containers for clarity. Fails: media queries used for a reusable card.
- `LAY.06.03` **Named containers** [P1] · Why: avoids querying the wrong ancestor. Apply: `container-name: card`, `@container card (min-width: ...)`. Fails: nesting picks an outer container unexpectedly.
- `LAY.06.04` **Container units** [P1] · Why: sizing relative to the slot. Apply: `cqi` for inline size, `cqmin`/`cqmax`; cap with clamp. Fails: text scaling to unusable sizes in a narrow rail.
- `LAY.06.05` **Style container queries** [P2] · Why: adapt by state, not only size. Apply: `@container style(--variant: compact)`. Fails: expecting universal support without a fallback.
- `LAY.06.06` **Subgrid alignment** [P1] · Why: nested cards align to the page grid. Apply: parent defines tracks, child uses `subgrid` for its rows. Fails: card headers at different heights across a row.
- `LAY.06.07` **:has() selector** [P0] · Why: parent and sibling styling based on descendants. Apply: `form:has(:invalid)`, `.card:has(img)`; keep selectors narrow. Fails: broad `:has()` selectors that restyle the whole page.
- `LAY.06.08` **:has() state patterns** [P1] · Why: removes JS for common UI states. Apply: empty state via `:has(.item)`, selection count, error summary. Fails: a `ResizeObserver` where CSS would do.
- `LAY.06.09` **Progressive enhancement** [P1] · Why: features ship before universal support. Apply: `@supports`, sensible base styles, no layout breakage without the feature. Fails: a grid-only layout that collapses in older browsers.
- `LAY.06.10` **Nesting containers** [P2] · Why: component inside component. Apply: name each, query the nearest, test at both sizes. Fails: a card query matching the outer page container.
- `LAY.06.11` **Container query performance** [P2] · Why: too many containers can cost style work. Apply: containerize layout boundaries, not every div. Fails: a list of 1,000 containerized rows.

## §7 Fluid sizing and intrinsic layout — 9

- `LAY.07.01` **clamp for type** [P0] · Why: readable at every width without breakpoints. Apply: `clamp(1.75rem, 1.2rem + 2vw, 3rem)`, bound both ends. Fails: a heading that is 80px on a laptop.
- `LAY.07.02` **clamp for space** [P1] · Why: section rhythm scales with viewport. Apply: `clamp(2rem, 5vw, 6rem)` for section padding. Fails: 120px padding on a 768px tablet.
- `LAY.07.03` **Fluid gutters** [P1] · Why: edge spacing should not be fixed on mobile. Apply: `padding-inline: clamp(1rem, 4vw, 3rem)`. Fails: 48px gutters on a 320px screen.
- `LAY.07.04` **Measure and line length** [P0] · Why: 45–75 characters is the readable range. Apply: `max-width: 65ch` on prose, narrower for captions. Fails: full-width paragraphs on a 1920px monitor.
- `LAY.07.05` **Intrinsic grid** [P1] · Why: layout that responds without queries. Apply: `repeat(auto-fit, minmax(min(100%, 20rem), 1fr))`. Fails: overflow on a 320px screen from a fixed minimum.
- `LAY.07.06` **Flex-basis percentages with gap** [P1] · Why: 33.33% + gap overflows. Apply: `flex-basis: calc((100% - 2 * var(--gap)) / 3)`, or use grid. Fails: a third column wrapped to the next row.
- `LAY.07.07` **Aspect-ratio grids** [P1] · Why: consistent media without fixed heights. Apply: `aspect-ratio` on wrappers, `object-fit: cover`. Fails: mixed image heights breaking the grid rhythm.
- `LAY.07.08` **Density scaling** [P2] · Why: the same component in marketing vs admin. Apply: a `--density` token or container query switching spacing. Fails: a table component with 64px rows.
- `LAY.07.09` **Fluid limits** [P1] · Why: unbounded fluid values become absurd. Apply: always clamp min and max; cap the container at 80rem. Fails: 24px body text on a 4K monitor.

## §8 Page shells: sidebar, holy grail, dashboard — 8

- `LAY.08.01` **Sidebar shell** [P0] · Why: the dominant app layout. Apply: grid `240px 1fr`, collapsible to icons, sticky, independent scroll. Fails: the sidebar scrolling away with content.
- `LAY.08.02` **Header shell** [P0] · Why: persistent identity and search. Apply: sticky 56–64px, grid `auto 1fr auto`, blur or border on scroll. Fails: a 96px header eating mobile viewport.
- `LAY.08.03` **Holy grail** [P2] · Why: classic three-column content layout. Apply: grid `200px 1fr 240px` collapsing at 1024. Fails: both rails visible at 768 with unreadable center.
- `LAY.08.04` **Dashboard grid** [P0] · Why: KPI + chart + table composition. Apply: 12-column grid, KPI row spans 3 each, chart spans 8, activity spans 4. Fails: six equal cards and no hierarchy.
- `LAY.08.05` **Split pane** [P1] · Why: list/detail without navigation. Apply: grid `minmax(280px, 380px) 1fr`, independent scroll, draggable divider. Fails: the list and detail scrolling as one long page.
- `LAY.08.06` **Full-bleed sections** [P1] · Why: marketing rhythm. Apply: max-width inner container, background spans viewport, consistent vertical padding. Fails: content and background misaligned at the edges.
- `LAY.08.07` **Scroll regions** [P1] · Why: shells must scroll independently. Apply: `min-height: 0` on grid children, one `overflow: auto` per pane. Fails: the whole page scrolling instead of the table body.
- `LAY.08.08` **Shell responsiveness** [P0] · Why: app chrome consumes small screens. Apply: sidebar → drawer under 1024, header condenses, bottom nav on mobile. Fails: a 240px sidebar on a 360px phone.
