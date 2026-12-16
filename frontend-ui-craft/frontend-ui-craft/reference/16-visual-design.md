# D16 · Visual design fundamentals — 10 sections · 110 concepts

> Owner of visual craft and art direction. Load §1 before any new screen.
> IDs are stable; never renumber.

## §1 Art direction & visual concept — 11

- `VIS.01.01` **Art direction defined** [P0] · Why: separates designed from generated. Apply: one sentence covering mood, type, color, and density before layout. Fails: starting with a component library and calling it a direction.
- `VIS.01.02` **Six archetypes** [P0] · Why: consistent constraint beats infinite choice. Apply: editorial, soft product, data-dense, brand-forward, brutalist, precision. Fails: soft-product cards on a brutalist page.
- `VIS.01.03` **Reference gathering** [P1] · Why: taste is trained by looking. Apply: collect 5–10 references, name what you are taking (type, color, density, motion). Fails: copying a whole site instead of a principle.
- `VIS.01.04` **Mood before pixels** [P0] · Why: decisions need a target. Apply: three adjectives, one reference set, one anti-reference. Fails: "modern and clean" which describes everything.
- `VIS.01.05` **Direction consistency** [P0] · Why: mixed signals read as amateur. Apply: audit every page for archetype drift; one radius, one type scale, one accent. Fails: three different button styles.
- `VIS.01.06` **Visual hierarchy plan** [P0] · Why: the eye needs an order. Apply: decide primary, secondary, tertiary for each screen before styling. Fails: everything at the same weight and size.
- `VIS.01.07` **Density decision** [P1] · Why: density signals audience and task. Apply: comfortable for consumers, compact for operators. Fails: a trading dashboard with marketing spacing.
- `VIS.01.08` **Contrast of extremes** [P1] · Why: interesting design uses deliberate range. Apply: one very large element against small details, one bold color against neutrals. Fails: every element mid-sized and mid-gray.
- `VIS.01.09` **Signature detail** [P2] · Why: memorability. Apply: one repeatable motif: a rule line, a corner cut, a numeral style, a hover motion. Fails: decoration with no system.
- `VIS.01.10` **Anti-reference** [P1] · Why: prevents drift into cliché. Apply: name what you refuse (gradient hero, emoji icons, glass cards). Fails: the exact AI-slop list appearing anyway.
- `VIS.01.11` **Direction handoff** [P1] · Why: others must extend it. Apply: document archetype, tokens, and rules in one page. Fails: a new page that looks like a different product.

## §2 Layout & composition — 12

- `VIS.02.01` **Grid systems** [P0] · Why: alignment creates order. Apply: 12-column for pages, 4/8pt for components, consistent gutters. Fails: content edges drifting 3px per section.
- `VIS.02.02` **Margins and measure** [P0] · Why: whitespace frames content. Apply: generous outer margins, 65ch measure, consistent section padding. Fails: text touching the viewport edge.
- `VIS.02.03` **Alignment** [P0] · Why: the cheapest quality signal. Apply: every element aligns to something; audit with a grid overlay. Fails: labels and values off by 4px.
- `VIS.02.04` **Proximity** [P0] · Why: grouping communicates relationship. Apply: related items close, unrelated separated by more space. Fails: a label equidistant from two fields.
- `VIS.02.05` **Symmetry vs asymmetry** [P1] · Why: builds tension or calm. Apply: symmetric for trust and forms, asymmetric for editorial and brand. Fails: accidental asymmetry from uneven columns.
- `VIS.02.06` **Balance** [P1] · Why: visual weight must distribute. Apply: compensate a large image with white space or a heavy heading. Fails: everything crowded top-left.
- `VIS.02.07` **Visual rhythm** [P1] · Why: repetition feels intentional. Apply: alternate dense and open sections, repeat spacing steps. Fails: five identical rows with no variation.
- `VIS.02.08` **F-pattern and Z-pattern** [P2] · Why: eye movement on scan-heavy pages. Apply: key info along the top and left, CTA at the Z terminal. Fails: the primary action buried mid-paragraph.
- `VIS.02.09` **Above the fold** [P0] · Why: the first screen decides attention. Apply: value proposition, proof, and primary action visible at 360×640. Fails: a 100vh decorative hero with no information.
- `VIS.02.10` **Container widths** [P0] · Why: consistent page framing. Apply: one max-width per content type (prose, app, marketing), centered. Fails: three different max-widths across pages.
- `VIS.02.11` **Full-bleed and breakout** [P1] · Why: emphasis without a new page. Apply: media spans the viewport, text breaks out to a wider measure sparingly. Fails: one image edge inset while the rest touches the edge.
- `VIS.02.12` **Composition testing** [P0] · Why: layouts fail at real content. Apply: test longest title, fewest items, most items, no image. Fails: a 3-item grid with a lonely orphan.

