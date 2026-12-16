# D14 · Security — 6 sections · 45 concepts

> Load sections on demand. IDs are stable; never renumber.

## §1 Threat model & trust boundaries — 8

- `SEC.01.01` **Trust boundaries** [P0] · Why: every crossing is an attack surface. Apply: mark browser↔server, server↔DB, app↔third party, tenant↔tenant. Fails: trusting a `role` field sent by the client.
- `SEC.01.02` **Threat modeling** [P1] · Why: prioritizes real risk. Apply: assets, actors, entry points, mitigations (STRIDE or similar). Fails: fixing a theoretical bug while an admin route is open.
- `SEC.01.03` **Client is untrusted** [P0] · Why: any validation can be bypassed. Apply: enforce authorization and validation on the server for every action. Fails: hiding an edit button as the only permission check.
- `SEC.01.04` **Defense in depth** [P1] · Why: one control will fail. Apply: validation, authorization, CSP, output encoding as independent layers. Fails: relying solely on sanitization.
- `SEC.01.05` **Least privilege** [P0] · Why: limits blast radius. Apply: scoped tokens, role-based UI, per-tenant queries. Fails: a support tool with global admin.
- `SEC.01.06` **Attack surface inventory** [P1] · Why: you cannot defend unknown endpoints. Apply: list public routes, uploads, webhooks, third-party scripts. Fails: a forgotten debug endpoint in production.
- `SEC.01.07` **Threat actors** [P2] · Why: motivation shapes attacks. Apply: opportunistic scanners vs targeted fraud vs insider. Fails: defending only against bots while insider access is unchecked.
- `SEC.01.08` **Security requirements** [P1] · Why: must be designed, not added later. Apply: auth level, data classification, audit logging, retention. Fails: PII in analytics with no policy.

## §2 XSS, output encoding, CSP — 9

- `SEC.02.01` **XSS types** [P0] · Why: the most common web injection. Apply: stored (DB), reflected (URL), DOM (client sink), mutation (innerHTML). Fails: a comment field executing script for every viewer.
- `SEC.02.02` **Output encoding by context** [P0] · Why: HTML, attribute, URL, JS, CSS need different escaping. Apply: context-aware escaping, framework auto-escaping, never hand-roll. Fails: HTML-encoding a value then using it in a URL.
- `SEC.02.03` **Dangerous sinks** [P0] · Why: the actual vulnerability lives here. Apply: avoid `innerHTML`, `dangerouslySetInnerHTML`, `eval`, `new Function`, `document.write`, `javascript:` URLs. Fails: a markdown renderer injecting raw HTML.
- `SEC.02.04` **Sanitization** [P0] · Why: rich text is a requirement. Apply: a maintained sanitizer (DOMPurify) with an allow-list, sanitize on output too. Fails: a regex-based sanitizer that misses encodings.
- `SEC.02.05` **CSP** [P0] · Why: a second line of defense. Apply: nonce or hash for scripts, no `unsafe-inline`, explicit `connect-src`/`img-src`, report-only first. Fails: a CSP with `unsafe-inline` that does nothing.
- `SEC.02.06` **Trusted Types** [P1] · Why: enforces safe sinks at runtime. Apply: `require-trusted-types-for 'script'`, migrate sinks to policies. Fails: a third-party script breaking under enforcement.
- `SEC.02.07` **DOM XSS via URL** [P0] · Why: hash and query values flow into the DOM. Apply: never `innerHTML` a URL param, parse and validate, encode on output. Fails: `#<img src=x onerror=...>` executing.
- `SEC.02.08` **Third-party scripts** [P1] · Why: they run with full origin privileges. Apply: SRI, CSP allow-list, sandboxed iframes, review before adding. Fails: a compromised analytics tag stealing sessions.
- `SEC.02.09` **Security headers** [P1] · Why: cheap, high-value defaults. Apply: CSP, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, HSTS, frame-ancestors. Fails: clickjacking via an unset `frame-ancestors`.

## §3 CSRF, CORS, cookies, sessions — 8

- `SEC.03.01` **CSRF mechanism** [P0] · Why: browsers attach cookies to cross-site requests. Apply: SameSite cookies + CSRF token or origin check for state-changing requests. Fails: a transfer completed from a malicious page.
- `SEC.03.02` **SameSite values** [P0] · Why: the first-line CSRF defense. Apply: `Lax` default, `Strict` for sensitive, `None` requires `Secure` and a real reason. Fails: `SameSite=None` everywhere with no token.
- `SEC.03.03` **CSRF tokens** [P1] · Why: defense for older browsers and cross-site flows. Apply: per-session or double-submit, validate on every mutation. Fails: a token injected into a GET page and reused forever.
- `SEC.03.04` **CORS as access control** [P0] · Why: misconfiguration exposes APIs. Apply: exact origin allow-list, credentials only for trusted origins, no reflected origin. Fails: `Access-Control-Allow-Origin: *` with credentials.
- `SEC.03.05` **Cookie scope** [P1] · Why: limits exposure. Apply: host-only, narrow path, minimal lifetime. Fails: a session cookie readable by every subdomain.
- `SEC.03.06` **Session fixation** [P1] · Why: pre-set IDs are a classic attack. Apply: rotate the session on login and privilege change. Fails: the same session ID before and after auth.
- `SEC.03.07` **Logout and revocation** [P1] · Why: "logout" must invalidate. Apply: server-side revocation, clear cookies, clear caches, notify other tabs. Fails: a stolen token still valid after logout.
- `SEC.03.08` **Token storage** [P0] · Why: XSS can read anything JS can. Apply: HttpOnly cookies for sessions, in-memory access tokens, no localStorage refresh tokens. Fails: a refresh token in localStorage.

