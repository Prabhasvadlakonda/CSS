# D01 · Web platform basics — 8 sections · 60 concepts

> Load sections on demand. IDs are stable; never renumber.

## §1 Request lifecycle & DNS — 8

- `WEB.01.01` **URL anatomy** [P0] · Why: every fetch, route, and cache key derives from it. Apply: scheme, host, port, path, query, fragment; fragment never reaches the server. Fails: hash-based routing mistaken for server routes.
- `WEB.01.02` **DNS resolution order** [P1] · Why: first-request latency is often DNS. Apply: browser cache → OS → resolver → root/TLD/authoritative; use `dns-prefetch` for third parties. Fails: new origin per asset adds a lookup each time.
- `WEB.01.03` **TCP + TLS handshake** [P1] · Why: each new connection costs 1–3 round trips. Apply: reuse connections, enable TLS 1.3, use `preconnect` for critical origins. Fails: 6 fresh origins on mobile add ~1s before bytes flow.
- `WEB.01.04` **Request/response cycle** [P0] · Why: the unit of all debugging. Apply: read status, headers, timing in DevTools before touching code. Fails: guessing at a symptom without checking the actual response.
- `WEB.01.05` **Keep-alive and connection reuse** [P1] · Why: avoids repeated handshakes. Apply: HTTP/1.1 keep-alive default, HTTP/2 multiplexing per origin. Fails: connection churn from per-request agents or missing keep-alive upstream.
- `WEB.01.06` **Redirects** [P0] · Why: each hop is a full round trip and can drop POST bodies. Apply: 301 permanent, 302/307 temporary, 308 permanent + preserve method; one hop maximum. Fails: http→https→www→trailing-slash chain costing 3 RTTs.
- `WEB.01.07` **Resource hints** [P2] · Why: lets the browser start work early. Apply: `preconnect` for critical origins, `preload` for LCP asset, `prefetch` for next route, `dns-prefetch` last. Fails: preloading everything competes with the critical path.
- `WEB.01.08` **TTFB** [P1] · Why: it gates every byte after it. Apply: measure server + edge; cache HTML at the edge; stream the shell. Fails: 800ms TTFB makes any client optimization invisible.

## §2 HTTP semantics, methods, status codes — 9

- `WEB.02.01` **Methods and idempotency** [P0] · Why: retries depend on it. Apply: GET/HEAD/PUT/DELETE idempotent, POST not; never retry POST without an idempotency key. Fails: double-submitted order on network retry.
- `WEB.02.02` **Safe vs unsafe methods** [P1] · Why: prefetchers and crawlers assume safety. Apply: GET must not mutate; put mutations behind POST/PUT/PATCH/DELETE. Fails: link prefetch deletes a record.
- `WEB.02.03` **Status code families** [P0] · Why: clients branch on the class. Apply: 2xx success, 3xx redirect, 4xx caller fault, 5xx server fault. Fails: blanket `catch` reports a 409 as a crash.
- `WEB.02.04` **Common codes as contract** [P0] · Why: specific codes drive specific UI. Apply: 201 + Location, 204 no body, 304 not modified, 401 re-auth, 403 forbidden, 404 missing, 409 conflict, 422 validation, 429 retry-after, 503 maintenance. Fails: every failure becomes a generic toast.
- `WEB.02.05` **Content negotiation** [P2] · Why: one URL, many representations. Apply: honor `Accept`, return 406 when unsupported. Fails: JSON served for an `Accept: text/html` navigation.
- `WEB.02.06` **Conditional requests** [P1] · Why: saves bandwidth and keeps caches correct. Apply: `If-None-Match` with ETag, `If-Modified-Since`; answer 304 without body. Fails: full payload re-sent on every poll.
- `WEB.02.07` **Range requests** [P2] · Why: enables seeking and resumable downloads. Apply: `Range` + `206 Partial Content` + `Accept-Ranges`. Fails: video cannot scrub until fully downloaded.
- `WEB.02.08` **Idempotency keys** [P1] · Why: makes unsafe writes retry-safe. Apply: client-generated key per attempt, server stores result, replays return the same response. Fails: duplicate charge on user double-click plus retry.
- `WEB.02.09` **Error body contract** [P0] · Why: the UI can only show what the server explains. Apply: `{ code, message, field?, retryable? }`, stable machine code, human message. Fails: `"error": true` forces the client to invent copy.

## §3 Headers, cookies, caching primitives — 8

