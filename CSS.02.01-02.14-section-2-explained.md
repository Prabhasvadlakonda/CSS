# §2 Cascade, specificity, inheritance, layers — explained

> Section: §2 · Priorities: P0–P2
> Condensed entries: `reference/03-css-core.md:30`–`:43`
> This file: the fourteen §2 concepts explained, plus a summary of what changed
> Companion only: not indexed, not loaded by the router, changes no counts

## 1. What this section is

Every CSS question is the same question:

> For this element and this property, which declaration wins — and why did the others lose?

The cascade answers it. Four mechanisms do the work:

| Mechanism | Job |
|---|---|
| **Cascade** | Sorts every competing declaration and keeps one |
| **Specificity** | Breaks ties inside the winning origin and layer |
| **Inheritance** | Supplies a value when the element has no declaration |
| **Layers** | Lets the author set order without touching selectors |

The result is one **cascaded value** per property per element. It becomes the *specified* value, then the *computed* value, then the *used* value. All of this happens before layout and paint, which is why a cascade mistake looks like "the whole page is wrong", not "one rule is wrong".

Vocabulary used below:

- **Declaration** — `color: red`.
- **Origin** — who wrote it: user agent, user, author.
- **Layer** — a named bucket inside an origin.
- **Context** — a shadow tree or the document.
- **Cascaded value** — the winner after sorting.

## 2. Why it matters

Cascade errors are global and silent. The same mistake appears under many names:

| What you see | What actually happened |
|---|---|
| "Dark mode is broken" | The theme token is in a layer; an unlayered `:root` wins |
| "My class does nothing" | The rule is in a later layer, or has lower specificity |
| "`!important` is ignored" | A competitor is in an earlier layer, or is inline-important |
| "It works on desktop only" | A layer declared inside `@media` changed the global order |
| "Why is this red?" | A directly targeted rule beat an inherited value |
| "The reset did not reset" | `revert` goes to the previous origin, not the previous layer |

The cost is not one bug. It is the loop: change a selector, reload, break something else, add `!important`, break a third thing.

Three of the skill's non-negotiables depend on this section:

- **Tokens, not magic numbers** — token overrides need a predictable layer.
- **Seven interaction states** — state rules are specificity-sensitive.
- **Accessibility** — user stylesheets and forced-colors rely on origin rules.

## 3. How the algorithm works

The sort, in order, and what each step can see:

| # | Step | Compares | Ignores |
|---|---|---|---|
| 1 | Origin + importance | transition, UA, user, author, animation | selectors, layers |
| 2 | Context | outer vs inner shadow tree | specificity |
| 3 | Element-attached | `style=""` vs rules, per importance | selectors |
| 4 | Layers | first-declared order; unlayered last | specificity |
| 5 | Specificity | A/B/C; `:is`/`:not`/`:has` max; `:where` zero | source order |
| 6 | Scope proximity | nearer scope root | origin |
| 7 | Order | later wins | — |

### 3.1 Origin and importance

Normal declarations, strongest first:

```
author  >  user  >  user agent
```

Important declarations, strongest first — the same list reversed:

```
user agent  >  user  >  author
```

Animations sit above normal author declarations. Transitions sit above everything, including `!important`.

### 3.2 Context

For the same element in two encapsulation contexts:

- normal declarations: **outer wins**;
- important declarations: **inner wins**.

That is why a component can provide defaults the page may override, and requirements the page may not.

### 3.3 Element-attached styles

`style=""` is a cascade step, not a specificity score. It has two bands:

- inline normal: above all selectors, below all author `!important`;
- inline `!important`: above all author `!important`.

### 3.4 Layers

- Order is fixed by the **first declaration** of each layer.
- Unlayered rules form an **implicit final layer**.
- Normal: latest layer wins.
- Important: earliest layer wins.
- Nested layers sort inside their parent; the parent's own rules are an implicit sub-layer after its children.
- Layers declared inside a conditional rule enter the order only when the condition is true.
- Layers are scoped to origin and context.