## §4 AuthN/AuthZ in the UI — 8

- `SEC.04.01` **Authentication vs authorization** [P0] · Why: different checks, different failures. Apply: 401 for unauthenticated, 403 for unauthorized, never conflate. Fails: a logged-in user seeing "please sign in" on a permission error.
- `SEC.04.02` **Route protection** [P0] · Why: direct URLs bypass hidden links. Apply: server-side checks on every route and API call. Fails: a hidden admin link is the only protection.
- `SEC.04.03` **UI hiding is not security** [P0] · Why: the API is reachable regardless. Apply: hide for clarity, enforce on the server for safety. Fails: a delete button removed but the endpoint open.
- `SEC.04.04` **Roles and permissions** [P1] · Why: coarse roles break down. Apply: permission strings, role composition, UI reads a capability list. Fails: `if (user.role === "admin")` in 40 places.
- `SEC.04.05` **OAuth/OIDC flow** [P1] · Why: delegated login is standard. Apply: authorization code + PKCE, state/nonce, validate issuer and audience. Fails: implicit flow tokens in the URL.
- `SEC.04.06` **Session expiry UX** [P1] · Why: silent expiry loses work. Apply: warn before expiry, refresh in background, preserve drafts. Fails: a form lost at submit.
- `SEC.04.07` **MFA and step-up** [P1] · Why: sensitive actions need stronger proof. Apply: re-auth for payments, admin grants, and data export. Fails: a stolen session exporting all customer data.
- `SEC.04.08` **Tenant isolation** [P0] · Why: the worst class of bug. Apply: tenant ID in every query from the session, never from the client. Fails: changing `?org=123` to read another company's invoices.

## §5 Secrets, storage, supply chain — 7

- `SEC.05.01` **No secrets in client code** [P0] · Why: the bundle is public. Apply: server proxies third-party calls, keys only in the backend. Fails: a Stripe secret key in a `VITE_` variable.
- `SEC.05.02` **Secret scanning** [P1] · Why: leaks happen via commits and logs. Apply: pre-commit scanning, CI checks, rotate on discovery. Fails: a key in git history for two years.
- `SEC.05.03` **Dependency risk** [P0] · Why: most code is third-party. Apply: lockfiles, audits, pinned versions, review new packages. Fails: a typosquat with an install script.
- `SEC.05.04` **Subresource Integrity** [P1] · Why: CDN compromise is real. Apply: `integrity` + `crossorigin` on external scripts and styles. Fails: an edited CDN file running arbitrary code.
- `SEC.05.05` **Storage of sensitive data** [P0] · Why: client storage is readable. Apply: minimize, encrypt server-side, never persist PANs or full PII. Fails: a card number in IndexedDB.
- `SEC.05.06` **Logging hygiene** [P0] · Why: logs are broadly accessible. Apply: redact tokens, emails, and bodies; structured fields only. Fails: a password in an error log.
- `SEC.05.07` **Client-side crypto limits** [P1] · Why: it cannot protect against XSS. Apply: TLS for transport, server-side encryption for data at rest, WebCrypto for specific workflows. Fails: "encrypted" localStorage with a key shipped to the client.

## §6 Privacy, PII, third-party risk — 5

- `SEC.06.01` **Data minimization** [P0] · Why: uncollected data cannot leak. Apply: collect only what the feature needs, set retention. Fails: a birthdate field with no use.
- `SEC.06.02` **PII in URLs and referrers** [P0] · Why: URLs leak everywhere. Apply: no emails/tokens in paths, `Referrer-Policy: strict-origin-when-cross-origin`. Fails: a reset link leaking to analytics.
- `SEC.06.03` **Consent and tracking** [P1] · Why: legal and ethical requirement. Apply: opt-in before non-essential cookies, blocking until consent, easy withdrawal. Fails: trackers firing before the banner.
- `SEC.06.04` **Third-party embeds** [P1] · Why: iframes and widgets see context. Apply: sandbox, minimal permissions, click-to-load for media. Fails: an embedded player setting cookies on load.
- `SEC.06.05` **Data subject requests** [P2] · Why: deletion and export must be possible. Apply: locate all copies (DB, caches, logs, backups), documented process. Fails: "deleted" data still in analytics for a year.
