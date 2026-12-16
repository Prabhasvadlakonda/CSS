# D12 · Performance — 7 sections · 60 concepts

> Load sections on demand. IDs are stable; never renumber.

## §1 Core Web Vitals & measurement — 10

- `PERF.01.01` **LCP** [P0] · Why: perceived load speed. Apply: target < 2.5s at p75, identify the element, optimize its image/text path. Fails: a lazy hero image at 4s.
- `PERF.01.02` **CLS** [P0] · Why: layout jumps feel broken. Apply: target < 0.1, dimensions on media, reserve ad and font space. Fails: a banner injected above content after load.
- `PERF.01.03` **INP** [P0] · Why: responsiveness to input. Apply: target < 200ms, break long tasks, defer non-critical work. Fails: a filter that freezes for 800ms.
- `PERF.01.04` **TTFB** [P1] · Why: gates everything after it. Apply: edge caching, faster server, streaming. Fails: a 1s TTFB making client tuning invisible.
- `PERF.01.05` **Field vs lab** [P0] · Why: lab is synthetic; field is real users. Apply: RUM at p75 with device and network segmentation. Fails: a perfect Lighthouse score and angry mobile users.
- `PERF.01.06` **Percentiles** [P0] · Why: averages hide pain. Apply: p75 for Core Web Vitals, p95 for latency budgets. Fails: a 2.5s average with a 9s p95.
- `PERF.01.07` **PerformanceObserver** [P1] · Why: capture real metrics cheaply. Apply: LCP, layout-shift, event, longtask entries, send in batches. Fails: a custom timer that misses the actual paint.
- `PERF.01.08` **Synthetic monitoring** [P1] · Why: catch regressions before users. Apply: Lighthouse CI per PR with budgets. Fails: a 300KB dependency merged unnoticed.
- `PERF.01.09` **Budgets** [P0] · Why: performance is a constraint, not a cleanup. Apply: JS ≤ 200KB gzipped initial, LCP image ≤ 200KB, fonts ≤ 2 files. Fails: an unbounded bundle that grows 10% per sprint.
- `PERF.01.10` **Attribution** [P1] · Why: you must know what to fix. Apply: LCP element, long task source, layout shift nodes. Fails: optimizing images when the cause was a render-blocking script.

## §2 Loading strategy & critical path — 9

- `PERF.02.01` **Critical path** [P0] · Why: everything before first paint. Apply: inline critical CSS, defer JS, preload LCP asset. Fails: three render-blocking stylesheets.
- `PERF.02.02` **Font strategy** [P1] · Why: fonts block text and cause shift. Apply: preload one critical face, `font-display: swap`, `size-adjust` fallback. Fails: invisible text for 2s.
- `PERF.02.03` **Preload discipline** [P1] · Why: hints compete for bandwidth. Apply: preload only the LCP image and critical font. Fails: preloading 8 assets and delaying all of them.
- `PERF.02.04` **Code splitting strategy** [P0] · Why: ship only what the route needs. Apply: route-level splits, heavy widgets on interaction, shared vendor chunk. Fails: one bundle containing the editor and the marketing page.
- `PERF.02.05` **Lazy loading** [P0] · Why: defers offscreen cost. Apply: `loading="lazy"` below the fold, dynamic import for modals. Fails: a lazy LCP image.
- `PERF.02.06` **Priority hints** [P1] · Why: tells the browser what matters. Apply: `fetchpriority="high"` on the hero, `low` on below-fold images. Fails: the hero competing with 20 thumbnails.
- `PERF.02.07` **Third-party scripts** [P0] · Why: the most common regression source. Apply: async/defer, load after interaction, self-host where possible, audit quarterly. Fails: four tag managers each blocking 300ms.
- `PERF.02.08` **Service worker caching** [P1] · Why: instant repeat visits. Apply: precache the shell, runtime cache for images, versioned updates. Fails: a stale shell with missing chunks.
- `PERF.02.09` **Streaming and progressive HTML** [P1] · Why: first paint before all data. Apply: flush the head and shell, stream slow regions. Fails: a blank page until the slowest query resolves.

## §3 JS performance & bundle budgets — 9