### 3.5 Specificity

- **A** = IDs, **B** = classes/attributes/pseudo-classes, **C** = types/pseudo-elements.
- `:is()`, `:not()`, `:has()` take the **heaviest argument**.
- `:where()` is **zero**, including its arguments.
- `:nth-child(An+B of S)` adds the pseudo-class **plus** `S`.
- Nesting scores like `:is()` on the parent list.
- Engines clamp each column (Chromium: 255).

### 3.6 Inheritance and defaulting

- Inherited property with no declaration: parent's **computed** value.
- Non-inherited property: **initial** value.
- Root element: **initial** value.
- A directly targeted declaration beats any inherited value, even an inherited `!important`.

| Keyword | Result |
|---|---|
| `initial` | the property's spec default |
| `inherit` | the parent's computed value |
| `unset` | inherit if inherited, initial if not |
| `revert` | previous **origin** |
| `revert-layer` | previous **layer** |

`all` applies a keyword to every property except `direction`, `unicode-bidi`, and custom properties.

## 4. The fourteen concepts

### 4.1 `CSS.02.01` · Cascade order (P0)

**What it is.** The sorting algorithm that picks one declaration.

**Why it matters.** Every "CSS is broken" report is a cascade question.

**How it works.** Origin+importance → context → inline → layer → specificity → proximity → order. Animations beat normal author rules; transitions beat everything. Each step is checked before the next, so a stronger layer beats a heavier selector.

**Example.**

```css
@layer base, components;
@layer base { .btn { color: gray } }
@layer components { .btn { color: navy } }
.btn { color: black }            /* unlayered: beats both layers */
.btn { color: red !important }   /* unlayered important: weakest important */
```

**Trap.** Reaching for `!important` before checking origin and layer.

**Memory line.** *Origin → context → inline → layer → specificity → proximity → order.*

### 4.2 `CSS.02.04` · `!important` (P1)

**What it is.** A flag that lifts a declaration above normal ones and reverses the layer order.

**Why it matters.** It breaks theming and makes later overrides harder.

**How it works.** Important declarations resolve earliest-layer-first; unlayered important is the weakest important author band. `!important` inside `@keyframes` is ignored. Transitions still beat it.

**Example.**

```css
@layer vendor, app;
@layer vendor { .widget { color: red !important } }
@layer app { .widget { color: blue !important } } /* loses: earlier wins */
```

**Trap.** Using it in components, then needing a stronger `!important` later.

**Memory line.** *Last resort, with a known position.*

### 4.3 `CSS.02.06` · `inherit` / `initial` / `unset` / `revert` (P1)

**What it is.** Explicit control over defaulting.

**Why it matters.** Resets are only predictable when the keyword is the right one.

**How it works.** `initial` = spec default; `inherit` = parent; `unset` = auto; `revert` = previous origin; `revert-layer` = previous layer. For important declarations, `revert-layer` moves toward the stronger, earlier layer. `all` applies a keyword to everything except `direction`, `unicode-bidi`, and custom properties.

**Example.**

```css
.button { all: unset }        /* erases UA styling — usually too much */
.button { all: revert }       /* returns to UA, keeps semantics */
```

**Trap.** `all: initial` stripping a button's native affordances; treating `revert` and `revert-layer` as interchangeable.

**Memory line.** *initial=spec, inherit=parent, unset=auto, revert=origin, revert-layer=layer.*

### 4.4 `CSS.02.07` · `@layer` (P0)

**What it is.** Named ordering buckets inside an origin.

**Why it matters.** It controls precedence without raising specificity.

**How it works.** First declaration fixes order; unlayered normal wins over layered normal; nested layers sort inside the parent; conditional layers can move the order; layers are scoped to origin and context.

**Example.**

```css
@layer reset, base, components, utilities;
@layer utilities { .mt-0 { margin-block-start: 0 } }
```

**Trap.** Utilities losing to an unlayered component rule, or a media-query layer reordering the sheet.

