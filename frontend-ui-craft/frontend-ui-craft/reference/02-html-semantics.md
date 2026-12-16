# D02 · HTML & semantics — 6 sections · 50 concepts

> Load sections on demand. IDs are stable; never renumber.

## §1 Document structure & metadata — 8

- `HTML.01.01` **Doctype** [P0] · Why: triggers standards mode; without it quirks mode changes the box model. Apply: `<!doctype html>` as the first line. Fails: mysterious height and percentage bugs in old browsers.
- `HTML.01.02` **html lang** [P0] · Why: drives pronunciation, translation, and hyphenation. Apply: `<html lang="en">`, update on locale change. Fails: screen reader reads English text with the wrong phoneme set.
- `HTML.01.03` **Head order** [P1] · Why: parser order affects first paint. Apply: charset → viewport → title → description → preloads → styles → scripts (defer). Fails: font preload after the stylesheet that requests it.
- `HTML.01.04` **Viewport meta** [P0] · Why: without it mobile renders at 980px and zooms out. Apply: `width=device-width, initial-scale=1`; never disable zoom. Fails: unreadable 8px text on a phone.
- `HTML.01.05` **One h1** [P0] · Why: the page's subject and the primary landmark name. Apply: one h1 matching the page purpose; h2 for sections, no skipped levels. Fails: six h1s from reused card components.
- `HTML.01.06` **title element** [P1] · Why: tab labels, bookmarks, and SR announcement. Apply: `Primary thing — Product`; unique per route. Fails: every tab reads "App".
- `HTML.01.07` **Favicon and manifest** [P2] · Why: polish and PWA identity. Apply: SVG favicon plus PNG fallback, `site.webmanifest`, theme-color. Fails: broken image icon in every tab.
- `HTML.01.08` **Comments and hidden content** [P1] · Why: commented markup still ships. Apply: strip build-time comments; use `<template>` or `hidden` for runtime content. Fails: secrets or stale copy exposed in source.

## §2 Semantic elements & landmark structure — 10

- `HTML.02.01` **header/nav/main/footer** [P0] · Why: creates landmarks that screen-reader users jump between. Apply: one `main`, `nav` per navigation block, `header`/`footer` scoped to section or page. Fails: every screen is a soup of divs with no jump targets.
- `HTML.02.02` **section vs div** [P1] · Why: `section` implies a named region in the outline. Apply: `section` with a heading, `div` for pure styling wrappers. Fails: anonymous sections announced with no name.
- `HTML.02.03` **article** [P1] · Why: marks content that stands alone and is distributable. Apply: posts, comments, cards with their own heading. Fails: a whole page wrapped in `article` for SEO.
- `HTML.02.04` **aside** [P2] · Why: separates complementary content. Apply: related links, ads, pull quotes; it is not a generic sidebar. Fails: critical navigation hidden in `aside`.
- `HTML.02.05` **Heading hierarchy** [P0] · Why: the primary navigation model for assistive tech. Apply: levels reflect structure, not font size; never skip. Fails: h4 used because it "looks right".
- `HTML.02.06` **Landmark completeness** [P1] · Why: lets users skip repeated chrome. Apply: header, nav, main, footer, plus `search` and `form` where relevant. Fails: no skip link and 40 tab stops before content.
- `HTML.02.07` **button vs link** [P0] · Why: semantics define activation and expectation. Apply: `button` for actions, `a href` for navigation; never a clickable div. Fails: middle-click cannot open a "link".
- `HTML.02.08` **Lists for lists** [P1] · Why: announces item count and grouping. Apply: `ul`/`ol` for nav, features, steps; reset styling rather than swapping tags. Fails: SR reads "features" with no item count.
- `HTML.02.09` **figure and figcaption** [P2] · Why: binds media to its description. Apply: charts, diagrams, code samples, images with captions. Fails: caption text orphaned from the image it describes.
- `HTML.02.10` **details/summary** [P1] · Why: native disclosure with keyboard and SR support. Apply: FAQ and progressive disclosure; style the marker, do not rebuild it with divs. Fails: custom accordion missing `aria-expanded` and arrow keys.

## §3 Forms & input types — 10

- `HTML.03.01` **label association** [P0] · Why: the accessible name and click target. Apply: `<label for>` or wrapping label; never placeholder-as-label. Fails: field announced as "edit text, blank".
- `HTML.03.02` **Input type selection** [P0] · Why: changes mobile keyboards and validation. Apply: `email`, `tel`, `url`, `number`, `date`, `search`, `password`. Fails: numeric keyboard absent, user types letters into a quantity.
- `HTML.03.03` **autocomplete tokens** [P1] · Why: enables browser and password-manager fill. Apply: `name`, `email`, `tel`, `street-address`, `cc-number`, `one-time-code`, `current-password`. Fails: users retype long addresses on mobile.
- `HTML.03.04` **inputmode** [P1] · Why: keyboard layout without changing validation. Apply: `inputmode="numeric"` for OTP, `decimal` for money. Fails: full QWERTY for a 6-digit code.
- `HTML.03.05` **Native validation** [P1] · Why: free, accessible, and instant. Apply: `required`, `minlength`, `pattern`, `min/max`, plus server validation; style `:invalid` carefully. Fails: validation only after submit with no field marking.
- `HTML.03.06` **Fieldset and legend** [P1] · Why: groups related controls with a name. Apply: radio groups, address blocks, checkbox sets. Fails: SR announces ten radios with no group context.
- `HTML.03.07` **Error message wiring** [P0] · Why: errors must be announced and associated. Apply: `aria-describedby` to the message, `aria-invalid="true"`, visible text next to the field. Fails: red border only, no explanation, no announcement.
- `HTML.03.08` **Required vs optional** [P1] · Why: reduces abandonment. Apply: mark the minority state; `required` + `aria-required`; explain before the form. Fails: every field starred and no legend.
- `HTML.03.09` **Novalidate** [P2] · Why: required when using custom validation UI. Apply: `novalidate` on the form, then implement messages yourself. Fails: native bubble plus custom error shown together.
- `HTML.03.10` **Form submission semantics** [P1] · Why: Enter key and autofill depend on it. Apply: real `<form>` with a submit button, not a div with onClick; `method` and `action` set. Fails: Enter does nothing; password manager will not save.

