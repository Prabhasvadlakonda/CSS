# D10 · State & data — 7 sections · 60 concepts

> Load sections on demand. IDs are stable; never renumber.

## §1 State taxonomy (local/shared/server/URL/form) — 10

- `DATA.01.01` **Four kinds of state** [P0] · Why: each has a different owner and lifetime. Apply: local UI, shared client, server cache, URL. Fails: URL filters stored in a global store.
- `DATA.01.02` **Local UI state** [P0] · Why: cheapest and most isolated. Apply: open/closed, hover, draft text, focused row. Fails: a dropdown state in Redux.
- `DATA.01.03` **Shared client state** [P1] · Why: multiple distant components need it. Apply: theme, session identity, selected workspace. Fails: prop-drilling session through 8 layers.
- `DATA.01.04` **Server state** [P0] · Why: it is a cache, not a source of truth. Apply: query keys, staleness, invalidation. Fails: copying API data into a store and never refreshing.
- `DATA.01.05` **URL state** [P0] · Why: shareable, bookmarkable, restorable. Apply: filters, sort, tab, page, search. Fails: "the report is on page 3 with status=open" impossible to send.
- `DATA.01.06` **Form state** [P1] · Why: high-frequency and transient. Apply: keep local to the form, submit once, reset on success. Fails: every keystroke in a global store.
- `DATA.01.07` **Derived state** [P0] · Why: duplication causes drift. Apply: compute from sources with memoization. Fails: storing both `items` and `count`.
- `DATA.01.08` **Persistent client state** [P1] · Why: survives reloads. Apply: localStorage for prefs, IndexedDB for drafts and offline data. Fails: theme resetting on every visit.
- `DATA.01.09` **Ephemeral vs durable** [P1] · Why: affects UX and storage. Apply: ephemeral for toasts and hover, durable for preferences and saved views. Fails: a dismissed onboarding banner returning forever.
- `DATA.01.10` **Ownership rule** [P0] · Why: prevents competing sources of truth. Apply: exactly one owner per piece of state; everything else derives. Fails: two components each fetching and storing the same list.

## §2 State libraries & patterns — 9

- `DATA.02.01` **When a library** [P0] · Why: most apps need less than they install. Apply: local state first, then URL, then a small store, then a query library. Fails: Redux for a 3-page marketing site.
- `DATA.02.02` **Store shape** [P1] · Why: flat stores are easier to update. Apply: normalize by ID, keep entities separate from view state. Fails: a deeply nested tree requiring six spreads per update.
- `DATA.02.03` **Actions and reducers** [P1] · Why: traceable transitions. Apply: named events, pure reducers, one state tree. Fails: dispatching raw setter calls that hide intent.
- `DATA.02.04` **Selectors** [P0] · Why: decouple components from shape. Apply: memoized selectors, one per derived concern. Fails: a selector returning a new array every render.
- `DATA.02.05` **Atomic state** [P1] · Why: minimal re-renders. Apply: Jotai/Zustand/Recoil atoms per concern, subscribe narrowly. Fails: one atom holding the whole app.
- `DATA.02.06` **Context as state** [P1] · Why: fine for low-frequency values. Apply: theme, auth, i18n; split and memoize. Fails: a context value object recreated every render.
- `DATA.02.07` **Immer and structural updates** [P2] · Why: readable immutable updates. Apply: draft mutations in a producer, freeze in dev. Fails: mutating outside the producer and losing updates.
- `DATA.02.08` **State machines** [P2] · Why: explicit legal transitions. Apply: checkout, upload, onboarding flows. Fails: boolean combinations representing impossible states.
- `DATA.02.09` **Migration off a store** [P1] · Why: libraries age. Apply: wrap access behind hooks, migrate module by module. Fails: a global rewrite halting product work.

## §3 Server state & cache invalidation — 10

