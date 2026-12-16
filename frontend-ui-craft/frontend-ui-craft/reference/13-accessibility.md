# D13 · Accessibility — 6 sections · 50 concepts

> Owner of accessibility mechanics. Other domains reference these sections.
> IDs are stable; never renumber.

## §1 WCAG model, levels, legal — 9

- `A11Y.01.01` **WCAG structure** [P0] · Why: the shared standard. Apply: four principles (Perceivable, Operable, Understandable, Robust), guidelines, success criteria. Fails: treating a11y as a checklist with no model.
- `A11Y.01.02` **A/AA/AAA** [P0] · Why: sets the target. Apply: AA is the practical baseline; AAA only where required. Fails: claiming AAA while failing contrast.
- `A11Y.01.03` **Conformance** [P1] · Why: partial compliance is the norm and must be stated. Apply: document exceptions, scope, and remediation. Fails: "fully accessible" claims with known failures.
- `A11Y.01.04` **Legal landscape** [P1] · Why: accessibility is a requirement, not a nicety. Apply: know the applicable law, procurement questionnaires, VPAT requests. Fails: a public-sector contract blocked by an untested form.
- `A11Y.01.05` **POUR in practice** [P0] · Why: turns principles into tests. Apply: alt text, keyboard, labels, roles per principle. Fails: beautiful UI that cannot be operated without a mouse.
- `A11Y.01.06` **Assistive technology landscape** [P1] · Why: testing only with a mouse misses reality. Apply: screen readers (NVDA, VoiceOver), magnifiers, switch access, voice control. Fails: designing only for sighted keyboard users.
- `A11Y.01.07` **Disability models** [P2] · Why: shapes design decisions. Apply: the social model: interfaces disable, not people. Fails: blaming users for an unusable control.
- `A11Y.01.08` **Accessibility statement** [P2] · Why: transparency and contact path. Apply: scope, known issues, feedback route, review date. Fails: a statement that has not been updated in years.
- `A11Y.01.09` **Procurement and audits** [P2] · Why: enterprise buyers ask. Apply: maintain a current audit, issue tracker, and remediation plan. Fails: scrambling for a last-minute VPAT.

## §2 Semantics & screen-reader flow — 9

- `A11Y.02.01` **Native first** [P0] · Why: built-in semantics are free and correct. Apply: `button`, `a`, `input`, `select`, `table` before ARIA. Fails: a `div` reimplementing a button with three bugs.
- `A11Y.02.02` **Accessible name** [P0] · Why: every control must be announced. Apply: visible label, `aria-label` for icon-only, `aria-labelledby` for references. Fails: "button" announced five times.
- `A11Y.02.03` **Roles** [P1] · Why: override or clarify semantics. Apply: only when native is insufficient; never conflict with behavior. Fails: `role="button"` on a div with no keyboard handler.
- `A11Y.02.04` **Landmarks and headings** [P0] · Why: the primary navigation structure. Apply: header/nav/main/footer, one h1, logical levels. Fails: a screen reader user unable to jump to content.
- `A11Y.02.05` **Alt text decisions** [P0] · Why: the image's purpose, not its content. Apply: functional, informative, decorative (`alt=""`), complex (long description). Fails: "chart" with no data summary.
- `A11Y.02.06` **ARIA states** [P0] · Why: communicates dynamic UI. Apply: `aria-expanded`, `aria-selected`, `aria-checked`, `aria-current`, `aria-busy`. Fails: a tab panel that never announces selection.
- `A11Y.02.07` **Live regions** [P1] · Why: async changes must be announced. Apply: `aria-live="polite"` for status, `assertive` sparingly, `role="status"`/`alert`. Fails: a silent "saved" confirmation.
- `A11Y.02.08` **Hidden content** [P1] · Why: visually hidden vs removed. Apply: `.sr-only` clip for screen-reader-only, `hidden`/`display:none` to remove. Fails: content hidden from everyone including AT.
- `A11Y.02.09` **Reading order** [P1] · Why: DOM order is the SR order. Apply: DOM matches visual order, avoid CSS reordering that changes meaning. Fails: visual columns read in the wrong sequence.

## §3 Keyboard & focus management — 9

- `A11Y.03.01` **Tab order** [P0] · Why: the primary navigation path. Apply: natural DOM order, no positive `tabindex`, logical sequence. Fails: `tabindex="1..9"` scrambling the page.
- `A11Y.03.02` **Focus visibility** [P0] · Why: sighted keyboard users need it. Apply: `:focus-visible` with a 3:1 contrast ring, never removed. Fails: invisible focus on a dark header.
- `A11Y.03.03` **Skip links** [P0] · Why: bypasses repeated navigation. Apply: first focusable element, visible on focus, targets `main`. Fails: 40 tab stops before content.
- `A11Y.03.04` **Modal focus trap** [P0] · Why: background must be inert. Apply: focus the first meaningful element, trap Tab, Escape closes, restore on close. Fails: tabbing into the page behind a dialog.
- `A11Y.03.05` **Focus restoration** [P1] · Why: users lose their place. Apply: remember the trigger, return focus after close or route change. Fails: focus jumping to `<body>` after closing a menu.
- `A11Y.03.06` **Roving tabindex** [P1] · Why: composite widgets need one tab stop. Apply: arrow keys move within (tabs, menus, grids), Tab exits. Fails: 30 tab stops inside one menu.
- `A11Y.03.07` **Escape and Enter** [P0] · Why: expected keyboard behavior. Apply: Escape closes overlays, Enter activates, Space for buttons and checkboxes. Fails: a custom select that cannot be closed by keyboard.
- `A11Y.03.08` **Focus on route change** [P0] · Why: SPAs do not reset focus. Apply: move focus to the new h1 or `main`, announce the page. Fails: focus staying on a link that no longer exists.
- `A11Y.03.09` **Pointer alternatives** [P1] · Why: drag and hover need keyboard equivalents. Apply: move up/down buttons, click-to-open menus, no hover-only actions. Fails: a kanban board that can only be drag-and-dropped.