## §3 Spacing & rhythm systems — 11

- `VIS.03.01` **8pt grid** [P0] · Why: consistent, divisible, hardware-friendly. Apply: all spacing in multiples of 8, 4 for dense UI. Fails: 7px, 13px, 27px margins.
- `VIS.03.02` **Spacing scale** [P0] · Why: decisions become selection, not invention. Apply: 4, 8, 12, 16, 24, 32, 48, 64, 96. Fails: eleven one-off values.
- `VIS.03.03` **Section spacing** [P1] · Why: page rhythm. Apply: 64–96px on marketing, 32–48px in apps, consistent top and bottom. Fails: sections 20px apart then 120px apart.
- `VIS.03.04` **Inline vs block spacing** [P1] · Why: direction matters for RTL. Apply: logical `padding-inline`/`block`, avoid margin collapse reliance. Fails: a mirrored layout with gaps on the wrong side.
- `VIS.03.05` **Spacing inside components** [P0] · Why: padding defines perceived quality. Apply: consistent padding per size, 2:1 ratio between sections and elements. Fails: a card with 12px top and 24px bottom.
- `VIS.03.06` **Optical spacing** [P1] · Why: math and perception differ. Apply: nudge icons and punctuation; circular shapes need less inset. Fails: an icon that looks 2px low because of its bounding box.
- `VIS.03.07` **Whitespace as hierarchy** [P0] · Why: space is a grouping tool, not leftover. Apply: more space around more important groups. Fails: equal gaps everywhere so nothing groups.
- `VIS.03.08` **Density modes** [P1] · Why: one spacing set cannot serve all. Apply: comfortable/standard/compact tokens per context. Fails: a table using marketing section padding.
- `VIS.03.09` **Baseline grid** [P2] · Why: vertical rhythm in text-heavy layouts. Apply: line-height multiples of 4, align blocks to the baseline. Fails: headings and body text on different rhythms.
- `VIS.03.10` **Spacing anti-patterns** [P0] · Why: inconsistent space is instantly visible. Apply: no arbitrary margins, no `margin-bottom` plus `gap`, no magic numbers. Fails: spacing values typed by feel.
- `VIS.03.11` **Spacing audit** [P1] · Why: drift accumulates. Apply: grep for off-scale values, use a grid overlay, fix the top offenders. Fails: 40 distinct margin values in one page.

## §4 Typography: scale, pairing, hierarchy — 13

- `VIS.04.01` **Type scale ratio** [P0] · Why: harmony across sizes. Apply: 1.2 dense, 1.25 product, 1.333 editorial, 1.5 brand. Fails: six sizes chosen by eye.
- `VIS.04.02` **Scale steps** [P0] · Why: too many sizes flatten hierarchy. Apply: 5–7 sizes: caption, body, lead, h3–h1, display. Fails: nine sizes between 14 and 22px.
- `VIS.04.03` **Font pairing** [P1] · Why: contrast with coherence. Apply: serif display + sans body, or one family in multiple weights. Fails: three unrelated families.
- `VIS.04.04` **Line height** [P0] · Why: readability. Apply: 1.5–1.65 body, 1.1–1.25 display, unitless values. Fails: 1.8 body that falls apart into stripes.
- `VIS.04.05` **Measure** [P0] · Why: line length controls reading speed. Apply: 45–75ch, 65 default, narrower for captions. Fails: 140-character lines at 1920px.
- `VIS.04.06` **Tracking** [P1] · Why: large type needs tightening. Apply: −0.02em at 32px+, +0.02–0.06em for all-caps labels. Fails: loose display headings.
- `VIS.04.07` **Weight strategy** [P1] · Why: hierarchy without size changes. Apply: 2–3 weights: regular body, medium UI, semibold headings. Fails: bold everything.
- `VIS.04.08` **Numerals** [P1] · Why: data legibility. Apply: tabular for tables and timers, proportional for prose. Fails: columns that wobble as values update.
- `VIS.04.09` **Headline writing fit** [P1] · Why: type and copy are one decision. Apply: 6–10 words for heroes, `text-wrap: balance`, test at 360px. Fails: a 14-word headline at 64px on mobile.
- `VIS.04.10` **Fallback fonts** [P1] · Why: layout must survive a slow network. Apply: metric-compatible fallback, `size-adjust`, test with fonts blocked. Fails: a 0.2 CLS from a late swap.
- `VIS.04.11` **Text color hierarchy** [P0] · Why: three levels read better than one. Apply: primary, secondary (muted), tertiary (subtle); verify contrast at each. Fails: all text the same gray.
- `VIS.04.12` **Responsive type** [P0] · Why: one size does not fit both. Apply: `clamp()` with bounded growth, reduce scale ratio on mobile. Fails: a 56px h1 wrapping to five lines.
- `VIS.04.13` **Typography audit** [P0] · Why: inconsistency is the loudest signal. Apply: check every text style against the scale, merge near-duplicates. Fails: 18 slightly different paragraph styles.