**Memory line.** *Declare early; order is fixed at first mention.*

### 4.5 `CSS.02.08` · Layer ordering (P1)

**What it is.** The direction rule for normal vs important.

**Why it matters.** It predicts whether a later layer helps or hurts.

**How it works.** Normal: latest layer wins. Important: earliest layer wins. Unlayered is the last layer, so it is strongest for normal and weakest for important.

**Example.**

```css
@layer a, b, c;
/* normal: c > b > a; unlayered beats all three */
/* important: a > b > c; unlayered is weakest */
```

**Trap.** "Later always wins." It only does for normal declarations.

**Memory line.** *Normal forward, important backward.*

### 4.6 `CSS.02.12` · Cascade and theming (P1)

**What it is.** Making a theme swap win predictably.

**Why it matters.** Dark mode is the most common cascade regression.

**How it works.** Put base and theme tokens in the **same layer**; select the theme with a more specific root selector (`:root[data-theme="dark"]`); let components consume roles. `color-scheme` plus `light-dark()` can drive values without a media query.

**Example.**

```css
@layer tokens {
  :root { --bg: white; --fg: black }
  :root[data-theme="dark"] { --bg: black; --fg: white }
}
```

**Trap.** Relying on "theme comes after base" instead of specificity; a layered theme losing to an unlayered `:root`.

**Memory line.** *Specificity plus same layer — not order.*

### 4.7 `CSS.02.02` · Specificity calculation (P0)

**What it is.** A three-column weight: IDs, classes, types.

**Why it matters.** It decides ties inside one origin and layer.

**Memory line.** *IDs > classes > types; inline is a step, not a score.*

### 4.8 `CSS.02.03` · Specificity wars (P0)

**What it is.** The escalation where every fix adds another selector layer.

**Why it matters.** Escalated CSS is unreadable and brittle.

**Memory line.** *Prefer structure over weight.*

### 4.9 `CSS.02.05` · Inheritance (P0)

**What it is.** The value a property gets when the element has no declaration.

**Why it matters.** Text properties flow for free; box properties do not.

**Memory line.** *Targeted beats inherited; computed values flow.*

### 4.10 `CSS.02.09` · Scoping with layers and `:where` (P1)

**What it is.** Keeping third-party CSS from leaking.

**Why it matters.** Vendor resets and widgets otherwise repaint your UI.

**Memory line.** *Layer the vendor; first layer for important.*

### 4.11 `CSS.02.10` · User-agent styles (P1)

**What it is.** Browser defaults, delivered as UA-origin rules.

**Why it matters.** They differ across browsers and are the baseline every reset edits.

**Memory line.** *UA normal loses; UA important wins.*

### 4.12 `CSS.02.11` · Presentational hints (P2)

**What it is.** HTML/SVG attributes translated into CSS declarations.

**Why it matters.** `width`, `height`, `align`, `fill`, and `bgcolor` can silently compete.

**Memory line.** *Hints are zero-weight author rules.*

### 4.13 `CSS.02.13` · Specificity of `:is` / `:where` (P2)

**What it is.** Functional pseudo-classes that carry other selectors.

**Why it matters.** Their weight is not obvious and changes which rule wins.

**Memory line.** *is/not/has take the max; where is zero; only is/where forgive.*

### 4.14 `CSS.02.14` · Debugging the cascade (P0)

**What it is.** Finding the winning declaration without guessing.

**Why it matters.** Guessing costs hours and creates regressions.

**Memory line.** *Absent = parser; struck = cascade; wrong = inheritance or alias.*

## 5. Debugging protocol

Use this order and stop at the first hit:

1. **Is the rule parsed?** Missing from the Styles pane means a selector or syntax error.
2. **Is it struck through?** Then compare origin, context, inline, layer, specificity.
3. **Is it present but the value is wrong?**
   - inherited value vs targeted declaration;
   - `var()` invalid at computed-value time;
   - registered property `initial-value`;
   - logical-property alias (`margin-left` vs `margin-inline-start`).