- `PERF.03.01` **Bundle size** [P0] · Why: parse and execute cost grows on mobile. Apply: measure gzipped initial JS, set a budget, review every addition. Fails: a 600KB initial bundle.
- `PERF.03.02` **Tree shaking** [P0] · Why: dead code is still shipped by default. Apply: ESM, named imports, `sideEffects: false`. Fails: importing a whole icon set.
- `PERF.03.03` **Dependency weight** [P1] · Why: a small feature can pull a large library. Apply: check bundlephobia, prefer native APIs, lazy-load heavy libs. Fails: moment.js plus three locales for one date.
- `PERF.03.04` **Duplicates** [P1] · Why: two copies of React or lodash. Apply: dedupe, align versions, check the bundle analyzer. Fails: 2 copies of the same UI kit.
- `PERF.03.05` **Long tasks** [P0] · Why: main-thread blocking hurts INP. Apply: split work, yield, move heavy compute to workers. Fails: a 700ms render on filter change.
- `PERF.03.06` **Hydration cost** [P1] · Why: SSR still pays client CPU. Apply: fewer client components, islands, defer hydration. Fails: a 1.2s hydration on a mid-range phone.
- `PERF.03.07` **Memoization** [P1] · Why: avoids wasted renders and computation. Apply: memo only measured hot paths, stable props. Fails: memo everywhere adding overhead and bugs.
- `PERF.03.08` **Virtualization** [P0] · Why: DOM nodes dominate. Apply: windowing for >200 rows, overscan, memoized rows. Fails: 5,000 DOM rows and a frozen scroll.
- `PERF.03.09` **Polyfill cost** [P2] · Why: legacy support taxes everyone. Apply: modern baseline, conditional loading, drop IE-era polyfills. Fails: 80KB of polyfills for 0.1% of users.

## §4 Images, video, fonts — 9

- `PERF.04.01` **Format choice** [P0] · Why: AVIF/WebP cut bytes 30–70%. Apply: AVIF with WebP and JPEG fallbacks via `picture`. Fails: a 1.5MB JPEG hero.
- `PERF.04.02` **Responsive images** [P0] · Why: right size per device. Apply: `srcset` with width descriptors and accurate `sizes`. Fails: a 2000px image on a 360px screen.
- `PERF.04.03` **Image dimensions** [P0] · Why: prevents CLS. Apply: width/height attributes or `aspect-ratio`, never both mismatched. Fails: a 0.25 layout shift on every card.
- `PERF.04.04` **Image compression** [P1] · Why: quality per byte. Apply: modern encoder, quality ~70–80, strip metadata, serve at 1x/2x. Fails: a 400KB avatar.
- `PERF.04.05` **Video strategy** [P1] · Why: massive bytes. Apply: poster + click to play, `preload="metadata"`, HLS for long content, muted loops under 2MB. Fails: a 20MB autoplay background video.
- `PERF.04.06` **Font subsetting** [P1] · Why: most pages use a fraction of a font. Apply: unicode-range subsets, variable font where useful, limit weights. Fails: a 300KB CJK font for six characters.
- `PERF.04.07` **Font loading behavior** [P0] · Why: FOIT and FOUT. Apply: `swap` with metric-compatible fallback, preload the critical face. Fails: text invisible for 3s on 3G.
- `PERF.04.08` **Lazy media** [P1] · Why: offscreen media should not load. Apply: native lazy, IntersectionObserver for video, placeholder LQIP. Fails: 40 images loading at once.
- `PERF.04.09` **CDN image transforms** [P2] · Why: resize at the edge. Apply: URL-based width/format params, cache keys per variant. Fails: 12 variants of the same image cached separately with no strategy.

## §5 CSS performance & rendering cost — 8