- `DATA.03.01` **Cache keys** [P0] · Why: correctness and hit rate. Apply: include all inputs, stable serialization, prefix by resource. Fails: two filters sharing one cache entry.
- `DATA.03.02` **Staleness policy** [P0] · Why: not all data ages equally. Apply: `staleTime` per resource: balances 0, catalog 5m, user profile 30m. Fails: a 30-minute cache on an account balance.
- `DATA.03.03` **Invalidation** [P0] · Why: writes must be visible. Apply: invalidate affected prefixes, or write the new value into the cache. Fails: creating a record and not seeing it.
- `DATA.03.04` **Normalization** [P1] · Why: one entity, many views. Apply: store by ID, reference by ID, update once. Fails: a renamed user still showing the old name in a list.
- `DATA.03.05` **Pagination caching** [P1] · Why: page-based caches fragment. Apply: cursor keys, merge pages, keep order stable. Fails: page 2 showing items from the previous filter.
- `DATA.03.06` **Background sync** [P1] · Why: keeps views fresh without blocking. Apply: refetch on focus/reconnect, show a subtle updating indicator. Fails: a stale dashboard after the laptop wakes.
- `DATA.03.07` **Error caching** [P1] · Why: repeated failing requests hammer the API. Apply: short error TTL, manual retry, surface the error. Fails: an infinite retry loop on a 500.
- `DATA.03.08` **Prefetching** [P1] · Why: hides latency. Apply: prefetch on hover or route intent, cancel on leave. Fails: prefetching every row in a 500-row table.
- `DATA.03.09` **Cache and auth** [P0] · Why: cross-user data leaks are critical. Apply: clear caches on logout and user switch, key by user where needed. Fails: user B seeing user A's cached invoices.
- `DATA.03.10` **SSR cache handoff** [P2] · Why: avoids a refetch on hydration. Apply: serialize the dehydrated cache, hydrate the client store. Fails: a flash of loading after server-rendered content.

## §4 Optimistic updates & offline — 8

- `DATA.04.01` **Optimistic update** [P0] · Why: instant feedback on slow networks. Apply: apply the expected result, keep a rollback snapshot. Fails: a like button that stays on after a failed request.
- `DATA.04.02` **Rollback** [P0] · Why: failures must not corrupt the view. Apply: restore on error, show a clear message, keep the draft. Fails: a deleted row that reappears only after refresh.
- `DATA.04.03` **When not to be optimistic** [P0] · Why: some actions need confirmation. Apply: payments, deletes with side effects, legal acceptance. Fails: showing "paid" before the gateway approves.
- `DATA.04.04` **Pending queues** [P1] · Why: offline writes need ordering. Apply: a queue with ids, idempotent replay, visible sync status. Fails: duplicate comments after reconnect.
- `DATA.04.05` **Conflict handling** [P1] · Why: the server may have newer data. Apply: version/ETag checks, last-write-wins with a notice, or merge UI. Fails: silently overwriting a colleague's edit.
- `DATA.04.06` **Offline detection** [P0] · Why: the UI must tell the truth. Apply: `navigator.onLine` plus failed requests, banner, disable actions that cannot queue. Fails: a "saved" toast while offline.
- `DATA.04.07` **Draft persistence** [P1] · Why: losing work is unacceptable. Apply: local autosave with a timestamp, restore prompt. Fails: a page reload wiping a 30-minute form.
- `DATA.04.08` **Sync status UI** [P1] · Why: users need to trust the queue. Apply: per-item status (pending, synced, failed), retry button. Fails: a badge saying "offline" with no way to force sync.

## §5 URL as state & deep linking — 8

