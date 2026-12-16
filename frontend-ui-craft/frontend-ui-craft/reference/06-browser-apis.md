# D06 · Browser APIs & runtime — 8 sections · 70 concepts

> Load sections on demand. IDs are stable; never renumber.

## §1 Events & propagation — 10

- `API.01.01` **Event flow** [P0] · Why: determines handler order. Apply: capture (window → target) then bubble (target → window). Fails: a click handled twice after also listening on the document.
- `API.01.02` **addEventListener options** [P0] · Why: capture, once, passive change behavior. Apply: `{ capture, once, passive: true }` for scroll/touch listeners. Fails: a passive listener that cannot `preventDefault`.
- `API.01.03` **preventDefault vs stopPropagation** [P0] · Why: they do different jobs. Apply: `preventDefault` stops the default action, `stopPropagation` stops the flow. Fails: a link that still navigates because only propagation stopped.
- `API.01.04` **Event delegation** [P0] · Why: one listener for many dynamic children. Apply: listen on a stable ancestor, match `closest()`, read `data-*`. Fails: a listener per row and memory growth on re-render.
- `API.01.05` **Custom events** [P1] · Why: decoupled component communication. Apply: `new CustomEvent('saved', { detail })`, `bubbles: true` when needed. Fails: a detail object mutated after dispatch.
- `API.01.06` **Keyboard events** [P0] · Why: accessibility and shortcuts. Apply: `event.key` not `keyCode`; ignore repeats for shortcuts; do not hijack typing in inputs. Fails: a global "s" shortcut firing while the user types.
- `API.01.07` **Pointer events** [P1] · Why: unifies mouse, touch, and pen. Apply: `pointerdown/move/up`, `pointerId`, `setPointerCapture` for drags. Fails: a drag that breaks when the cursor leaves the element.
- `API.01.08` **Focus events** [P1] · Why: form UX and accessibility. Apply: `focus`/`blur` do not bubble; use `focusin`/`focusout` for delegation. Fails: a delegated blur handler that never fires.
- `API.01.09` **Event listener leaks** [P0] · Why: detached DOM retained forever. Apply: remove on unmount, use `AbortController` signals, prefer framework cleanup. Fails: a growing heap after ten route changes.
- `API.01.10` **Synthetic vs native events** [P1] · Why: frameworks wrap events, and some properties vanish. Apply: use `nativeEvent` when you need the raw event; never dispatch untrusted events to bypass validation. Fails: `preventDefault` called on a passive native event.

## §2 DOM manipulation & render performance — 10

- `API.02.01` **createElement and textContent** [P0] · Why: safe node construction. Apply: build with `createElement` + `textContent`, never concatenate user strings into HTML. Fails: XSS via `innerHTML` with a name field.
- `API.02.02` **innerHTML risks** [P0] · Why: the most common injection point. Apply: use only for trusted, sanitized markup; prefer DOM APIs or a sanitizer. Fails: a comment field executing script.
- `API.02.03` **DocumentFragment** [P1] · Why: batch inserts and avoid repeated reflow. Apply: append to a fragment, then insert once. Fails: 500 inserts each triggering layout.
- `API.02.04` **Batch reads and writes** [P0] · Why: interleaving forces synchronous layout. Apply: read all measurements, then write all styles, ideally in rAF. Fails: a loop alternating `offsetHeight` and `style.height`.
- `API.02.05` **Class and style toggling** [P1] · Why: class changes are cheaper and themeable. Apply: toggle classes or `data-*`; set CSS custom properties for dynamic values. Fails: 40 inline style writes per frame.
- `API.02.06` **DOM size limits** [P0] · Why: style and layout cost scales with nodes. Apply: virtualize lists over ~200 visible rows; keep depth shallow. Fails: a 15,000-node page on a low-end phone.
- `API.02.07` **Template element** [P1] · Why: reusable markup cloned efficiently. Apply: `<template>` + `importNode`, clone per instance. Fails: rebuilding markup strings per row.
- `API.02.08` **Attribute reflection** [P2] · Why: custom elements and state attributes. Apply: reflect state as `aria-*`/`data-*` attributes so CSS and tests can read it. Fails: internal state invisible to assistive tech.
- `API.02.09` **MutationObserver for cleanup** [P2] · Why: detect removed nodes. Apply: observe removals to disconnect third-party widgets. Fails: an embedded chart rendering into a detached node.
- `API.02.10` **Measure before animate** [P1] · Why: avoids layout thrash and jumps. Apply: `getBoundingClientRect` once, then animate with transforms. Fails: FLIP animations that recompute layout every frame.

## §3 Fetch, streams, AbortController — 10

