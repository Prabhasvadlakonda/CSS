# D22 · Specialized & emerging — 6 sections · 50 concepts

> Load sections on demand. IDs are stable; never renumber.

## §1 PWA & offline-first — 9

- `EMG.01.01` **PWA criteria** [P1] · Why: installability and reliability. Apply: HTTPS, manifest, service worker, icons, start URL. Fails: an "install" prompt that never appears.
- `EMG.01.02` **Manifest quality** [P1] · Why: installed apps must feel native. Apply: name, short name, theme color, maskable icon, display standalone. Fails: a white splash screen with a stretched icon.
- `EMG.01.03` **Offline shell** [P0] · Why: the app should open without network. Apply: precache the shell, show cached content, clear offline indicator. Fails: a browser error page when offline.
- `EMG.01.04` **Caching strategy** [P0] · Why: freshness vs availability. Apply: cache-first for hashed assets, network-first for HTML, stale-while-revalidate for APIs. Fails: stale data shown as current.
- `EMG.01.05` **Update UX** [P1] · Why: users get stuck on old versions. Apply: detect a new SW, show "Update available", reload on confirm. Fails: silent version drift for weeks.
- `EMG.01.06` **Background sync** [P2] · Why: queued writes. Apply: Background Sync API where supported, fallback to retry on reconnect. Fails: a form submitted offline that vanishes.
- `EMG.01.07` **Push notifications** [P2] · Why: re-engagement. Apply: permission after context, useful content, easy opt-out. Fails: a prompt on first load and permanent denial.
- `EMG.01.08` **Install prompts** [P2] · Why: timing determines acceptance. Apply: after demonstrated value, `beforeinstallprompt` deferred, don't nag. Fails: a banner on every visit.
- `EMG.01.09` **PWA limits** [P1] · Why: not every app should be one. Apply: check background execution, file access, and platform support. Fails: promising native behavior the web cannot deliver.

## §2 Mobile & cross-platform — 9

- `EMG.02.01` **Responsive web vs native app** [P1] · Why: different capabilities and costs. Apply: web for reach, native for device APIs and performance. Fails: a web app pretending to be native.
- `EMG.02.02` **React Native** [P1] · Why: shared code with native rendering. Apply: JS thread discipline, native modules for gaps, test on both platforms. Fails: a 60fps requirement on the JS-driven thread.
- `EMG.02.03` **Capacitor/Cordova** [P2] · Why: wrap an existing web app. Apply: plugin audit, keyboard and safe-area handling, store requirements. Fails: a web layout under a native keyboard.
- `EMG.02.04` **Safe areas and notches** [P1] · Why: content hidden by hardware. Apply: `env(safe-area-inset-*)`, `viewport-fit=cover`. Fails: a bottom bar under the home indicator.
- `EMG.02.05` **Mobile keyboards** [P0] · Why: they cover half the screen. Apply: `inputmode`, scroll into view on focus, fixed footers adjusted. Fails: a submit button hidden behind the keyboard.
- `EMG.02.06` **Touch vs pointer** [P0] · Why: no hover, imprecise targets. Apply: 44px design target (24px AA floor), tap alternatives, no hover-only menus. Fails: a tooltip that requires hovering.
- `EMG.02.07` **Platform conventions** [P1] · Why: users expect native patterns. Apply: back gestures, share sheets, navigation bars. Fails: an iOS app with Android navigation.
- `EMG.02.08` **Performance on mid-range devices** [P0] · Why: flagships hide problems. Apply: test on a 3-year-old Android, throttle CPU 4×. Fails: a smooth demo and a laggy field app.
- `EMG.02.09` **Offline and flaky networks** [P1] · Why: mobile networks drop. Apply: optimistic UI, retry, cached reads, clear status. Fails: a spinner that never resolves on a train.

## §3 3D, WebGL, canvas, immersive — 8

- `EMG.03.01` **Canvas vs DOM** [P1] · Why: different rendering models. Apply: canvas for thousands of primitives, DOM for accessible content. Fails: a canvas chart with no text alternative.
- `EMG.03.02` **WebGL/WebGPU basics** [P2] · Why: GPU rendering. Apply: shaders, buffers, draw calls, context loss handling. Fails: a blank canvas after a GPU reset.
- `EMG.03.03` **Three.js and scene graphs** [P2] · Why: productive 3D. Apply: scene, camera, renderer, loaders, dispose on unmount. Fails: leaked GPU memory after navigation.
- `EMG.03.04` **Performance budgets** [P0] · Why: 3D is expensive. Apply: draw call and triangle budgets, LOD, texture size limits, cap DPR. Fails: 8K textures on a mobile GPU.
- `EMG.03.05` **Accessibility alternatives** [P0] · Why: canvas is opaque to AT. Apply: textual summary, data table, keyboard controls, reduced motion. Fails: a 3D product viewer with no description.
- `EMG.03.06` **Progressive enhancement** [P1] · Why: not every device supports WebGL. Apply: feature-detect, static fallback image. Fails: a black rectangle on an old laptop.
- `EMG.03.07` **Interaction in 3D** [P2] · Why: picking and orbiting are non-trivial. Apply: raycasting, camera constraints, touch gestures. Fails: an orbit control that hijacks page scroll.
- `EMG.03.08` **Loading assets** [P1] · Why: 3D assets are large. Apply: compressed glTF, draco, progressive load, placeholder. Fails: a 30MB model before first paint.