- `WEB.03.01` **Header categories** [P1] · Why: determines what you can control from the client. Apply: request, response, representation, connection; custom `X-`/vendor headers for app data. Fails: reading a forbidden header in fetch and concluding the API is broken.
- `WEB.03.02` **Cache-Control directives** [P0] · Why: the single biggest lever on repeat visits. Apply: `max-age`, `s-maxage`, `no-cache` (revalidate), `no-store` (never), `immutable`, `stale-while-revalidate`. Fails: `no-store` on hashed assets kills all caching.
- `WEB.03.03` **Validators** [P1] · Why: enables 304s and safe revalidation. Apply: strong ETag for exact bytes, weak for semantic equivalence; pair `Last-Modified`. Fails: changing content with a stable ETag serves stale UI.
- `WEB.03.04` **Vary** [P1] · Why: prevents one variant poisoning the cache. Apply: `Vary: Accept-Encoding, Accept-Language`; avoid `Vary: *` on CDN content. Fails: mobile HTML cached and served to desktop.
- `WEB.03.05` **Cookie attributes** [P0] · Why: session security and scope. Apply: `Secure; HttpOnly; SameSite=Lax` by default, `Strict` for sensitive, `Path=/`, minimal `Domain`. Fails: `HttpOnly` absent, token readable by any XSS.
- `WEB.03.06` **Cookie limits** [P1] · Why: silent truncation breaks auth. Apply: ≤4KB per cookie, ~50 per domain, send only what the server needs. Fails: large JWT split across cookies and reassembled incorrectly.
- `WEB.03.07` **JS-visible vs server-only state** [P1] · Why: theft surface. Apply: secrets in HttpOnly cookies, cosmetic prefs in localStorage, auth state never in localStorage. Fails: refresh token in localStorage exfiltrated by one injected script.
- `WEB.03.08` **CDN cache keys** [P1] · Why: hit rate is the cost and latency lever. Apply: normalize query order, strip tracking params, key on path + meaningful params + device class. Fails: `?utm_source=` fragments the cache into near-zero hits.

## §4 Rendering pipeline: DOM → CSSOM → layout → paint → composite — 9

- `WEB.04.01` **Parse HTML → DOM** [P1] · Why: blocking scripts halt this. Apply: defer non-critical JS, keep parser-blocking scripts minimal. Fails: a sync script in `<head>` delays first paint by its full download.
- `WEB.04.02` **CSSOM construction** [P0] · Why: render-blocking by definition. Apply: inline critical CSS, defer the rest, keep selectors shallow. Fails: 400KB of CSS before any pixel.
- `WEB.04.03` **Render-blocking resources** [P0] · Why: the most common LCP cause. Apply: identify via DevTools coverage; inline critical, async the rest. Fails: three font CSS files and two JS bundles before hero paint.
- `WEB.04.04` **Layout/reflow** [P0] · Why: geometry work is expensive and synchronous. Apply: batch reads then writes; avoid interleaving `offsetHeight` with style changes. Fails: layout thrash in a loop drops frames on a mid-range phone.
- `WEB.04.05` **Paint** [P1] · Why: large painted areas cost time. Apply: limit paint area, promote only what animates, avoid huge box-shadows. Fails: full-viewport blurred gradient repainting on scroll.
- `WEB.04.06` **Compositing** [P1] · Why: GPU layers make transform/opacity cheap. Apply: animate transform/opacity; `will-change` sparingly and remove after. Fails: layer explosion from blanket `translateZ(0)` raises memory.
- `WEB.04.07` **Critical rendering path** [P0] · Why: defines time to first paint. Apply: HTML → critical CSS → first paint → defer everything else. Fails: app shell renders blank until a 300KB bundle parses.
- `WEB.04.08` **Layout thrashing** [P0] · Why: the most common self-inflicted jank. Apply: read all, then write all; use `requestAnimationFrame` for visual updates. Fails: scroll handler alternating `scrollTop` read and `style.top` write.
- `WEB.04.09` **Compositor-only properties** [P1] · Why: these skip layout and paint. Apply: `transform`, `opacity`, `filter` (with care); never animate `width`, `top`, `left`. Fails: animating `height` on an accordion janks on every frame.

## §5 DOM, BOM, and the window model — 7

- `WEB.05.01` **DOM is not the HTML source** [P1] · Why: the parser repairs and scripts mutate. Apply: inspect the live DOM, not View Source, when debugging. Fails: markup that exists in source is absent because a script removed it.
- `WEB.05.02` **Node types** [P2] · Why: traversal bugs come from assuming elements only. Apply: element (1), text (3), comment (8), document (9); filter with `children` vs `childNodes`. Fails: whitespace text node breaks `firstChild` logic.
- `WEB.05.03` **BOM surface** [P1] · Why: browser capabilities and environment live here. Apply: `navigator` (UA, language, clipboard), `location`, `history`, `screen`, `matchMedia`. Fails: UA sniffing where feature detection would be stable.
- `WEB.05.04` **Document lifecycle events** [P0] · Why: ordering determines what is safe to touch. Apply: `DOMContentLoaded` (DOM ready) before `load` (all resources); `readystatechange` for streaming. Fails: measuring layout before CSS applies.
- `WEB.05.05` **Live vs static collections** [P1] · Why: live collections mutate mid-loop. Apply: `querySelectorAll` is static, `getElementsBy*` is live; convert to array before iterating. Fails: infinite loop while removing items from a live HTMLCollection.
- `WEB.05.06` **DOM cost model** [P0] · Why: nodes cost memory and style work. Apply: virtualize long lists, reuse nodes, keep depth shallow. Fails: 10,000-row table freezes the tab on filter.
- `WEB.05.07` **Shadow DOM boundaries** [P2] · Why: encapsulation changes styling and events. Apply: styles do not cross; events retarget; use `::part` and custom properties as the API. Fails: global CSS silently fails to reach component internals.

