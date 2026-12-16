# D20 · IA & content — 5 sections · 40 concepts

> Owner of copy and content structure. Other domains reference these sections.
> IDs are stable; never renumber.

## §1 Navigation models & wayfinding — 9

- `IA.01.01` **Global vs local nav** [P0] · Why: users need both where am I and where can I go. Apply: persistent global nav, local nav for the section. Fails: one flat menu containing everything.
- `IA.01.02` **Navigation patterns** [P1] · Why: matches scale and device. Apply: top bar for ≤6 destinations, sidebar for apps, bottom bar for mobile primaries. Fails: a 12-item top nav.
- `IA.01.03` **Breadcrumbs** [P0] · Why: orientation in deep hierarchies. Apply: on 3+ levels, linked, current page unlinked, not a substitute for back. Fails: a breadcrumb that only shows "Home".
- `IA.01.04` **Current location** [P0] · Why: users must know where they are. Apply: `aria-current="page"`, visible active state. Fails: every nav item looking identical.
- `IA.01.05` **Depth and breadth** [P1] · Why: too deep hides, too broad overwhelms. Apply: 2–3 levels, search for the long tail. Fails: settings nested five levels.
- `IA.01.06` **Back and cancel** [P0] · Why: escape routes are essential. Apply: explicit back, cancel preserves nothing but warns, browser back works. Fails: a modal with no close and no Escape.
- `IA.01.07` **Sidebar grouping** [P1] · Why: scales without a wall of links. Apply: 5–7 groups with labels, collapse secondary. Fails: 30 ungrouped items.
- `IA.01.08` **Mobile navigation** [P0] · Why: limited space. Apply: bottom bar 3–5, drawer for the rest, search prominent. Fails: a hamburger hiding all navigation.
- `IA.01.09` **Wayfinding cues** [P1] · Why: reduces disorientation. Apply: page title, section label, counts, empty breadcrumbs. Fails: an unlabeled detail view.

## §2 Labeling, taxonomy, search — 8

- `IA.02.01` **Label clarity** [P0] · Why: labels are the interface. Apply: user vocabulary, not internal jargon; specific over generic. Fails: "Entities" and "Records".
- `IA.02.02` **Consistency** [P1] · Why: one concept, one word. Apply: glossary of terms, use everywhere including errors and emails. Fails: "workspace", "project", and "team" for one thing.
- `IA.02.03` **Taxonomy** [P1] · Why: enables filtering and grouping. Apply: mutually exclusive categories, clear naming, documented. Fails: overlapping tags that mean the same.
- `IA.02.04` **Search vs filter** [P0] · Why: different intents. Apply: search for text, filters for attributes, both combinable and visible. Fails: filters hidden inside search.
- `IA.02.05` **Search results** [P0] · Why: users judge relevance instantly. Apply: highlight matches, show type and context, empty state with suggestions. Fails: a list of unlabeled matches.
- `IA.02.06` **Synonyms and typo tolerance** [P1] · Why: users do not know your vocabulary. Apply: synonym lists, fuzzy matching, "did you mean". Fails: zero results for a plural.
- `IA.02.07` **Zero results** [P0] · Why: a dead end loses the task. Apply: explain, suggest spelling, remove filters, offer browse. Fails: "No results" and nothing else.
- `IA.02.08` **Faceted filtering** [P1] · Why: large catalogs need narrowing. Apply: counts per facet, multi-select clarity, reset all. Fails: filters that produce zero without warning.

## §3 Microcopy & UI writing — 9