- `DATA.05.01` **Search params schema** [P0] · Why: the URL is a public API. Apply: parse, validate, default, and ignore unknown params. Fails: a malformed `page=abc` crashing the list.
- `DATA.05.02` **Serialization** [P0] · Why: arrays and objects need a convention. Apply: repeated keys, comma lists, or JSON with a documented format. Fails: `status=[object Object]`.
- `DATA.05.03` **Defaults and canonical URLs** [P1] · Why: avoids duplicate content and confusion. Apply: omit defaults, redirect to canonical form. Fails: `?page=1` and `/` treated as different views.
- `DATA.05.04` **Back/forward behavior** [P0] · Why: users expect history to work. Apply: `pushState` for navigation, `replaceState` for typing/filter tweaks. Fails: 12 history entries from typing a search.
- `DATA.05.05` **Deep-linkable modals** [P1] · Why: sharing a record's detail. Apply: route or param for open detail (`?panel=user&id=…`), close restores list. Fails: a shared link opening the list, not the record.
- `DATA.05.06` **State restoration** [P1] · Why: back should feel like back. Apply: restore scroll and filters from history state. Fails: returning to page 1 after viewing item 47.
- `DATA.05.07` **URL state and secrecy** [P0] · Why: URLs leak through logs, referrers, and screenshots. Apply: never put tokens, emails, or PII in the path or query. Fails: a reset token in the Referer header.
- `DATA.05.08` **Multi-tab consistency** [P2] · Why: tabs share storage but not memory. Apply: storage events to sync filters or logout. Fails: two tabs showing different login states.

## §6 Realtime: WebSocket/SSE/polling — 8

- `DATA.06.01` **Choosing a transport** [P0] · Why: cost and complexity differ. Apply: polling for low-frequency, SSE for server→client streams, WS for bidirectional. Fails: a WebSocket for a once-a-minute counter.
- `DATA.06.02` **Polling discipline** [P1] · Why: naive polling melts backends. Apply: interval by criticality, pause when hidden, backoff on error. Fails: 10 tabs polling every second.
- `DATA.06.03` **SSE** [P1] · Why: simple one-way streaming with reconnect. Apply: `EventSource`, named events, `Last-Event-ID` resume. Fails: SSE over HTTP/1.1 with the 6-connection cap.
- `DATA.06.04` **WebSocket lifecycle** [P1] · Why: connections drop silently. Apply: heartbeat, reconnect with backoff, resubscribe on open. Fails: a chat that stops updating after a laptop sleeps.
- `DATA.06.05` **Message schema** [P0] · Why: untrusted, evolving messages. Apply: versioned envelope `{ type, id, payload }`, validate, ignore unknown. Fails: a new server field crashing old clients.
- `DATA.06.06` **Ordering and dedupe** [P1] · Why: networks reorder and duplicate. Apply: sequence numbers, idempotent handlers, dedupe by message ID. Fails: a message rendered twice.
- `DATA.06.07` **Presence and typing** [P2] · Why: realtime UX signals. Apply: throttled heartbeats, debounce typing, expire stale presence. Fails: "typing…" stuck for 20 minutes.
- `DATA.06.08` **Realtime cache merge** [P0] · Why: pushes must update the query cache, not a parallel copy. Apply: write into the cache by key, or invalidate selectively. Fails: the list updates but the detail panel stays stale.

## §7 Data modeling & normalization — 7

- `DATA.07.01` **Entity vs view model** [P0] · Why: API shapes rarely match UI needs. Apply: map to a UI model at the boundary, keep the entity canonical; do not mirror the API into components. Fails: a component reading `attributes.profile.data.name`.
- `DATA.07.02` **Normalization by ID** [P1] · Why: avoids duplication and drift. Apply: `entities: { users: { [id]: user } }`, lists of IDs. Fails: the same user rendered from three copies.
- `DATA.07.03` **Denormalization for reads** [P1] · Why: UI speed vs write complexity. Apply: cache derived display fields, invalidate on writes. Fails: a table joining five stores per row.
- `DATA.07.04` **IDs** [P0] · Why: identity across optimistic and server states. Apply: client-generated UUIDs for optimistic items, reconcile on response. Fails: a new row remounting and losing focus after save.
- `DATA.07.05` **Dates and time zones** [P0] · Why: the most common data bug. Apply: store UTC ISO strings, render in the user's zone, label relative times. Fails: "tomorrow" at 00:30 showing the wrong day.
- `DATA.07.06` **Money** [P0] · Why: floats lose cents. Apply: integer minor units, currency code, `Intl.NumberFormat`. Fails: a total off by $0.01 in an invoice.
- `DATA.07.07` **Enums and status** [P1] · Why: status drives UI branching. Apply: closed sets with a display map, unknown status fallback. Fails: a new backend status rendering nothing.