## §6 Origins, same-origin policy, CORS — 8

- `WEB.06.01` **Origin tuple** [P0] · Why: the security boundary for the whole web. Apply: scheme + host + port; `https://a.com` ≠ `http://a.com` ≠ `https://a.com:8443`. Fails: assuming subdomains share an origin.
- `WEB.06.02` **SOP scope** [P0] · Why: explains most "blocked by CORS" confusion. Apply: blocks reading responses cross-origin, not sending; images/scripts/styles load, XHR/fetch reads do not. Fails: blaming the API for a browser-enforced read restriction.
- `WEB.06.03` **Simple vs preflight** [P0] · Why: preflight adds a round trip. Apply: simple = GET/HEAD/POST with safelisted headers; anything else triggers `OPTIONS`. Fails: custom `Authorization` header doubles latency on every call.
- `WEB.06.04` **Preflight caching** [P1] · Why: avoids repeating OPTIONS. Apply: `Access-Control-Max-Age` up to 86400 where policy allows. Fails: an OPTIONS before every request in a chatty UI.
- `WEB.06.05` **Credentials and wildcards** [P0] · Why: the most common CORS misconfiguration. Apply: with credentials, `Access-Control-Allow-Origin` must echo the exact origin, never `*`. Fails: cookies silently dropped on cross-origin fetch.
- `WEB.06.06` **Opaque origins** [P1] · Why: sandboxed iframes and `file://` behave differently. Apply: `sandbox` without `allow-same-origin` yields a null origin; serve local files over http. Fails: localStorage throws in a sandboxed frame.
- `WEB.06.07` **Cross-origin isolation** [P1] · Why: required for SharedArrayBuffer and high-resolution timers. Apply: `Cross-Origin-Opener-Policy: same-origin` + `Cross-Origin-Embedder-Policy: require-corp`. Fails: WASM threads fail with no obvious error.
- `WEB.06.08` **postMessage safety** [P0] · Why: cross-origin messaging is a common injection path. Apply: always specify `targetOrigin`, validate `event.origin` and `event.source`, never trust payload shape. Fails: `targetOrigin: "*"` leaks tokens to any embedded frame.

## §7 Modern delivery: CDN, compression, HTTP/2–3 — 6

- `WEB.07.01` **Edge caching** [P0] · Why: latency is distance. Apply: cache HTML at the edge with short TTL + revalidation; static assets immutable. Fails: every request round-trips to a single origin region.
- `WEB.07.02` **Compression** [P0] · Why: text shrinks 70–90%. Apply: Brotli for static text, gzip fallback, never compress images/video. Fails: uncompressed 400KB JSON on mobile.
- `WEB.07.03` **HTTP/2 multiplexing** [P1] · Why: removes the 6-connection limit per origin. Apply: one origin, no domain sharding, keep requests reasonable. Fails: legacy sharding now costs extra connections.
- `WEB.07.04` **HTTP/3 and QUIC** [P2] · Why: better on lossy mobile networks. Apply: enable at the CDN, keep HTTP/2 fallback. Fails: assuming it fixes server think time.
- `WEB.07.05` **Early hints (103)** [P2] · Why: starts preloads before the HTML arrives. Apply: send `Link: rel=preload` with 103 from the edge. Fails: preloading assets the page never uses.
- `WEB.07.06` **Service worker as network layer** [P1] · Why: enables offline and instant repeat loads. Apply: cache-first for hashed assets, network-first for HTML, explicit versioning. Fails: stale shell served forever because the SW never updates.

## §8 Encoding, charsets, internationalization — 5

- `WEB.08.01` **UTF-8 everywhere** [P0] · Why: mixed encodings corrupt text irreversibly. Apply: `<meta charset="utf-8">` first in head, UTF-8 on the server, UTF-8 in the database. Fails: mojibake in names and currency symbols.
- `WEB.08.02` **Charset declaration order** [P1] · Why: the parser must know before it decodes. Apply: charset within the first 1024 bytes; avoid BOM in HTML. Fails: late declaration re-parses with replacement characters.
- `WEB.08.03` **URL encoding** [P1] · Why: unencoded input breaks routing and enables injection. Apply: `encodeURIComponent` for query values, `URL`/`URLSearchParams` for construction. Fails: a slash in a search term changes the route.
- `WEB.08.04` **Text direction** [P1] · Why: RTL layouts are not mirrored LTR by accident. Apply: `dir="rtl"` on html, logical properties (`margin-inline-start`), test with Arabic/Hebrew. Fails: icons and spacing pinned to the wrong side.
- `WEB.08.05` **Language tags and Intl** [P1] · Why: formatting is locale-specific. Apply: `Intl.NumberFormat`, `DateTimeFormat`, `RelativeTimeFormat`, `PluralRules` with an explicit locale. Fails: hard-coded `MM/DD/YYYY` and `$` for every user.