## §5 Color theory & color systems — 13

- `VIS.05.01` **Color roles** [P0] · Why: structure before shade. Apply: background, surface, border, text, accent, status. Fails: a palette with no stated purpose per color.
- `VIS.05.02` **Neutral ramp** [P0] · Why: most of the UI is neutral. Apply: 8–12 steps with even lightness; tint slightly for warmth or coolness. Fails: five grays that look identical.
- `VIS.05.03` **Accent selection** [P0] · Why: one color carries action. Apply: pick a hue with 600 usable for text on white and 400 on dark. Fails: a yellow accent with white text.
- `VIS.05.04` **Semantic colors** [P0] · Why: status must be unambiguous. Apply: success, warning, danger, info — each with base, subtle background, and text-on. Fails: success and info the same blue.
- `VIS.05.05` **Perceptual palettes** [P1] · Why: HSL produces muddy mid-tones. Apply: OKLCH/OKLAB with constant hue and even lightness steps. Fails: a brand ramp that jumps in brightness.
- `VIS.05.06` **60-30-10** [P1] · Why: balance readable surfaces with emphasis. Apply: 60% neutral background, 30% secondary surface, 10% accent. Fails: an all-accent page.
- `VIS.05.07` **Color temperature** [P1] · Why: mood and brand. Apply: warm neutrals for human/editorial, cool for technical, consistent across surfaces. Fails: warm cards on a cool page.
- `VIS.05.08` **Tints and shades** [P1] · Why: states need variants. Apply: generate hover/active/subtle with `color-mix`, keep hue stable. Fails: hover that shifts hue.
- `VIS.05.09` **Dark theme palette** [P0] · Why: not an inversion. Apply: near-black surfaces, elevated lighter, desaturated accents, lower contrast text. Fails: pure white on pure black.
- `VIS.05.10` **Color accessibility** [P0] · Why: contrast is non-negotiable. Apply: compute ratios, test on the real background, never color-only meaning. Fails: 3.1:1 body text.
- `VIS.05.11` **Color and brand** [P1] · Why: recognition. Apply: one owned color used consistently in actions, focus, and data highlights. Fails: a rainbow dashboard.
- `VIS.05.12` **Charts and categorical colors** [P1] · Why: series must be distinguishable. Apply: 6–8 perceptually distinct hues, ordered palette, never red/green alone. Fails: ten shades of blue.
- `VIS.05.13` **Palette validation** [P0] · Why: palettes fail in context. Apply: render on real backgrounds, check contrast, simulate deuteranopia. Fails: a beautiful swatch sheet unusable in the UI.

## §6 Contrast, hierarchy, focal point — 11

