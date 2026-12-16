# CSS.01.05 · Attribute selectors

> Section: §1 Syntax, selectors, combinators · Priority: P2
> Condensed version in main index: `03-css-core.md:38`
> This file: full easy-read article for CSS.01.05 only

## 1. The simple idea

A tag can carry name/value pairs:

```html
<input type="checkbox" data-state="open" disabled>
```

- Names: `type`, `data-state`, `disabled`
- Values: `checkbox`, `open`

An attribute selector uses `[ ]` to check this text.
You often do not need to add a new class. The information is already on the tag.

## 2. The seven checks

| Selector | Simple meaning | Example |
|---|---|---|
| `[attr]` | Has it? Any value is OK. | `[disabled]` |
| `[attr="v"]` | Full value is exactly `v`. | `[type="checkbox"]` |
| `[attr~="v"]` | `v` is one word in a list. | `[class~="card"]` |
| `[attr\|="v"]` | Value is `v`, or `v-...` | `[lang\|="en"]` |
| `[attr^="v"]` | Starts with `v`. | `[href^="https://"]` |
| `[attr$="v"]` | Ends with `v`. | `[href$=".pdf"]` |
| `[attr*="v"]` | Contains `v` anywhere. | `[href*="example"]` |

Two examples in normal words:

- `class="card big"` → `[class~="card"]` matches. It finds the **word** `card`.
- `lang="en-US"` → `[lang|="en"]` matches. Next letter after `en` is `-`. Good.
- `lang="english"` → `[lang|="en"]` does **not** match. Next letter is `l`, not `-`.

## 3. Quotes rule — learn one habit

```css
[type=checkbox]            /* OK: simple word, quotes optional */
[href^="https://"]         /* Quotes needed: special characters */
[data-label="hello world"] /* Quotes needed: space inside */
```

**Safest habit: always put quotes around the value.**
If quotes are missing where they are needed, the selector can be invalid.
Then the whole rule can be dropped silently (same danger as `CSS.01.01`).

## 4. Capital letters: `i` and `s`

Many values care about capital and lower-case letters:

```css
[data-state="open"]   /* does NOT match data-state="Open" */
```

Small note: a few HTML values ignore case by HTML rule. Example: `type`.
But do not guess for `class`, `id`, `data-*`, and `aria-*`. They care.

Two flags fix this:

```css
[href$=".pdf" i]        /* i = ignore case. .pdf = .PDF too */
[data-state="open" s]   /* s = sensitive. Must match exactly */
```

`i` works for ASCII letters only — simple `A-Z` / `a-z` letters.

## 5. Why this is useful — 3 jobs

**Job 1: State that already changes.**

```css
button[aria-expanded="true"] { }
[data-state="open"] { }
```

JS or HTML changes the attribute text. CSS matching changes with it.
No extra `.is-open` class is needed if the attribute is the true state.

**Job 2: One detail of an element type.**

```css
input[type="checkbox"] { }
```

Only checkbox inputs — not text inputs, not radio inputs.

**Job 3: Links by URL text.** No class needed on every link.

```css
a[href^="#"]         /* jump links inside the page */
a[href^="https://"]  /* links starting with https:// */
a[href$=".pdf"]      /* PDF file links */
```

## 6. Traps

**Trap 1 — Exact means the whole string.**

```html
<div class="card big"></div>
```

- `[class="card"]` → no match. Full text is `card big`.
- `[class~="card"]` → match. `card` is one word in the list.
- `.card` → match. Same idea, shorter.

**Trap 2 — Dynamic value moves the match.**
JS changes `aria-expanded` from `"true"` to `"false"`.
Now `[aria-expanded="true"]` stops matching. This is correct behavior.
If both states need styles, write both rules.

**Trap 3 — Case.** `report.PDF` does not end with text `.pdf` — unless you add `i`.

**Trap 4 — Missing quotes** with special characters can kill the whole rule. Always quote.

## 7. Weight bonus (recap of `CSS.01.02`)

Each `[ ]` counts as **one class-level point**: `(0,1,0)`.

```css
[id="main"]            /* finds the same element as #main … */
                       /* … but weight (0,1,0), not (1,0,0) */
input[type="checkbox"] /* type (0,0,1) + attr (0,1,0) = (0,1,1) */
```

Same target, much easier to override later. This is the cheap way to target an ID.

## 8. Fast test — copy this

```html
<a href="#top">top</a>
<a href="https://ex.com/f.pdf">file</a>
<a href="report.PDF">report</a>
```

In DevTools Console:

```js
document.querySelectorAll('a[href^="#"]').length      // 1
document.querySelectorAll('a[href$=".pdf"]').length   // 1 (only lower-case .pdf)
document.querySelectorAll('a[href$=".pdf" i]').length // 2 (i ignores case)
```

Dynamic bonus: give a button `aria-expanded="false"`, check `'button[aria-expanded="true"]'` → `0`.
Then run `button.setAttribute("aria-expanded", "true")` and check again → `1`.
One attribute change moved the match. That is the whole concept in action.

## Memory line

> **`[ ]` checks tag text. Has / exact / word / start / end / contains. Quote always. `i` ignores capital letters.**

## Sources

- MDN — *Attribute selectors*
- Selectors Level 4 §6