- `IA.03.01` **Voice and tone** [P1] · Why: consistent personality with situational adjustment. Apply: same voice, calmer tone for errors, warmer for success. Fails: jokes in a payment failure.
- `IA.03.02` **Button labels** [P0] · Why: the label promises the outcome. Apply: verb + object, specific ("Create project"), match the result. Fails: "Submit", "OK", "Continue".
- `IA.03.03` **Error messages** [P0] · Why: recovery depends on comprehension. Apply: what happened, why, what to do; no codes alone. Fails: "Something went wrong."
- `IA.03.04` **Empty states** [P0] · Why: first-run guidance. Apply: what goes here, why it matters, one action. Fails: "No data."
- `IA.03.05` **Helper text** [P1] · Why: prevents errors before they happen. Apply: format, constraints, examples, placed before the field. Fails: rules revealed only after failure.
- `IA.03.06` **Confirmations** [P1] · Why: destructive actions need clarity. Apply: name the object and consequence, confirm button restates the verb. Fails: "Are you sure?" for every action.
- `IA.03.07` **Success messages** [P1] · Why: confirms and guides next steps. Apply: what happened, what's next, link to the result. Fails: a toast that just says "Success".
- `IA.03.08` **Numbers and dates** [P1] · Why: ambiguity causes mistakes. Apply: locale-aware formatting, units, unambiguous dates ("12 Mar 2026"). Fails: 03/04/2026 with no locale.
- `IA.03.09` **Inclusive language** [P1] · Why: clarity and respect. Apply: plain words, no idioms, no gendered defaults, no ableist metaphors. Fails: "blind spot" in an error message.

## §4 Content structure & scanning patterns — 7

- `IA.04.01` **Inverted pyramid** [P0] · Why: users scan before reading. Apply: conclusion first, then detail, then background. Fails: a 400-word preamble before the answer.
- `IA.04.02` **Scannability** [P0] · Why: reading on screen is effortful. Apply: short paragraphs, descriptive headings, lists, bold key phrases. Fails: a wall of text.
- `IA.04.03` **Heading hierarchy as content** [P1] · Why: headings are navigation. Apply: descriptive h2/h3, no "Introduction" or "Overview" unless meaningful. Fails: headings that only say "Section 1".
- `IA.04.04` **Progressive disclosure in copy** [P1] · Why: detail on demand. Apply: summary + expandable detail, keep the key fact visible. Fails: critical terms inside a collapsed FAQ.
- `IA.04.05` **Table content** [P1] · Why: comparison is a core task. Apply: consistent units, aligned numbers, meaningful column names. Fails: "Value 1" and "Value 2".
- `IA.04.06` **Content templates** [P2] · Why: consistency at scale. Apply: a pattern per page type (feature, doc, case study). Fails: every page inventing its structure.
- `IA.04.07` **Content audit** [P1] · Why: stale copy misleads. Apply: inventory pages, flag outdated claims, assign owners. Fails: pricing copy from two years ago.

## §5 Localization & i18n UX — 7

- `IA.05.01` **Externalized strings** [P0] · Why: hard-coded text blocks translation. Apply: message catalogs with keys, no concatenation. Fails: `"Hello " + name + "!"` impossible to translate.
- `IA.05.02` **Pluralization** [P0] · Why: languages have 2–6 plural forms. Apply: ICU messages / `Intl.PluralRules`, never `count === 1`. Fails: "1 items".
- `IA.05.03` **Text expansion** [P1] · Why: translations grow 30–40%. Apply: flexible containers, no fixed-width buttons, test with German. Fails: a clipped "Speichern".
- `IA.05.04` **RTL layout** [P0] · Why: Arabic and Hebrew are major markets. Apply: `dir`, logical properties, mirror directional icons. Fails: a back arrow pointing the wrong way.
- `IA.05.05` **Locale formatting** [P1] · Why: numbers, dates, currency differ. Apply: `Intl.*` with the user's locale, never hard-coded. Fails: $1,234.56 shown to a German user.
- `IA.05.06` **Images with text** [P1] · Why: cannot be translated. Apply: text as HTML overlays, per-locale assets where unavoidable. Fails: a hero with baked-in English.
- `IA.05.07` **Locale switching** [P1] · Why: users must control language. Apply: visible switcher, persist, update `lang`, translate the current page. Fails: switching to a locale that only exists on the homepage.