- `API.03.01` **fetch basics** [P0] · Why: the standard request API. Apply: `await fetch(url, init)`, check `response.ok` explicitly. Fails: treating a 404 as success because the promise resolved.
- `API.03.02` **Response parsing** [P0] · Why: the body can be read once. Apply: `json()`, `text()`, `blob()`, `arrayBuffer()`; clone if you need two reads. Fails: `body already used` after logging the response.
- `API.03.03` **Headers and credentials** [P0] · Why: auth and CORS behavior. Apply: `credentials: "include"`, explicit `Content-Type`, no forbidden headers. Fails: cookies missing on cross-origin calls.
- `API.03.04` **AbortController** [P0] · Why: cancellation and timeouts. Apply: one controller per request, `signal`, `abort()` on unmount or new input. Fails: stale results overwriting fresh ones.
- `API.03.05` **Timeouts** [P0] · Why: fetch has no default timeout. Apply: `AbortSignal.timeout(8000)` or a manual timer with cleanup. Fails: a spinner forever on a dead network.
- `API.03.06` **HTTP error handling** [P0] · Why: fetch rejects only on network failure. Apply: map non-2xx to typed errors with status and body. Fails: a 422 validation error rendered as a crash.
- `API.03.07` **Retries and backoff** [P1] · Why: resilience without hammering. Apply: retry idempotent GETs, exponential backoff + jitter, cap attempts. Fails: a retry storm during an outage.
- `API.03.08` **Streaming responses** [P1] · Why: progressive rendering and LLM output. Apply: `response.body.getReader()`, `TextDecoderStream`, handle partial lines. Fails: JSON parsing each chunk and failing on split tokens.
- `API.03.09` **File upload** [P1] · Why: forms need progress and cancellation. Apply: `FormData`, `XMLHttpRequest` or fetch + streams for progress, validate type and size client-side. Fails: a 2GB upload with no progress indicator.
- `API.03.10` **CORS failures** [P0] · Why: the error message is deliberately vague. Apply: inspect the Network tab, check preflight response headers, do not guess. Fails: hours spent editing client code when the server lacks `Access-Control-Allow-Origin`.

## §4 Storage: cookies, localStorage, IndexedDB — 9

- `API.04.01` **Storage comparison** [P0] · Why: choosing wrong costs security or capacity. Apply: cookies for session (server-readable), localStorage for small prefs, IndexedDB for data, Cache API for assets. Fails: a 5MB offline dataset in localStorage.
- `API.04.02` **localStorage semantics** [P0] · Why: synchronous, string-only, ~5MB. Apply: JSON encode, prefix keys, handle `QuotaExceededError`. Fails: blocked main thread from a huge synchronous read.
- `API.04.03` **Storage events** [P1] · Why: cross-tab synchronization. Apply: listen for `storage` to sync logout or theme changes. Fails: two tabs disagreeing on the signed-in user.
- `API.04.04` **sessionStorage** [P2] · Why: per-tab ephemeral state. Apply: draft form state, wizard position; cleared on tab close. Fails: expecting it to survive a new tab.
- `API.04.05` **IndexedDB model** [P1] · Why: large structured offline data. Apply: object stores, indexes, versioned migrations, transactions. Fails: schema changes without an upgrade path.
- `API.04.06` **IndexedDB performance** [P1] · Why: one transaction per write is slow. Apply: batch writes in one transaction, keep the main thread free. Fails: 10,000 individual puts freezing the UI.
- `API.04.07` **Cache API** [P1] · Why: offline assets and request caching. Apply: versioned cache names, delete old caches on activate. Fails: stale bundles served after deploy.
- `API.04.08` **Persistence and quotas** [P1] · Why: browsers evict under pressure. Apply: `navigator.storage.persist()`, `estimate()`, degrade gracefully. Fails: offline data silently cleared on a low-storage phone.
- `API.04.09` **Security of client storage** [P0] · Why: it is readable by any script on the origin. Apply: never store tokens or PII in localStorage; use HttpOnly cookies. Fails: one XSS exposing every session.

## §5 Observers: Intersection/Resize/Mutation — 8

- `API.05.01` **IntersectionObserver** [P0] · Why: cheap visibility detection. Apply: lazy images, infinite scroll sentinel, impression tracking, `rootMargin` for early trigger. Fails: scroll handlers computing `getBoundingClientRect` per frame.
- `API.05.02` **IO thresholds and root** [P1] · Why: controls when callbacks fire. Apply: `threshold: [0, 0.5, 1]`, root for scroll containers. Fails: an infinite-scroll trigger firing repeatedly.
- `API.05.03` **ResizeObserver** [P0] · Why: layout changes without window resize. Apply: observe containers for chart resizing, guard against loops. Fails: a callback that resizes the observed element recursively.
- `API.05.04` **RO loop errors** [P1] · Why: browsers throw "loop completed with undelivered notifications". Apply: defer size-dependent writes, compare before writing. Fails: console spam and dropped frames.
- `API.05.05` **MutationObserver** [P2] · Why: react to third-party DOM changes. Apply: observe `childList`/`attributes`, disconnect on cleanup. Fails: observing your own mutations and looping.
- `API.05.06` **PerformanceObserver** [P1] · Why: field metrics without polling. Apply: observe `largest-contentful-paint`, `layout-shift`, `event` timing, `longtask`. Fails: measuring only in dev and missing real-user regressions.
- `API.05.07` **Observer cleanup** [P0] · Why: leaks and stale callbacks. Apply: `disconnect()` on unmount, keep references. Fails: callbacks firing on removed components.
- `API.05.08` **Observer performance** [P1] · Why: callbacks run on the main thread. Apply: keep work small, batch state updates, avoid layout in the callback. Fails: a resize observer doing heavy chart recomputation per frame.

