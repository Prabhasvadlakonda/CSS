# Rubric — 12-criterion design scorecard (0–2 each, max 24)

Score each criterion 0 (absent), 1 (partial), or 2 (solid). Maximum 24.
**Pass at 20/24, with no zero in any criterion and item 7 = 2 (every relevant
content state evidenced, or marked not applicable).** Report the total and the
two weakest criteria.

| # | Criterion | 0 | 1 | 2 |
|---|---|---|---|---|
| 1 | **Direction** | no archetype, mixed styles | stated but inconsistently applied | one archetype drives type, color, space, motion |
| 2 | **Hierarchy** | everything equal weight | title clear, actions compete | squint test passes; one primary action per view |
| 3 | **Type** | default scale, 9 sizes, weak contrast | scale exists but steps are unused or line height is inconsistent | 5–7 scale steps, 3–4 used per screen, paired families, tuned tracking and measure |
| 4 | **Color** | raw hex, decorative palette | tokens exist, some misuse | semantic roles, accessible contrast, accent used for action only |
| 5 | **Space** | arbitrary margins | mostly on scale | consistent rhythm, density chosen and held |
| 6 | **States** | happy path only | some hover/disabled | all 7 interaction states on every interactive element |
| 7 | **Edge cases** | none | empty or error only | empty, loading, partial, error, offline, permission-denied, overlong, missing media, zero/many — as relevant |
| 8 | **Responsive** | breaks at 360 or 1920 | shrinks but does not adapt | true layout changes per breakpoint; no h-scroll |
| 9 | **Accessibility** | div buttons, no focus | labels and alt mostly | keyboard complete, contrast, semantics, announcements |
| 10 | **Copy** | lorem or generic | understandable but flat | specific, actionable, on-voice, no placeholders |
| 11 | **Motion** | none or everywhere | present but untuned | purposeful, category timing (micro 100–150 / UI 150–250 / reveal 300–500 / data 150–200 / ambient 2s+ pausable, off by default), reduced-motion honored |
| 12 | **Craft details** | misaligned, inconsistent radii | mostly consistent | optical alignment, consistent borders/radii/shadows, no orphans |

## Automatic fail conditions

- Any placeholder text or fake brand in a deliverable.
- `outline: none` with no visible replacement.
- Horizontal scroll at 360px.
- A form that cannot be completed by keyboard.
- Contrast below 4.5:1 for body text.
- Motion on everything, or motion that ignores `prefers-reduced-motion`.
- A relevant content state with no evidence (item 7 below 2).
- Console errors on load.

## Squint test

Blur the screenshot (or step back 2m). You should still identify: the page
title, the primary action, and the main content region. If not, hierarchy fails.
