# D18 · Interaction design & motion — 6 sections · 55 concepts

> Owner of motion mechanics. Other domains reference these sections.
> IDs are stable; never renumber.

## §1 Interaction states & feedback — 10

- `IXD.01.01` **The seven interaction states** [P0] · Why: missing states are the clearest sign of unfinished UI. Apply: default, hover, focus-visible, active, disabled, loading, error; empty/partial/offline are content states. Fails: a button that looks identical when disabled.
- `IXD.01.02` **Hover** [P1] · Why: signals interactivity on pointer devices. Apply: subtle background or border change, 100–150ms. Fails: hover-only actions with no touch equivalent.
- `IXD.01.03` **Focus-visible** [P0] · Why: keyboard users must see where they are. Apply: a distinct ring, not the same as hover. Fails: focus removed for aesthetics.
- `IXD.01.04` **Active/pressed** [P1] · Why: confirms the click registered. Apply: inset shadow or scale 0.98, immediate. Fails: no feedback until the network responds.
- `IXD.01.05` **Disabled** [P1] · Why: should explain why. Apply: reduced contrast plus a tooltip or helper text explaining the prerequisite. Fails: a disabled button with no reason.
- `IXD.01.06` **Loading** [P0] · Why: silence reads as broken. Apply: spinner or progress within 100ms, skeleton for known layouts, optimistic where safe. Fails: a frozen button after submit.
- `IXD.01.07` **Error feedback** [P0] · Why: users must recover. Apply: inline message, field association, retry action, preserved input. Fails: a toast that disappears before it is read.
- `IXD.01.08` **Success feedback** [P1] · Why: confirms the outcome. Apply: inline confirmation, undo for destructive, no confetti for routine saves. Fails: a silent save.
- `IXD.01.09` **Empty states** [P0] · Why: first-run experience. Apply: explain what goes here, why it matters, one action. Fails: a blank table.
- `IXD.01.10` **Feedback timing** [P0] · Why: perception of speed. Apply: <100ms instant, 100ms–1s spinner, >1s progress with context, >10s background with notification. Fails: a 3-second spinner with no label.

## §2 Micro-interactions & affordances — 9

- `IXD.02.01` **Affordance** [P0] · Why: signals what is interactive. Apply: shape, elevation, underline, cursor, color. Fails: flat text that is actually a link.
- `IXD.02.02` **Signifiers** [P1] · Why: explicit cues where affordance is ambiguous. Apply: chevrons, drag handles, "Edit" labels, placeholder examples. Fails: a card that opens on click with no cue.
- `IXD.02.03` **Micro-interaction anatomy** [P1] · Why: trigger, rule, feedback, loop/mode. Apply: one clear trigger, immediate feedback, reversible. Fails: an animation with no state change.
- `IXD.02.04` **Toggle and switch** [P1] · Why: immediate effect needs clarity. Apply: optimistic with rollback, label the state, disable during save. Fails: a switch that silently fails.
- `IXD.02.05` **Copy feedback** [P2] · Why: confirmation for invisible actions. Apply: icon swap plus "Copied" for 2s, `aria-live`. Fails: a copy button with no confirmation.
- `IXD.02.06` **Drag affordance** [P2] · Why: discoverability. Apply: grip handle, cursor change, drop target highlight, keyboard alternative. Fails: rows that can be dragged but do not look draggable.
- `IXD.02.07` **Hover intent** [P1] · Why: prevents accidental menus. Apply: 100–300ms opening delay (a timer, not a transition), forgiving exit path. Fails: a mega-menu that closes when crossing a gap.
- `IXD.02.08` **Progress and completion** [P1] · Why: motivation and trust. Apply: real progress for long tasks, steps for multi-step flows, no fake bars. Fails: a progress bar stuck at 90%.
- `IXD.02.09` **Delight budget** [P2] · Why: delight decays into noise. Apply: one moment per flow, never on critical paths or repeats. Fails: an animation on every save.

## §3 Motion principles & easing — 11

- `IXD.03.01` **Purpose of motion** [P0] · Why: motion explains change, not decoration. Apply: show causality, continuity, and hierarchy. Fails: animation because it looks cool.
- `IXD.03.02` **Duration** [P0] · Why: too slow feels broken, too fast is invisible. Apply: 100–150ms micro, 150–250ms UI, 300–500ms entrances. Fails: a 600ms hover.
- `IXD.03.03` **Easing families** [P0] · Why: natural motion accelerates and decelerates. Apply: ease-out for entering, ease-in for exiting, ease-in-out for movement. Fails: linear for everything.
- `IXD.03.04` **Custom curves** [P1] · Why: brand feel. Apply: define 2–3 cubic-beziers in tokens, reuse. Fails: a different curve per component.
- `IXD.03.05` **Distance and duration** [P1] · Why: longer travel needs more time. Apply: scale duration with distance, cap at 500ms. Fails: a full-screen slide in 150ms.
- `IXD.03.06` **Origin and continuity** [P0] · Why: elements should appear from where they were triggered. Apply: transform-origin at the trigger, shared-element transitions. Fails: a menu appearing from the screen center.
- `IXD.03.07` **Choreography** [P1] · Why: sequence communicates hierarchy. Apply: container first, then content, 30–60ms stagger. Fails: everything popping at once.
- `IXD.03.08` **Follow-through** [P2] · Why: physicality. Apply: slight overshoot on drag release, spring for playful brands only. Fails: bounce on enterprise data.
- `IXD.03.09` **Interruptibility** [P1] · Why: users change their minds mid-animation. Apply: CSS transitions that reverse from current value; no blocking JS chains. Fails: a drawer that must finish opening before closing.
- `IXD.03.10` **Reduced motion** [P0] · Why: accessibility. Apply: remove transforms and parallax, keep opacity and instant state; loading indicators keep a slow opacity pulse with a text label. Fails: a spinning loader ignoring the setting.
- `IXD.03.11` **Performance** [P0] · Why: jank destroys trust. Apply: transform/opacity only, 60fps on mid-range devices, no layout animation. Fails: height animations dropping frames.