## §4 Media: img, picture, video, audio — 8

- `HTML.04.01` **alt text purpose** [P0] · Why: replaces the image for non-visual users. Apply: describe function or content; `alt=""` for decorative; never "image of". Fails: 30 images announced as "IMG_2043.jpg".
- `HTML.04.02` **width and height attributes** [P0] · Why: reserves space and prevents CLS. Apply: intrinsic dimensions on every img plus CSS `max-width: 100%`. Fails: content jumps 0.3 on load.
- `HTML.04.03` **srcset and sizes** [P0] · Why: right bytes for the viewport. Apply: 1x/2x or width descriptors, accurate `sizes`, modern formats. Fails: a 2400px hero downloaded on a 360px phone.
- `HTML.04.04` **picture and art direction** [P1] · Why: different crops per breakpoint or format. Apply: `picture` with `source media/type` and an `img` fallback. Fails: a wide banner cropped to a face on mobile.
- `HTML.04.05` **loading and fetchpriority** [P0] · Why: controls the LCP race. Apply: `loading="eager"` + `fetchpriority="high"` on the hero; `lazy` below the fold. Fails: lazy hero delays LCP by a full viewport.
- `HTML.04.06` **Video attributes** [P1] · Why: autoplay and accessibility rules differ by browser. Apply: `muted playsinline loop preload="metadata"`, captions track, poster image. Fails: autoplay blocked and a black box shown instead.
- `HTML.04.07` **Captions and transcripts** [P1] · Why: required for deaf users and SEO. Apply: WebVTT track with `kind="captions"`, transcript link for audio. Fails: audio-only content with no text alternative.
- `HTML.04.08` **Decorative media** [P2] · Why: should not cost attention or bytes. Apply: CSS background or `alt=""` + `aria-hidden`, compress hard. Fails: a 2MB texture announced by the screen reader.

## §5 Tables, lists, details/dialog — 7

- `HTML.05.01` **caption and scope** [P0] · Why: binds headers to cells for SR navigation. Apply: `<caption>`, `th scope="col|row"`, `thead/tbody`. Fails: a data grid read as an undifferentiated stream.
- `HTML.05.02` **Tables vs grids** [P1] · Why: table semantics are for data, not layout. Apply: real table for tabular data; CSS grid for layout. Fails: SR announces "table with 12 columns" for a page skeleton.
- `HTML.05.03` **Responsive table patterns** [P0] · Why: wide tables break 360px. Apply: horizontal scroll container with sticky first column, or stacked cards with labels, or priority columns. Fails: clipped cells with no way to see them.
- `HTML.05.04` **Alignment and units** [P1] · Why: scanability and trust. Apply: numbers right-aligned with tabular figures, text left, units in the header. Fails: decimal points jitter and columns cannot be compared.
- `HTML.05.05` **Empty and partial tables** [P0] · Why: the common real state. Apply: colSpan empty state with cause and action; skeleton rows while loading. Fails: a blank rectangle with no explanation.
- `HTML.05.06` **dialog element** [P1] · Why: native modal semantics, focus trap, and Escape. Apply: `showModal()`, `::backdrop`, labelled by heading; return focus on close. Fails: custom modal where Tab escapes to the page behind.
- `HTML.05.07` **Row actions and bulk select** [P1] · Why: tables are workspaces, not just displays. Apply: persistent action column, selection count + bulk bar, confirm destructive. Fails: hidden hover-only actions on touch devices.

## §6 SEO, social metadata, structured data — 7

- `HTML.06.01` **Title and description** [P1] · Why: the search result's click-through. Apply: unique title ≤60 chars, description 140–160 chars with the benefit. Fails: every page titled "Home".
- `HTML.06.02` **Canonical URL** [P1] · Why: prevents duplicate-content dilution. Apply: absolute self-referencing canonical; one per page. Fails: paginated pages all canonical to page one.
- `HTML.06.03` **robots meta** [P2] · Why: controls indexing and snippet length. Apply: `noindex` on private and thin pages, `max-snippet`, `max-image-preview`. Fails: staging accidentally indexed.
- `HTML.06.04` **Open Graph and Twitter cards** [P1] · Why: link previews drive a large share of clicks. Apply: `og:title`, `og:description`, `og:image` 1200×630 absolute URL, `twitter:card`. Fails: a blank gray preview in chat apps.
- `HTML.06.05` **Structured data** [P2] · Why: rich results and entity clarity. Apply: JSON-LD for Product, Article, FAQ, Organization, BreadcrumbList; validate. Fails: invalid nesting that Google ignores.
- `HTML.06.06` **Crawlability** [P2] · Why: JS-rendered content may not be indexed. Apply: SSR/SSG for primary content, real links, sitemap.xml, robots.txt. Fails: a client-only page that search engines see as empty.
- `HTML.06.07` **Semantic URL structure** [P2] · Why: readable, stable, shareable. Apply: lowercase, hyphenated, no IDs where a slug works, no trailing slash inconsistency. Fails: `/p?id=88213&ref=x` shared publicly.