## §4 Data visualization & dashboards — 9

- `EMG.04.01` **Chart choice** [P0] · Why: the wrong chart misleads. Apply: line for trend, bar for comparison, scatter for correlation, pie only for 2–3 parts. Fails: a pie with 12 slices.
- `EMG.04.02` **Axis integrity** [P0] · Why: truncated axes exaggerate. Apply: bar charts start at zero; line charts may truncate with a clear label. Fails: a 1% change looking like a cliff.
- `EMG.04.03` **Color in charts** [P1] · Why: series must be distinguishable. Apply: ordered palette, direct labels, patterns for print and colorblind users. Fails: red/green only.
- `EMG.04.04` **Dashboard hierarchy** [P0] · Why: dashboards must answer questions. Apply: one primary metric, supporting trends, then detail. Fails: 12 KPI cards with no decision.
- `EMG.04.05` **Time range and comparison** [P0] · Why: context makes numbers meaningful. Apply: explicit range picker, previous-period comparison, timezone label. Fails: "revenue up" with no baseline.
- `EMG.04.06` **Units and precision** [P1] · Why: trust. Apply: units in the axis and tooltip, sensible rounding, no false precision. Fails: "$1,234,567.89" for an estimate.
- `EMG.04.07` **Interaction** [P1] · Why: exploration. Apply: tooltips, hover highlight, drill-down, legend toggles, keyboard access. Fails: a static image of a chart.
- `EMG.04.08` **Empty and loading charts** [P0] · Why: real data is sparse or slow. Apply: axes skeleton, "no data for this range", partial warnings. Fails: a broken-looking blank box.
- `EMG.04.09` **Accessible data** [P0] · Why: charts are visual by nature. Apply: summary text, data table alternative, `aria-describedby`, patterns. Fails: numbers only available on hover.

## §5 AI-native UX: chat, agents, streaming, trust — 9

- `EMG.05.01` **Chat as an interface** [P1] · Why: flexible but not always best. Apply: chat for open-ended tasks, structured UI for known parameters. Fails: a settings page as a chat.
- `EMG.05.02` **Streaming output** [P0] · Why: perceived speed and interruption. Apply: token streaming, stop button, stable scroll, preserve final state. Fails: a 20-second blank wait.
- `EMG.05.03` **Prompt input design** [P0] · Why: users do not know what to ask. Apply: suggestions, examples, attachments, clear placeholder, Enter vs Shift+Enter. Fails: an empty box with no guidance.
- `EMG.05.04` **Attribution and sources** [P0] · Why: trust and verification. Apply: inline citations, links, "based on" context. Fails: confident output with no source.
- `EMG.05.05` **Uncertainty and errors** [P0] · Why: models hallucinate. Apply: confidence cues, "verify this", easy correction, no false authority. Fails: fabricated numbers presented as fact.
- `EMG.05.06` **Human control** [P0] · Why: autonomy needs consent. Apply: confirm before side effects, undo, dry-run, scoped permissions. Fails: an agent sending emails unreviewed.
- `EMG.05.07` **Streaming state and history** [P1] · Why: conversations are stateful. Apply: message list, retry, edit, branch, persist per user. Fails: a refresh losing the whole thread.
- `EMG.05.08` **Latency UX** [P1] · Why: generation is slow and variable. Apply: progress stages, partial results, background completion with notification. Fails: a frozen UI with no estimate.
- `EMG.05.09` **Trust and disclosure** [P1] · Why: users must know they talk to a model. Apply: clear labeling, privacy notice, data-use explanation. Fails: an AI persona pretending to be a human support agent.

## §6 Voice, AR, emerging input — 6

- `EMG.06.01` **Voice interaction model** [P2] · Why: no visual affordances. Apply: wake, listen, confirm, fallback; show what was heard. Fails: silent failure when the transcript is wrong.
- `EMG.06.02` **Voice accessibility** [P1] · Why: hands-free contexts. Apply: alternatives for quiet environments, text fallback. Fails: a voice-only flow on a train.
- `EMG.06.03` **AR basics** [P2] · Why: spatial context. Apply: WebXR or native, permission for camera, anchoring, exit path. Fails: a camera view with no way back.
- `EMG.06.04` **Gesture and spatial input** [P2] · Why: emerging devices. Apply: discoverable gestures, visible feedback, standard fallbacks. Fails: a hidden gesture as the only control.
- `EMG.06.05` **Multimodal input** [P2] · Why: users mix voice, text, and touch. Apply: allow switching mid-task, keep state across modes. Fails: starting over when switching from voice to text.
- `EMG.06.06` **Emerging tech evaluation** [P1] · Why: novelty is not value. Apply: ask what problem it solves, who can use it, what it costs to fail. Fails: shipping AR because it is fashionable.