- `VIS.06.01` **Primary focal point** [P0] · Why: every screen answers "look here first". Apply: size, color, or isolation for one element only. Fails: three competing CTAs.
- `VIS.06.02` **Secondary focus** [P1] · Why: guides the next step. Apply: supporting actions at lower contrast and size. Fails: secondary buttons as prominent as primary.
- `VIS.06.03` **Scale contrast** [P0] · Why: big vs small reads as important vs detail. Apply: at least a 2× jump between levels. Fails: 24px h1 and 20px h2.
- `VIS.06.04` **Weight contrast** [P1] · Why: emphasis without size. Apply: pair 600 headings with 400 body; avoid 500 everywhere. Fails: everything semibold.
- `VIS.06.05` **Color contrast as hierarchy** [P1] · Why: draws the eye without shouting. Apply: one saturated element per view, mostly neutrals. Fails: six colored badges competing.
- `VIS.06.06` **Isolation** [P1] · Why: white space creates focus. Apply: give the primary element breathing room, not a border. Fails: a CTA surrounded by four competitors.
- `VIS.06.07` **Depth hierarchy** [P2] · Why: elevation signals layering. Apply: modal > popover > card > page, consistent shadow steps. Fails: every surface with the same shadow.
- `VIS.06.08` **Motion as hierarchy** [P2] · Why: movement draws attention. Apply: animate one thing at a time, on entry only. Fails: five elements animating simultaneously.
- `VIS.06.09` **Squint test** [P0] · Why: verifies hierarchy survives blur. Apply: blur or step back; title, primary action, and content should still lead. Fails: a gray mush with no focal point.
- `VIS.06.10` **Competing signals** [P0] · Why: multiple emphases cancel out. Apply: one primary, one secondary, the rest quiet. Fails: every row bold, colored, and badged.
- `VIS.06.11` **Hierarchy across breakpoints** [P1] · Why: mobile has less room. Apply: preserve order, drop secondary elements, keep the primary action visible. Fails: mobile hiding the only CTA.

## §7 Iconography & illustration — 10

- `VIS.07.01` **Icon style consistency** [P0] · Why: mixed sets look broken. Apply: one library or one stroke width, one corner style, one optical size. Fails: filled and outline icons side by side.
- `VIS.07.02` **Icon sizing** [P0] · Why: alignment and legibility. Apply: 16/20/24 grid, align to text cap height, consistent stroke. Fails: icons at 13px and 27px.
- `VIS.07.03` **Icon meaning** [P1] · Why: unclear icons cost comprehension. Apply: familiar metaphors plus a label or tooltip; never icon-only for novel actions. Fails: a mystery meat menu.
- `VIS.07.04` **Icon and label pairing** [P0] · Why: recognition with certainty. Apply: icon + text for primary actions, icon-only with `aria-label` for universal ones. Fails: unlabeled floppy-disk icons.
- `VIS.07.05` **Illustration role** [P1] · Why: personality and explanation. Apply: empty states, onboarding, errors; one style throughout. Fails: three illustration styles on one flow.
- `VIS.07.06` **Illustration weight** [P1] · Why: competes with content. Apply: limited palette, generous whitespace, no detail below 24px. Fails: a busy illustration distracting from the form.
- `VIS.07.07` **Empty-state illustration** [P1] · Why: turns a dead end into guidance. Apply: one simple image, one sentence, one action. Fails: a sad robot and no way forward.
- `VIS.07.08` **Custom vs library icons** [P2] · Why: brand vs speed. Apply: library for utility, custom for brand-defining moments. Fails: redrawing every icon inconsistently.
- `VIS.07.09` **Icon color** [P1] · Why: inherits meaning. Apply: `currentColor`, semantic variants only for status. Fails: hard-coded icons that ignore dark mode.
- `VIS.07.10` **Accessibility of icons** [P0] · Why: decorative vs meaningful. Apply: `aria-hidden` for decorative, accessible name for actionable. Fails: double announcement ("image, delete, delete").

## §8 Imagery & photography — 9

- `VIS.08.01` **Image style** [P1] · Why: consistency reads as brand. Apply: one treatment: natural light, studio, illustration, duotone. Fails: stock photos from five different eras.
- `VIS.08.02` **Subject and crop** [P0] · Why: faces and focal points must survive breakpoints. Apply: `object-position`, art direction per viewport. Fails: a cropped face on mobile.
- `VIS.08.03` **Authenticity** [P1] · Why: generic stock erodes trust. Apply: real product, real people, specific context. Fails: a handshake photo for a developer tool.
- `VIS.08.04` **Product screenshots** [P0] · Why: the product is the proof. Apply: real UI, realistic data, device frames only if helpful. Fails: a blurred dashboard.
- `VIS.08.05` **Image treatment** [P2] · Why: unifies disparate assets. Apply: consistent grade, subtle overlay for text contrast, no heavy filters. Fails: oversaturated photos next to muted ones.
- `VIS.08.06` **Text over image** [P0] · Why: legibility must be guaranteed. Apply: scrim, gradient, or solid panel; check worst-case area. Fails: white text on a bright sky.
- `VIS.08.07` **Aspect ratios** [P1] · Why: layout stability. Apply: 16:9, 4:3, 1:1 per context, never mixed arbitrarily. Fails: a masonry wall with no rhythm.
- `VIS.08.08` **Performance of imagery** [P0] · Why: images dominate payload. Apply: modern formats, responsive sizes, lazy below fold. Fails: a 4MB hero.
- `VIS.08.09` **Missing image handling** [P1] · Why: real data has gaps. Apply: a neutral placeholder with the right ratio, no broken icon. Fails: alt text sprawling across the layout.