## §6 Workers & off-main-thread work — 8

- `API.06.01` **Worker types** [P1] · Why: different isolation and capabilities. Apply: dedicated, shared, service worker; service workers intercept network. Fails: using a service worker for heavy compute.
- `API.06.02` **postMessage** [P0] · Why: the only channel to a worker. Apply: structured-clone data, define a message schema with `type`. Fails: untyped messages silently ignored.
- `API.06.03` **Transferables** [P1] · Why: avoids copying large buffers. Apply: transfer `ArrayBuffer`, note the source becomes detached. Fails: reusing a buffer after transfer and reading zeros.
- `API.06.04` **Worker module syntax** [P1] · Why: bundler compatibility. Apply: `new Worker(new URL('./w.js', import.meta.url), { type: 'module' })`. Fails: a worker 404 in production due to path assumptions.
- `API.06.05` **Offloading heavy work** [P0] · Why: keeps input responsive. Apply: parsing, crypto, image processing, large sorts in a worker. Fails: a 700ms CSV parse blocking typing.
- `API.06.06` **Comlink and RPC** [P2] · Why: ergonomic worker APIs. Apply: proxy functions, keep payloads cloneable, handle errors. Fails: proxying DOM nodes across the boundary.
- `API.06.07` **Worker pools** [P1] · Why: bounded parallelism. Apply: pool size = hardwareConcurrency − 1, queue tasks, terminate on idle. Fails: 20 workers thrashing a 4-core laptop.
- `API.06.08` **Service worker lifecycle** [P0] · Why: update behavior confuses users. Apply: `install` precache, `activate` clean old caches, `skipWaiting` only with a reload prompt. Fails: users stuck on a months-old bundle.

## §7 History, navigation, URL, clipboard, drag — 8

- `API.07.01` **History API** [P0] · Why: client routing without reloads. Apply: `pushState`, `replaceState`, listen to `popstate`. Fails: back button leaving the app.
- `API.07.02` **Scroll restoration** [P0] · Why: back should return to the prior position. Apply: `history.scrollRestoration = "manual"`, save and restore per entry. Fails: back always jumping to the top.
- `API.07.03` **URL and searchParams** [P0] · Why: shareable, restorable state. Apply: filters, tabs, pagination in the URL; parse with `URLSearchParams`. Fails: a filtered view that cannot be shared.
- `API.07.04` **Navigation API** [P2] · Why: unified interception where supported. Apply: `navigation.addEventListener('navigate')`, feature-detect. Fails: relying on it without a router fallback.
- `API.07.05` **Clipboard API** [P1] · Why: copy actions and paste handling. Apply: `navigator.clipboard.writeText` in a user gesture, fallback for denied permission. Fails: a copy button that silently fails on HTTP.
- `API.07.06` **Drag and drop** [P2] · Why: file uploads and reordering. Apply: `dragover` must `preventDefault`; `dataTransfer` for payloads; provide keyboard alternative. Fails: a drop zone that ignores files.
- `API.07.07` **File System Access** [P2] · Why: open/save local files in web apps. Apply: `showOpenFilePicker`, permission persistence, handle denial. Fails: a save that only downloads a copy.
- `API.07.08` **Fullscreen and screen wake lock** [P2] · Why: media and kiosk experiences. Apply: request on a user gesture, handle rejection, release on exit. Fails: a wake lock never released, draining the battery.

## §8 Permissions, notifications, device APIs — 7

- `API.08.01` **Permissions model** [P0] · Why: prompts must be contextual. Apply: request on user intent, explain first, handle denial gracefully. Fails: a permission prompt on first load and a permanent block.
- `API.08.02` **Notification API** [P1] · Why: re-engagement and alerts. Apply: permission check, `showNotification`, service worker for background. Fails: notifications ignored because the permission was requested cold.
- `API.08.03` **Geolocation** [P1] · Why: location features need consent and fallback. Apply: `getCurrentPosition` with timeout, manual entry fallback, never block the app. Fails: a blank screen when location is denied.
- `API.08.04` **MediaDevices** [P2] · Why: camera and mic for calls and capture. Apply: `getUserMedia` with constraints, stop tracks on exit, show recording state. Fails: the camera light staying on after closing the modal.
- `API.08.05` **Device orientation and motion** [P2] · Why: mobile-specific interactions. Apply: feature-detect, iOS permission request, respect reduced motion. Fails: parallax that never works on iOS.
- `API.08.06` **Battery and network info** [P2] · Why: adapt quality to conditions. Apply: `navigator.connection.effectiveType`, `saveData`; degrade images and autoplay. Fails: a 4K video autoplaying on a metered connection.
- `API.08.07` **Capability detection** [P0] · Why: UA sniffing is unreliable. Apply: `CSS.supports`, `"x" in navigator`, `@supports`, test actual APIs. Fails: an iPad reported as desktop Safari with no touch handling.