## §4 Contrast, color independence, motion — 8

- `A11Y.04.01` **Contrast ratios** [P0] · Why: legibility for low vision. Apply: 4.5:1 normal text, 3:1 large text and UI components, 3:1 focus indicators. Fails: 2.9:1 placeholder text.
- `A11Y.04.02` **Large text threshold** [P1] · Why: the 3:1 exception is narrow. Apply: ≥24px normal or ≥18.66px bold. Fails: applying 3:1 to 16px text.
- `A11Y.04.03` **Non-text contrast** [P0] · Why: boundaries must be visible. Apply: inputs, borders, icons, toggle tracks at 3:1 against adjacent colors. Fails: a 1.2:1 input border on white.
- `A11Y.04.04` **Color independence** [P0] · Why: 8% of men cannot distinguish red/green. Apply: text, icon, or pattern in addition to color. Fails: red vs green status dots only.
- `A11Y.04.05` **Focus and hover distinction** [P1] · Why: states must differ beyond color. Apply: outline, offset, underline, or elevation. Fails: hover that only shifts lightness.
- `A11Y.04.06` **Motion sensitivity** [P0] · Why: vestibular disorders. Apply: honor `prefers-reduced-motion`, disable parallax and large zoom, keep instant changes. Fails: a full-screen transition on every route.
- `A11Y.04.07` **Flashing** [P1] · Why: seizure risk. Apply: no more than 3 flashes per second, no strobing. Fails: a flashing sale banner.
- `A11Y.04.08` **Dark mode contrast** [P1] · Why: inversion often breaks ratios. Apply: test both themes, avoid pure white on pure black, re-check disabled states. Fails: gray-on-gray dark mode labels.

## §5 Forms, errors, live regions — 8

- `A11Y.05.01` **Labels** [P0] · Why: the accessible name. Apply: visible `<label for>`, placeholder never as label. Fails: unlabeled search field.
- `A11Y.05.02` **Required and instructions** [P1] · Why: users need to know what is expected. Apply: mark required, put instructions before the field, not in a tooltip. Fails: "must be 8+ characters" appearing after failure.
- `A11Y.05.03` **Error identification** [P0] · Why: errors must be perceivable and specific. Apply: text next to the field, `aria-invalid`, `aria-describedby`. Fails: a red border with no explanation.
- `A11Y.05.04` **Error summary** [P1] · Why: long forms need an overview. Apply: a focusable summary with links to fields on submit. Fails: the first error off-screen.
- `A11Y.05.05` **Announcements** [P1] · Why: dynamic errors and saves. Apply: `role="alert"` for errors, `status` for success. Fails: a silent failure after submit.
- `A11Y.05.06` **Grouping** [P1] · Why: related controls need context. Apply: `fieldset`/`legend`, `role="group"` with a label. Fails: five radio buttons announced without a group.
- `A11Y.05.07` **Autocomplete** [P1] · Why: reduces cognitive and motor load. Apply: correct `autocomplete` tokens, no block on paste, allow password managers. Fails: paste disabled in a password field.
- `A11Y.05.08` **Time limits** [P2] · Why: users need enough time. Apply: extend or disable timeouts, warn before expiry. Fails: a form that resets after 2 minutes silently.

## §6 Audit tooling + manual testing — 7

- `A11Y.06.01` **Automated scans** [P1] · Why: catches ~30–40% of issues cheaply. Apply: axe/Lighthouse in CI, fail on serious violations. Fails: treating a green score as compliance.
- `A11Y.06.02` **Keyboard-only pass** [P0] · Why: the highest-value manual test. Apply: unplug the mouse, complete every core task. Fails: a date picker that only works with a pointer.
- `A11Y.06.03` **Screen-reader pass** [P0] · Why: verifies names, order, and announcements. Apply: NVDA+Firefox or VoiceOver+Safari, test one full flow. Fails: a dialog that never announces its title.
- `A11Y.06.04` **Zoom and reflow** [P1] · Why: low vision and small screens. Apply: 200% zoom, 320px reflow, no two-dimensional scrolling. Fails: clipped content at 200%.
- `A11Y.06.05` **Contrast tooling** [P1] · Why: manual math is error-prone. Apply: DevTools contrast checker, axe, design token checks. Fails: relying on eyeballing.
- `A11Y.06.06` **Assistive tech matrix** [P2] · Why: coverage without infinite testing. Apply: NVDA+Firefox, VoiceOver+Safari, keyboard-only, zoom. Fails: testing only in one browser.
- `A11Y.06.07` **Regression prevention** [P0] · Why: a11y decays with every feature. Apply: lint rules (jsx-a11y), CI scans, a11y cases in PR checklists. Fails: a new modal shipping without a focus trap.