## §4 Transitions & page choreography — 9

- `IXD.04.01` **Page transitions** [P1] · Why: orientation during navigation. Apply: subtle fade/slide 300–500ms (page-reveal category), keep the shell static. Fails: a full-screen wipe on every click.
- `IXD.04.02` **Shared element transitions** [P2] · Why: continuity between list and detail. Apply: same ID, view transitions or FLIP, one element only. Fails: a card morphing into a page with layout jumps.
- `IXD.04.03` **Modal enter/exit** [P0] · Why: explains layering. Apply: backdrop fade, panel scale 0.96→1 in 150–250ms, exit faster, focus handled. Fails: a modal that teleports.
- `IXD.04.04` **Drawer and sheet** [P1] · Why: spatial metaphor. Apply: slide from the edge, drag to dismiss, backdrop tap. Fails: a drawer from the wrong side for the context.
- `IXD.04.05` **Accordion** [P1] · Why: progressive disclosure. Apply: height animation via grid rows or measured max-height, chevron rotation. Fails: content jumping because height was guessed.
- `IXD.04.06` **List add/remove** [P1] · Why: maintains context. Apply: FLIP or layout animation, focus moves to a sensible neighbor. Fails: a deleted row leaving focus nowhere.
- `IXD.04.07` **Toast lifecycle** [P1] · Why: transient feedback. Apply: enter 200ms, dwell 4–6s, pause on hover, exit 150ms, max 3 stacked. Fails: toasts covering the primary action.
- `IXD.04.08` **Skeleton to content** [P0] · Why: smooth perceived load. Apply: same dimensions, crossfade 150ms, no layout shift. Fails: a skeleton of the wrong height.
- `IXD.04.09` **Scroll-linked effects** [P2] · Why: narrative and depth. Apply: `scroll-timeline` or rAF, throttle, disable for reduced motion. Fails: parallax that janks and causes motion sickness.

## §5 Gestures, touch, hover intent — 8

- `IXD.05.01` **Touch targets** [P0] · Why: accuracy. Apply: 44×44 design target, 24×24 WCAG AA floor, 8px separation, full row where possible. Fails: 24px icon buttons.
- `IXD.05.02` **Thumb zones** [P1] · Why: reachability. Apply: primary actions at the bottom on mobile, destructive away from edges. Fails: a top-right save button.
- `IXD.05.03` **Swipe** [P1] · Why: fast list actions. Apply: reveal actions with a threshold, never the only path, undo. Fails: swipe-to-delete that triggers on scroll.
- `IXD.05.04` **Long press** [P2] · Why: secondary actions. Apply: 500ms hold threshold with visual progress, haptic where available, alternative path. Fails: a hidden feature only discoverable by holding.
- `IXD.05.05` **Pinch and zoom** [P2] · Why: maps, images, canvas. Apply: handle gestures without hijacking page zoom, provide controls. Fails: blocking browser zoom.
- `IXD.05.06` **Drag threshold** [P1] · Why: distinguishes click from drag. Apply: 4–8px before initiating, cancel on release below threshold. Fails: a click that becomes a drag.
- `IXD.05.07` **Hover on touch** [P0] · Why: hover is unavailable. Apply: tap reveals actions or navigates; never hover-only content. Fails: edit buttons only visible on hover.
- `IXD.05.08` **Pointer and keyboard parity** [P0] · Why: every pointer interaction needs an alternative. Apply: keyboard reorder, focusable drag handles, menu alternatives. Fails: a kanban board unusable without a mouse.

## §6 Motion specs & prototypes — 8

- `IXD.06.01` **Motion tokens** [P1] · Why: consistency and handoff. Apply: duration, easing, distance named in tokens. Fails: ad-hoc values in every component.
- `IXD.06.02` **Spec format** [P1] · Why: engineers need exact values. Apply: property, from/to, duration, easing, delay, trigger. Fails: "make it smooth".
- `IXD.06.03` **Prototype motion** [P1] · Why: timing is hard to judge statically. Apply: interactive prototype at real speed, on a real device. Fails: approving motion from a video.
- `IXD.06.04` **Motion QA** [P1] · Why: implementation drifts. Apply: compare frame-by-frame, check reduced motion, check interruption. Fails: a 300ms spec shipped as 600ms.
- `IXD.06.05` **Motion and state** [P0] · Why: animation must reflect actual state. Apply: animate on state change only, never loop for meaning. Fails: a pulsing dot implying activity when idle.
- `IXD.06.06` **Motion accessibility review** [P0] · Why: vestibular safety. Apply: test with reduced motion, no more than 3 flashes, no auto-playing parallax. Fails: a zoom transition that triggers nausea.
- `IXD.06.07` **Device testing** [P1] · Why: desktop GPUs hide jank. Apply: test on a mid-range Android, throttled CPU. Fails: a smooth prototype and a janky build.
- `IXD.06.08` **Motion documentation** [P2] · Why: reuse and consistency. Apply: a motion page with examples, tokens, and do/don't. Fails: every team inventing its own timing.
