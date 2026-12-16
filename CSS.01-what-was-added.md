# CSS §1 — What was added and what changed

> Section: §1 Syntax, selectors, combinators
> This file: plain-language guide to the additions and corrections in §1
> Condensed index: `frontend-ui-craft/frontend-ui-craft/reference/03-css-core.md:7`–`:21`
> New entries: `CSS.01.13`–`CSS.01.15` at `frontend-ui-craft/frontend-ui-craft/reference/03-css-core.md:19`–`:21`

## 1. Short version

Section §1 now has **15 concepts**, `CSS.01.01`–`CSS.01.15`.

- The original 12 entries kept their IDs, names, and priorities.
- **Three concepts were added at the end**:
  1. `CSS.01.13` — `:root` and universal
  2. `CSS.01.14` — Link and action states
  3. `CSS.01.15` — `:lang()` and `:dir()`
- Nine of the original 12 lines were reworded to remove overstatements or add important details. Their IDs and priorities did not change.
- Section §1 went from **20 entries to 15**: the final line uses the three kept additions, and five extra entries were removed.

Counts now:

| Item | Count |
|---|---:|
| §1 concepts | 15 |
| CSS core concepts | 123 |
| Whole skill concepts | 1,528 |

---

## 2. The three new concepts in plain language

## 2.1 `CSS.01.13` — `:root` and universal

### The simple idea

- **`:root`** means "the root element of the document."
  In an HTML page, that is the `<html>` element.
- **`*`** means "every element."

```css
:root {
  --brand: #2457a6;
  --space: 1rem;
}

* {
  box-sizing: border-box;
}
```

### Why `:root` is useful

The root element is a natural place to keep design tokens.
Custom properties set on `:root` are inherited by everything inside the page.

```css
:root {
  --brand: #2457a6;
}

button {
  background: var(--brand);
}
```

### The important weight difference

| Selector | Weight | Simple meaning |
|---|---|---|
| `:root` | `0,1,0` | It is a pseudo-class |
| `html` | `0,0,1` | It is a type selector |
| `*` | `0,0,0` | The universal selector is ignored |

`:root` and `html` point to the same element in an HTML page, but `:root` has higher specificity.

```css
:root { --space: 1rem; }
html { --space: 2rem; }  /* loses to :root */
```

### Why `*` is still powerful

`*` has **zero specificity**, but it still beats normal user-agent styles.
That is because author styles outrank user-agent styles in the cascade.

So this rule really does remove default margins:

```css
* { margin: 0; }
```

That can be what you want, or it can erase useful defaults for headings, paragraphs, lists, and the page body.
Use `*` on purpose, not by habit.

### Two traps

- **Trap 1:** Trying to override `:root` with `html` on the same element.
  `html` loses on specificity.
- **Trap 2:** Expecting `*` to style `::before` or `::after`.
  Pseudo-elements are not elements. Target them by name.

---

## 2.2 `CSS.01.14` — Link and action states

### The simple idea

Links and buttons have several states:

- `:link` — an unvisited link
- `:visited` — a visited link
- `:hover` — the pointer is over it
- `:active` — it is being pressed or activated
- `:focus` — it has keyboard focus
- `:focus-visible` — focus should show a visible indicator
- `:focus-within` — the element or something inside it has focus

`:any-link` is a shortcut covering both `:link` and `:visited`.

### Why the order matters: LVHA

For link styles, the usual order is:

**L**ink → **V**isited → **H**over → **A**ctive

```css
a:link { color: #0645ad; }
a:visited { color: #551a8b; }
a:hover { color: #0b5cad; }
a:active { color: #b00020; }
```

All of these have the same specificity on the same element.
So source order decides which rule wins.

If `a:link` comes **after** `a:hover`, the later `a:link` rule can win over hover.
LVHA is not a special browser priority rule. It is ordinary cascade order.

Place `:focus-visible` where it makes sense too.
A focus ring is usually an `outline`, so it often does not conflict with link color.

### Why `:visited` is special

Browsers must protect browsing-history privacy.
So the browser may limit what `:visited` can do.

It may:

- never match `:visited` at all;
- limit which styles apply to visited links; or
- limit what scripts can read about visited links.

**Practical rule:** never rely on visited styling for meaning, and never expect script to read whether a link is visited.

### What these states can do together

States are not mutually exclusive.
A link can be `:visited`, `:hover`, and `:active` at the same time.

Also remember:

- `:hover` can apply to ancestors of the element being pointed at.
- `:active` can apply to ancestors too.
- `:focus` does not automatically spread to the parent.
- `:focus-within` does cover a parent container when a child gets focus.

### Hover on touch devices

A device that cannot hover will never match `:hover`.
Guard decorative hover styles:

```css
@media (hover: hover) {
  .card:hover {
    border-color: navy;
  }
}
```

Always provide focus or active feedback as well.

---

## 2.3 `CSS.01.15` — `:lang()` and `:dir()`

### The simple idea

- **`:lang()`** matches the element's language.
- **`:dir()`** matches the element's text direction.

These are different from attribute selectors:

- An attribute selector checks the attribute written on **that element**.
- `:lang()` and `:dir()` use the document's rules for inheritance and resolution.

### Language: `:lang(en)` vs `[lang="en"]`

HTML:

```html
<html lang="en">
  <body>
    <p>English text.</p>
    <p lang="en-US">American English text.</p>
    <blockquote lang="fr">
      <p>Texte en français.</p>
    </blockquote>
  </body>
</html>
```

CSS:

```css
p:lang(en) {
  font-style: normal;
}
```

`:lang(en)` matches:

- the first `<p>`, because it inherits English from `<html>`;
- the second `<p>`, because `en-US` is in the `en` language range;
- not the paragraph inside the French quote.

By contrast:

- `[lang="en"]` checks only an exact `lang` attribute on the element.
- `[lang|="en"]` checks an `en` or `en-...` attribute on the element, but still does not inherit.

Useful details:

- `:lang("")` matches content with no language tag.
- `:lang("*")` matches tagged languages, including `und`, but not untagged content.
- Wildcard ranges must be escaped or quoted, for example `:lang("*-CH")`.

### Direction: `:dir(rtl)` vs `[dir="rtl"]`

HTML:

```html
<div dir="rtl">
  <p>This paragraph has right-to-left direction.</p>
</div>
```

CSS:

```css
p:dir(rtl) {
  text-align: start;
}
```

`:dir(rtl)` matches the `<p>` because direction is inherited from its ancestor.

`[dir="rtl"]` would not match that `<p>`, because the `<p>` has no `dir` attribute of its own.

Also:

- `dir="auto"` resolves direction from the content.
  `:dir(rtl)` and `:dir(ltr)` follow that resolved result.
- CSS `direction: rtl` does **not** make `:dir(rtl)` match.
  Document direction comes from HTML/XML semantics, not CSS presentation.

### Why this helps

- No need to add a language class to every translated block.
- No need to repeat `dir` attributes or manual direction classes on every child.
- Language and direction stay tied to the real document meaning.

### Traps

- `[lang="en"]` misses `lang="en-US"` and inherited language.
- `[dir="rtl"]` misses inherited direction and `dir="auto"` results.
- CSS `direction` does not affect `:dir()`.
- `:lang(en)` does not set a language. It only matches existing document language.

---

## 3. What changed in the original 12 entries

IDs, names, and priorities stayed the same.
These wording fixes make the lines more accurate.

| ID | Before | Now | Why it matters |
|---|---|---|---|
| `CSS.01.01` | "a missing brace kills every rule after it" | "an unclosed block swallows following rules as nested content until closed or EOF" | A missing brace changes structure; EOF can still auto-close. |
| `CSS.01.02` | "equal-or-higher cascade weight" | "equal-or-higher specificity or stronger cascade priority" | Origin, layer, and importance can also win. |
| `CSS.01.05` | Only listed some operators and the `i` flag | Lists all seven operators, `0,1,0` weight, `i`/`s` flags, and `[attr=""]` | You can see the full toolset and the exact weight. |
| `CSS.01.07` | "`::before/::after` need `content`" and "decorative content read by screen readers" | "render when computed `content` is not `none`"; adds replaced-element suppression, limited property sets, and generated-text warning | The real test is computed `content`, not the presence of a declaration. |
| `CSS.01.08` | "a reset using `:is()`/plain selectors outranks components" | "can outrank"; explains `:where()` changes specificity only | `:where()` does not beat origin, layers, or source order. |
| `CSS.01.09` | Mentioned max specificity only | Adds complex selector lists and says `:not()` is **unforgiving** | One bad argument invalidates the whole selector. |
| `CSS.01.10` | Titled "Selector performance" | Titled "Selector maintainability" | CSS has no selector-cost model; performance notes belong in `PERF.05.02`. |
| `CSS.01.11` | "use `&` for modifiers" | `&` is `:is(parent)` at the parent's max specificity, not text concatenation; invalid nested rules are ignored alone | `&--open` is invalid; write `&.is-open`. |
| `CSS.01.12` | "`:is()` forgives, selector lists do not; test new syntax" | Guard with `@supports selector(<complex-selector>)`; only `:is()`/`:where()` forgive; `:not()`/`:has()` do not | Tells you exactly which contexts forgive and how to test support. |

Three entries were already accurate and kept their wording:

- `CSS.01.03` — Descendant vs child
- `CSS.01.04` — Sibling combinators
- `CSS.01.06` — Pseudo-classes

Every original ID, priority, and name stayed unchanged.

---

## 4. Memory lines

- **`:root` for tokens and defaults.** `*` is broad and has zero specificity, but author styles still beat user-agent defaults.
- **Links: LVHA order.** The order works because specificity is tied and source order decides.
- **Visited styling is limited by privacy.** Do not depend on it for meaning.
- **Language and direction use semantics.** Use `:lang()` and `:dir()` for inherited or resolved values, not exact attribute checks.

## 5. Where to find it in the skill

- All §1 condensed lines: `frontend-ui-craft/frontend-ui-craft/reference/03-css-core.md` lines 7–21
- New condensed lines: `frontend-ui-craft/frontend-ui-craft/reference/03-css-core.md` lines 19–21

## Sources

- Selectors Level 4 — §5.2, §7.1–7.2, §8.1–8.2, §9, §13, §15
- CSS Syntax Module Level 3 — §2, §8.1
- CSS Nesting Module Level 1 — §3–5
- CSS Pseudo-Elements Module Level 4 — §2–4
- CSS Conditional Rules Module Level 4 — §2
- CSS Cascading and Inheritance Level 5 — §2.1
- CSS 2.1 — §5.11.3