4. **Is the value right but the element wrong?** Check scope, `:has()`, and shadow boundaries.
5. **Reproduce in isolation.** Two competing rules in a blank document. Most surprises disappear once the third rule is removed.

## 6. Sources

Reference articles:

- web.dev, *Learn CSS* — "The cascade", "Specificity", "Inheritance".
- MDN — *Introduction to the CSS cascade*, *Specificity*, *Inheritance*, *@layer*, *revert*, *revert-layer*, *all*, *@property*, *light-dark()*, *:host*, *::part()*.
- CSS Cascade 5 §6.1 (sorting), §6.4.3 (layer ordering), §6.5 (hints), §7.3 (defaulting).
- Selectors 4 §15 (specificity), §16.1 (forgiving lists), §4.5 (`:has()`).

Browser checks (Chromium, isolated documents) confirmed:

- unlayered important is the weakest important author band;
- inline important beats author important, inline normal loses to it;
- normal outer / important inner context, including `::part` and `:host`;
- transitions beat `!important` while running;
- layer order fixed at first declaration, moved by conditional rules;
- `:is`/`:where` forgive, `:not`/`:has` do not; `:has()` cannot nest;
- specificity clamps at 255 in Chromium.

## 7. What changed in the reference lines

The fourteen one-line entries in `03-css-core.md` were rewritten. IDs, titles, priorities, order, and the count (14) did not change.

Tier A = a correctness fix. Tier B = a precision improvement.

| ID | Tier | What changed | Why it matters |
|---|---|---|---|
| `02.01` | A | Added the **context** (shadow DOM) step; inline style marked as two bands | Explains why a component's shadow styles behave differently |
| `02.02` | A | Inline normal vs inline `!important`; Chromium 255 clamp | The old line was false for inline `!important` |
| `02.03` | B | `:where()` also zeroes nested arguments | A "low specificity" helper can still lose |
| `02.04` | B | Unlayered `!important` named as the weakest important band | Explains why `!important` sometimes loses |
| `02.05` | A | Direct declaration beats an inherited `!important`; `@property` opt-out | The most common inheritance misunderstanding |
| `02.06` | A | `revert-layer` is importance-dependent; `all` exclusions | `revert` and `revert-layer` are not interchangeable |
| `02.07` | B | Order fixed at first declaration; nested and conditional layers | Explains "it changed at a breakpoint" |
| `02.08` | B | First layer is also the **highest** `!important` priority | Completes the reversal rule |
| `02.09` | A | `@import … layer()`; first-declared important-override layer | "Override in a higher layer" fails for vendor `!important` |
| `02.10` | A | Form controls instead of headings | The heading claim was not verifiable |
| `02.11` | B | `revert` rolls past hints; `revert-layer` does not | Explains attribute-vs-CSS surprises |
| `02.12` | A | Theme wins by specificity, not by order | The old mechanism was wrong |
| `02.13` | B | Only `:is()`/`:where()` forgive; `:has()` cannot nest | One invalid argument can delete a rule |
| `02.14` | A | What DevTools actually shows; parser and alias checks | The old description overclaimed the UI |

Example of one correction (`02.08`, rank reversal):

```text
before:  first-declared layer has the lowest normal priority
after:   first-declared layer has the lowest normal priority
         and the highest !important priority
```

Verification of the edit:

| Check | Result |
|---|---|
| §2 bullets in each `03-css-core.md` | 14 and 14 |
| IDs | `CSS.02.01`–`CSS.02.14`, in order |
| §2 body | reference `30`–`43`; working copy `57`–`70` |
| Two §2 blocks identical | Yes |
| Format check | 0 violations |
| Lines added or removed | 0 |
| Longest line | 400 chars (`02.07`) |

## 8. What this file does not change

- No new concept IDs; still 14.
- No edits to `reference/03-css-core.md`, `00-index.md`, `SKILL.md`, or `assets/p0-core.md`.
- Not added to the router or the index.
- Counts unchanged: §2 = 14; CSS core unchanged.