- `PERF.05.01` **CSS size** [P1] · Why: parse and match cost. Apply: purge unused, split critical, avoid enormous frameworks. Fails: 500KB of utility CSS for one page.
- `PERF.05.02` **Selector cost** [P2] · Why: mostly negligible, but deep descendants on huge DOMs add up. Apply: flat classes, avoid universal selectors in hot paths. Fails: `* * *` rules on 10,000 nodes.
- `PERF.05.03` **Layout-triggering properties** [P0] · Why: width/height/top force layout. Apply: animate transform/opacity; use grid/flex for structural change. Fails: an accordion animating height at 20fps.
- `PERF.05.04` **Paint area** [P1] · Why: large repaints drop frames. Apply: avoid full-screen blurs, promote only what moves. Fails: a fixed blurred header repainting on scroll.
- `PERF.05.05` **Composite layers** [P1] · Why: GPU memory is finite. Apply: `will-change` briefly, remove after, avoid blanket translateZ. Fails: 50 layers causing memory pressure on mobile.
- `PERF.05.06` **Containment** [P1] · Why: isolates expensive subtrees. Apply: `contain: layout paint`, `content-visibility: auto`. Fails: a long feed re-laying out entirely on scroll.
- `PERF.05.07` **Font rendering cost** [P2] · Why: webfonts can delay text and shift. Apply: subset, preload, `font-display`, metric overrides. Fails: a late font swap shifting the whole page.
- `PERF.05.08` **Critical CSS** [P0] · Why: first paint needs only what is visible. Apply: inline above-the-fold rules, load the rest async. Fails: a 200ms blank screen on every cold load.

## §6 Caching & network strategy — 8

- `PERF.06.01` **Immutable assets** [P0] · Why: hashed files never change. Apply: `Cache-Control: public, max-age=31536000, immutable`. Fails: re-downloading the same JS on every visit.
- `PERF.06.02` **HTML caching** [P0] · Why: must stay fresh but fast. Apply: short TTL or `no-cache` with ETag, edge revalidation. Fails: users stuck on old HTML referencing dead chunks.
- `PERF.06.03` **API caching** [P1] · Why: cuts server load and latency. Apply: per-resource TTL, ETag, `stale-while-revalidate`. Fails: every page load refetching a static catalog.
- `PERF.06.04` **CDN strategy** [P0] · Why: distance dominates latency. Apply: edge caching for static and cacheable HTML, origin shield. Fails: every request crossing an ocean.
- `PERF.06.05` **Compression** [P0] · Why: text shrinks 70–90%. Apply: Brotli at the edge, gzip fallback, no double compression. Fails: uncompressed JSON.
- `PERF.06.06` **HTTP/2+** [P1] · Why: multiplexing changes bundling advice. Apply: fewer origins, no domain sharding, reasonable request counts. Fails: 100 requests still saturating a single connection.
- `PERF.06.07` **Prefetch and preconnect** [P1] · Why: hides RTT for likely next actions. Apply: prefetch next route, preconnect critical origins. Fails: preconnecting to 10 third parties.
- `PERF.06.08` **Cache busting** [P0] · Why: users must get new code. Apply: content hashes, purge HTML, version service workers. Fails: "we deployed but users see the old app".

## §7 Runtime: memory, long tasks, profiling — 7

- `PERF.07.01` **Profiling workflow** [P0] · Why: optimize by evidence. Apply: record a trace, find the longest task, fix the top cause, re-measure. Fails: micro-optimizing a function that is 2% of the time.
- `PERF.07.02` **Memory leaks** [P0] · Why: tabs slow down over time. Apply: remove listeners/observers, null large caches, use heap snapshots. Fails: a SPA that doubles memory after 20 navigations.
- `PERF.07.03` **Detached DOM** [P1] · Why: removed nodes retained by JS. Apply: clear references, avoid storing nodes in long-lived maps. Fails: a table that never releases old rows.
- `PERF.07.04` **Timers and intervals** [P1] · Why: leaked timers keep work running. Apply: clear on unmount, pause when hidden. Fails: 30 intervals running in a background tab.
- `PERF.07.05` **Event listener growth** [P1] · Why: duplicate handlers multiply work. Apply: one delegated listener, remove on cleanup. Fails: a scroll handler added on every render.
- `PERF.07.06` **Garbage collection pauses** [P2] · Why: allocation spikes jank. Apply: reuse objects in hot loops, avoid huge temporary arrays. Fails: a 200ms GC pause during animation.
- `PERF.07.07` **Device segmentation** [P1] · Why: an iPhone 15 is not the p75 device. Apply: test on mid-range Android and throttled CPU/network. Fails: shipping a desktop-only performance profile.