## §9 Depth: elevation, shadow, radius, texture — 10

- `VIS.09.01` **Elevation model** [P0] · Why: depth must mean something. Apply: define 3 levels: flat, raised, overlay. Fails: six shadows with no rule.
- `VIS.09.02` **Shadow anatomy** [P1] · Why: realism and hierarchy. Apply: two layers: tight contact shadow + soft ambient, low alpha. Fails: a single huge black blur.
- `VIS.09.03` **Borders vs shadows** [P0] · Why: dense UI needs crisp separation. Apply: borders for structure, shadows for overlay; avoid both on every card. Fails: bordered cards with heavy shadows.
- `VIS.09.04` **Radius language** [P0] · Why: shape communicates personality. Apply: one base radius, one pill, consistent across components. Fails: 3px, 7px, 12px, 18px on one screen.
- `VIS.09.05` **Nested radius math** [P1] · Why: inner corners look wrong otherwise. Apply: inner radius = outer − padding, or `border-radius: inherit`. Fails: a sharp inner corner inside a round card.
- `VIS.09.06` **Texture and noise** [P2] · Why: warmth and depth without images. Apply: a 2–4% noise overlay on gradients, tileable and subtle. Fails: visible repeating patterns.
- `VIS.09.07` **Glass and blur** [P2] · Why: depth over media. Apply: only over imagery, with a solid fallback and sufficient contrast. Fails: glass panels over text.
- `VIS.09.08` **Dark mode elevation** [P0] · Why: shadows disappear on dark. Apply: lighter surfaces instead of shadows, subtle borders. Fails: black shadows on black cards.
- `VIS.09.09` **Depth and interaction** [P1] · Why: signals affordance. Apply: press = inset or scale 0.98, hover = slight raise, focus = ring. Fails: a button that looks identical in all states.
- `VIS.09.10` **Over-decoration** [P0] · Why: every effect costs clarity. Apply: pick one depth device and use it consistently; remove the rest. Fails: shadow + gradient + glass + texture on one card.

## §10 Brand expression & personality — 10

- `VIS.10.01` **Brand in one sentence** [P0] · Why: design needs a voice. Apply: "confident, technical, understated" or similar, agreed up front. Fails: five adjectives that contradict.
- `VIS.10.02` **Voice and tone** [P1] · Why: copy is part of the visual system. Apply: consistent vocabulary, sentence length, and formality; adjust for errors and success. Fails: playful marketing copy in a payment failure.
- `VIS.10.03` **Logo usage** [P1] · Why: misuse undermines trust. Apply: clear space, minimum size, approved variants, no stretching. Fails: a logo recolored to match a gradient.
- `VIS.10.04` **Brand color usage** [P0] · Why: recognition and restraint. Apply: one owned color for action and identity, neutrals for structure. Fails: the brand color on every surface.
- `VIS.10.05` **Type as brand** [P1] · Why: type is the most-seen asset. Apply: one distinctive display face, one workhorse text face. Fails: default system fonts on a premium brand.
- `VIS.10.06` **Photography and illustration as brand** [P1] · Why: visual language beyond color. Apply: consistent subject, treatment, and composition. Fails: mismatched imagery across pages.
- `VIS.10.07` **Motion personality** [P2] · Why: feel is brand. Apply: crisp 150–180ms for technical UI (100–150ms micro), soft 200–250ms for friendly UI, 300–500ms entrances, consistent easing. Fails: bouncy springs on an enterprise tool.
- `VIS.10.08` **Differentiation** [P1] · Why: sameness loses. Apply: identify what competitors do, deliberately differ on one axis. Fails: the same SaaS template as everyone.
- `VIS.10.09` **Brand vs usability** [P0] · Why: expression must not break function. Apply: brand lives in type, color, imagery, and motion; never in reduced contrast or hidden actions. Fails: a low-contrast "premium" palette.
- `VIS.10.10` **Brand consistency audit** [P1] · Why: drift is inevitable across teams. Apply: a reference page per component, tokens enforced, periodic visual review. Fails: four button styles from four sprints.
