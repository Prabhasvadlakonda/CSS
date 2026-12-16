# P0 core — must-apply concepts

Compact index of the 602 P0 entries. Scan names here, then read the
concept in its reference file for why/apply/fails. Not a reading list.

## 01 · Web platform basics — 24

- `WEB.01.01` URL anatomy
- `WEB.01.04` Request/response cycle
- `WEB.01.06` Redirects
- `WEB.02.01` Methods and idempotency
- `WEB.02.03` Status code families
- `WEB.02.04` Common codes as contract
- `WEB.02.09` Error body contract
- `WEB.03.02` Cache-Control directives
- `WEB.03.05` Cookie attributes
- `WEB.04.02` CSSOM construction
- `WEB.04.03` Render-blocking resources
- `WEB.04.04` Layout/reflow
- `WEB.04.07` Critical rendering path
- `WEB.04.08` Layout thrashing
- `WEB.05.04` Document lifecycle events
- `WEB.05.06` DOM cost model
- `WEB.06.01` Origin tuple
- `WEB.06.02` SOP scope
- `WEB.06.03` Simple vs preflight
- `WEB.06.05` Credentials and wildcards
- `WEB.06.08` postMessage safety
- `WEB.07.01` Edge caching
- `WEB.07.02` Compression
- `WEB.08.01` UTF-8 everywhere

## 02 · HTML & semantics — 17

- `HTML.01.01` Doctype
- `HTML.01.02` html lang
- `HTML.01.04` Viewport meta
- `HTML.01.05` One h1
- `HTML.02.01` header/nav/main/footer
- `HTML.02.05` Heading hierarchy
- `HTML.02.07` button vs link
- `HTML.03.01` label association
- `HTML.03.02` Input type selection
- `HTML.03.07` Error message wiring
- `HTML.04.01` alt text purpose
- `HTML.04.02` width and height attributes
- `HTML.04.03` srcset and sizes
- `HTML.04.05` loading and fetchpriority
- `HTML.05.01` caption and scope
- `HTML.05.03` Responsive table patterns
- `HTML.05.05` Empty and partial tables

## 03 · CSS core — 37

- `CSS.01.06` Pseudo-classes
- `CSS.02.01` Cascade order
- `CSS.02.02` Specificity calculation
- `CSS.02.03` Specificity wars
- `CSS.02.05` Inheritance
- `CSS.02.07` @layer
- `CSS.02.14` Debugging the cascade
- `CSS.03.01` content-box vs border-box
- `CSS.03.06` min/max-width and height
- `CSS.03.07` aspect-ratio
- `CSS.03.08` Overflow
- `CSS.03.09` Logical properties
- `CSS.04.02` rem
- `CSS.04.05` vw/vh and dynamic viewport
- `CSS.04.09` clamp()
- `CSS.04.11` Color functions
- `CSS.05.01` font-family stacks
- `CSS.05.02` font-size
- `CSS.05.03` line-height
- `CSS.05.11` font-display and loading
- `CSS.06.02` Perceptual color space
- `CSS.06.03` Semantic color roles
- `CSS.06.10` Dark mode color strategy
- `CSS.06.12` Color contrast mechanics
- `CSS.07.04` Focus rings
- `CSS.07.11` Surface hierarchy
- `CSS.08.01` Custom property syntax
- `CSS.08.02` Cascade and custom properties
- `CSS.08.05` Token layering
- `CSS.08.07` Theme switching
- `CSS.08.11` Token anti-patterns
- `CSS.09.04` transition syntax
- `CSS.09.05` Easing curves
- `CSS.09.06` Duration budgets
- `CSS.09.10` prefers-reduced-motion
- `CSS.09.13` Animation performance
- `CSS.10.02` Stacking contexts

## 04 · CSS layout & responsive — 38

- `LAY.01.01` Normal flow
- `LAY.01.02` display values
- `LAY.01.08` Flow-relative spacing
- `LAY.01.11` Layout debugging
- `LAY.02.01` Main axis vs cross axis
- `LAY.02.02` justify-content
- `LAY.02.03` align-items
- `LAY.02.09` gap
- `LAY.02.11` min-width: 0
- `LAY.02.14` Flex vs grid choice
- `LAY.03.01` grid-template-columns
- `LAY.03.03` fr units
- `LAY.03.04` repeat() and auto-fit/auto-fill
- `LAY.03.05` minmax()
- `LAY.03.09` gap, row-gap, column-gap
- `LAY.03.13` Grid for page shell
- `LAY.04.02` relative
- `LAY.04.03` absolute
- `LAY.04.04` Containing block
- `LAY.04.06` sticky
- `LAY.04.08` Overlay positioning
- `LAY.05.01` Mobile-first
- `LAY.05.02` Breakpoint selection
- `LAY.05.03` Content-driven breakpoints
- `LAY.05.05` Touch targets
- `LAY.05.06` Mobile navigation patterns
- `LAY.05.07` Table adaptation
- `LAY.05.10` Zoom and text scaling
- `LAY.05.12` Responsive testing matrix
- `LAY.06.01` container-type
- `LAY.06.02` @container syntax
- `LAY.06.07` :has() selector
- `LAY.07.01` clamp for type
- `LAY.07.04` Measure and line length
- `LAY.08.01` Sidebar shell
- `LAY.08.02` Header shell
- `LAY.08.04` Dashboard grid
- `LAY.08.08` Shell responsiveness

## 05 · JavaScript core — 55

- `JS.01.01` Primitive types
- `JS.01.03` Truthiness
- `JS.01.04` null vs undefined
- `JS.01.05` Implicit coercion
- `JS.01.06` Equality algorithms
- `JS.01.08` Number precision
- `JS.01.14` Type conversion in forms
- `JS.02.01` let vs const vs var
- `JS.02.02` Block scope
- `JS.02.07` Module scope
- `JS.02.09` Destructuring defaults
- `JS.02.10` Closures over loops
- `JS.03.02` Arrow functions
- `JS.03.04` Closures
- `JS.03.05` Lexical scope
- `JS.03.06` this binding rules
- `JS.03.08` Higher-order functions
- `JS.03.09` Pure functions
- `JS.03.13` Debounce and throttle
- `JS.04.01` Object literals
- `JS.04.03` Prototype chain
- `JS.04.08` Object spread and assign
- `JS.04.10` Shallow vs deep copy
- `JS.05.02` map, filter, reduce
- `JS.05.03` find, some, every, includes
- `JS.05.04` sort stability and comparator
- `JS.05.05` Mutating methods
- `JS.05.06` Non-mutating alternatives
- `JS.06.01` ESM syntax
- `JS.06.05` Tree shaking
- `JS.07.03` Promise states
- `JS.07.05` async/await
- `JS.07.06` Error propagation
- `JS.07.07` Promise.all
- `JS.07.08` Promise.allSettled
- `JS.07.10` Sequential vs parallel
- `JS.07.11` Timeout pattern
- `JS.07.13` Cancellation
- `JS.08.01` Single-threaded model
- `JS.08.03` Task queue (macrotasks)
- `JS.08.04` Microtask queue
- `JS.08.05` Rendering steps
- `JS.08.07` requestAnimationFrame
- `JS.08.09` Long tasks
- `JS.09.01` try/catch/finally
- `JS.09.05` Error boundaries in UI
- `JS.09.06` Guard clauses
- `JS.09.07` Optional chaining
- `JS.10.05` Map
- `JS.10.06` Set
- `JS.10.08` Map vs object
- `JS.11.01` Immutability
- `JS.11.04` Composition
- `JS.11.07` Immutability and React
- `JS.12.03` Destructuring in parameters

## 06 · Browser APIs & runtime — 31

- `API.01.01` Event flow
- `API.01.02` addEventListener options
- `API.01.03` preventDefault vs stopPropagation
- `API.01.04` Event delegation
- `API.01.06` Keyboard events
- `API.01.09` Event listener leaks
- `API.02.01` createElement and textContent
- `API.02.02` innerHTML risks
- `API.02.04` Batch reads and writes
- `API.02.06` DOM size limits
- `API.03.01` fetch basics
- `API.03.02` Response parsing
- `API.03.03` Headers and credentials
- `API.03.04` AbortController
- `API.03.05` Timeouts
- `API.03.06` HTTP error handling
- `API.03.10` CORS failures
- `API.04.01` Storage comparison
- `API.04.02` localStorage semantics
- `API.04.09` Security of client storage
- `API.05.01` IntersectionObserver
- `API.05.03` ResizeObserver
- `API.05.07` Observer cleanup
- `API.06.02` postMessage
- `API.06.05` Offloading heavy work
- `API.06.08` Service worker lifecycle
- `API.07.01` History API
- `API.07.02` Scroll restoration
- `API.07.03` URL and searchParams
- `API.08.01` Permissions model
- `API.08.07` Capability detection

## 07 · TypeScript — 20

- `TS.01.01` Type inference
- `TS.01.02` Primitive annotations
- `TS.01.03` Object types
- `TS.01.07` strict mode
- `TS.01.08` noImplicitAny
- `TS.02.01` Union types
- `TS.02.03` Discriminated unions
- `TS.02.04` Narrowing
- `TS.02.07` Exhaustiveness checks
- `TS.02.08` Unknown vs any
- `TS.03.01` Generic functions
- `TS.03.04` Generic components
- `TS.04.02` Pick and Omit
- `TS.04.03` Record
- `TS.05.01` Module syntax
- `TS.05.04` tsconfig essentials
- `TS.06.01` Discriminated props
- `TS.06.03` Event handler typing
- `TS.06.04` Validated boundaries
- `TS.06.06` Exhaustive UI rendering

## 08 · Tooling & build — 25

- `TOOL.01.01` Dependency vs devDependency
- `TOOL.01.02` Lockfiles
- `TOOL.01.07` Supply chain hygiene
- `TOOL.02.01` Why a bundler
- `TOOL.02.02` Vite dev model
- `TOOL.02.04` Code splitting
- `TOOL.02.06` Tree shaking
- `TOOL.02.08` Source maps
- `TOOL.02.09` Bundle analysis
- `TOOL.03.01` Target baseline
- `TOOL.04.01` ESLint role
- `TOOL.04.03` Formatter separation
- `TOOL.04.05` Type checking in CI
- `TOOL.05.04` PR scope
- `TOOL.05.05` Review checklist
- `TOOL.06.01` Pipeline stages
- `TOOL.06.03` Preview deployments
- `TOOL.06.05` Atomic deploy and rollback
- `TOOL.06.09` Secrets in CI
- `TOOL.07.01` Build-time vs runtime config
- `TOOL.07.02` Public env vars
- `TOOL.07.04` Feature flags
- `TOOL.08.02` Workspace layout
- `TOOL.08.05` Boundary enforcement
- `TOOL.08.07` CI scoping

## 09 · Frameworks — 47

- `FW.01.01` CSR
- `FW.01.02` SSR
- `FW.01.03` SSG
- `FW.01.09` Rendering and SEO
- `FW.01.12` Choosing per route
- `FW.02.01` Component as function
- `FW.02.02` Props are read-only
- `FW.02.03` Children and slots
- `FW.02.11` Controlled vs uncontrolled
- `FW.03.01` Local state
- `FW.03.02` Derived state
- `FW.03.03` Lifting state
- `FW.03.04` State updates are snapshots
- `FW.03.09` Server state is different
- `FW.03.10` URL state
- `FW.04.01` Effects are for synchronization
- `FW.04.02` Dependency arrays
- `FW.04.03` Cleanup
- `FW.04.07` Async effects
- `FW.04.08` Event handlers vs effects
- `FW.05.01` Why keys
- `FW.05.02` Reconciliation
- `FW.05.03` Index keys
- `FW.05.05` Virtualization
- `FW.05.07` Empty and loading lists
- `FW.06.01` Controlled inputs
- `FW.06.04` Schema validation
- `FW.06.05` Validation timing
- `FW.06.08` Submission state
- `FW.06.10` Server error mapping
- `FW.07.01` Route definition
- `FW.07.02` Nested layouts
- `FW.07.03` Route params and search
- `FW.07.07` 404 and error routes
- `FW.07.08` Scroll and focus on navigation
- `FW.07.09` Link semantics
- `FW.07.10` Deep linking
- `FW.08.01` Query keys
- `FW.08.02` Stale-while-revalidate
- `FW.08.03` Cache invalidation
- `FW.08.07` Error and retry
- `FW.08.09` Mutations
- `FW.08.10` Request waterfalls
- `FW.09.07` Selection criteria
- `FW.10.01` Hydration
- `FW.10.02` Hydration mismatch
- `FW.10.06` Serialization boundary

## 10 · State & data — 27

- `DATA.01.01` Four kinds of state
- `DATA.01.02` Local UI state
- `DATA.01.04` Server state
- `DATA.01.05` URL state
- `DATA.01.07` Derived state
- `DATA.01.10` Ownership rule
- `DATA.02.01` When a library
- `DATA.02.04` Selectors
- `DATA.03.01` Cache keys
- `DATA.03.02` Staleness policy
- `DATA.03.03` Invalidation
- `DATA.03.09` Cache and auth
- `DATA.04.01` Optimistic update
- `DATA.04.02` Rollback
- `DATA.04.03` When not to be optimistic
- `DATA.04.06` Offline detection
- `DATA.05.01` Search params schema
- `DATA.05.02` Serialization
- `DATA.05.04` Back/forward behavior
- `DATA.05.07` URL state and secrecy
- `DATA.06.01` Choosing a transport
- `DATA.06.05` Message schema
- `DATA.06.08` Realtime cache merge
- `DATA.07.01` Entity vs view model
- `DATA.07.04` IDs
- `DATA.07.05` Dates and time zones
- `DATA.07.06` Money

## 11 · Architecture & patterns — 17

- `ARCH.01.01` Single responsibility
- `ARCH.01.03` Public API per component
- `ARCH.01.06` Composability
- `ARCH.01.09` State placement
- `ARCH.01.10` Dependency direction
- `ARCH.02.01` Feature-first structure
- `ARCH.02.04` Import boundaries
- `ARCH.02.08` Colocation
- `ARCH.03.01` Children as composition
- `ARCH.03.06` Custom hooks
- `ARCH.04.02` Logging levels
- `ARCH.04.03` Error boundaries
- `ARCH.05.01` Theme as data
- `ARCH.05.02` Token contract
- `ARCH.05.07` Theme testing
- `ARCH.06.01` Strangler pattern
- `ARCH.06.04` Behavior preservation

## 12 · Performance — 27

- `PERF.01.01` LCP
- `PERF.01.02` CLS
- `PERF.01.03` INP
- `PERF.01.05` Field vs lab
- `PERF.01.06` Percentiles
- `PERF.01.09` Budgets
- `PERF.02.01` Critical path
- `PERF.02.04` Code splitting strategy
- `PERF.02.05` Lazy loading
- `PERF.02.07` Third-party scripts
- `PERF.03.01` Bundle size
- `PERF.03.02` Tree shaking
- `PERF.03.05` Long tasks
- `PERF.03.08` Virtualization
- `PERF.04.01` Format choice
- `PERF.04.02` Responsive images
- `PERF.04.03` Image dimensions
- `PERF.04.07` Font loading behavior
- `PERF.05.03` Layout-triggering properties
- `PERF.05.08` Critical CSS
- `PERF.06.01` Immutable assets
- `PERF.06.02` HTML caching
- `PERF.06.04` CDN strategy
- `PERF.06.05` Compression
- `PERF.06.08` Cache busting
- `PERF.07.01` Profiling workflow
- `PERF.07.02` Memory leaks

## 13 · Accessibility — 23

- `A11Y.01.01` WCAG structure
- `A11Y.01.02` A/AA/AAA
- `A11Y.01.05` POUR in practice
- `A11Y.02.01` Native first
- `A11Y.02.02` Accessible name
- `A11Y.02.04` Landmarks and headings
- `A11Y.02.05` Alt text decisions
- `A11Y.02.06` ARIA states
- `A11Y.03.01` Tab order
- `A11Y.03.02` Focus visibility
- `A11Y.03.03` Skip links
- `A11Y.03.04` Modal focus trap
- `A11Y.03.07` Escape and Enter
- `A11Y.03.08` Focus on route change
- `A11Y.04.01` Contrast ratios
- `A11Y.04.03` Non-text contrast
- `A11Y.04.04` Color independence
- `A11Y.04.06` Motion sensitivity
- `A11Y.05.01` Labels
- `A11Y.05.03` Error identification
- `A11Y.06.02` Keyboard-only pass
- `A11Y.06.03` Screen-reader pass
- `A11Y.06.07` Regression prevention

## 14 · Security — 23

- `SEC.01.01` Trust boundaries
- `SEC.01.03` Client is untrusted
- `SEC.01.05` Least privilege
- `SEC.02.01` XSS types
- `SEC.02.02` Output encoding by context
- `SEC.02.03` Dangerous sinks
- `SEC.02.04` Sanitization
- `SEC.02.05` CSP
- `SEC.02.07` DOM XSS via URL
- `SEC.03.01` CSRF mechanism
- `SEC.03.02` SameSite values
- `SEC.03.04` CORS as access control
- `SEC.03.08` Token storage
- `SEC.04.01` Authentication vs authorization
- `SEC.04.02` Route protection
- `SEC.04.03` UI hiding is not security
- `SEC.04.08` Tenant isolation
- `SEC.05.01` No secrets in client code
- `SEC.05.03` Dependency risk
- `SEC.05.05` Storage of sensitive data
- `SEC.05.06` Logging hygiene
- `SEC.06.01` Data minimization
- `SEC.06.02` PII in URLs and referrers

## 15 · Testing & quality — 19

- `TEST.01.03` What to test
- `TEST.01.04` Test behavior, not implementation
- `TEST.01.07` Regression tests for bugs
- `TEST.02.01` Unit scope
- `TEST.02.03` Query priority
- `TEST.02.05` Async assertions
- `TEST.02.08` State variations
- `TEST.02.09` Test isolation
- `TEST.03.01` Integration scope
- `TEST.03.05` Auth flows
- `TEST.03.06` Error path integration
- `TEST.04.01` E2E scope
- `TEST.04.02` Selector strategy
- `TEST.04.03` Waiting strategy
- `TEST.04.09` Flake policy
- `TEST.05.05` Axe automation
- `TEST.05.08` a11y in code review
- `TEST.06.01` Required checks
- `TEST.06.05` Clock and randomness

## 16 · Visual design fundamentals — 51

- `VIS.01.01` Art direction defined
- `VIS.01.02` Six archetypes
- `VIS.01.04` Mood before pixels
- `VIS.01.05` Direction consistency
- `VIS.01.06` Visual hierarchy plan
- `VIS.02.01` Grid systems
- `VIS.02.02` Margins and measure
- `VIS.02.03` Alignment
- `VIS.02.04` Proximity
- `VIS.02.09` Above the fold
- `VIS.02.10` Container widths
- `VIS.02.12` Composition testing
- `VIS.03.01` 8pt grid
- `VIS.03.02` Spacing scale
- `VIS.03.05` Spacing inside components
- `VIS.03.07` Whitespace as hierarchy
- `VIS.03.10` Spacing anti-patterns
- `VIS.04.01` Type scale ratio
- `VIS.04.02` Scale steps
- `VIS.04.04` Line height
- `VIS.04.05` Measure
- `VIS.04.11` Text color hierarchy
- `VIS.04.12` Responsive type
- `VIS.04.13` Typography audit
- `VIS.05.01` Color roles
- `VIS.05.02` Neutral ramp
- `VIS.05.03` Accent selection
- `VIS.05.04` Semantic colors
- `VIS.05.09` Dark theme palette
- `VIS.05.10` Color accessibility
- `VIS.05.13` Palette validation
- `VIS.06.01` Primary focal point
- `VIS.06.03` Scale contrast
- `VIS.06.09` Squint test
- `VIS.06.10` Competing signals
- `VIS.07.01` Icon style consistency
- `VIS.07.02` Icon sizing
- `VIS.07.04` Icon and label pairing
- `VIS.07.10` Accessibility of icons
- `VIS.08.02` Subject and crop
- `VIS.08.04` Product screenshots
- `VIS.08.06` Text over image
- `VIS.08.08` Performance of imagery
- `VIS.09.01` Elevation model
- `VIS.09.03` Borders vs shadows
- `VIS.09.04` Radius language
- `VIS.09.08` Dark mode elevation
- `VIS.09.10` Over-decoration
- `VIS.10.01` Brand in one sentence
- `VIS.10.04` Brand color usage
- `VIS.10.09` Brand vs usability

## 17 · UX research & process — 29

- `UX.01.01` Problem before solution
- `UX.01.02` Jobs to be done
- `UX.01.04` Assumptions
- `UX.01.06` Success criteria
- `UX.01.11` Evidence standard
- `UX.02.01` Generative vs evaluative
- `UX.02.02` Qualitative vs quantitative
- `UX.02.03` User interviews
- `UX.02.06` Analytics
- `UX.02.12` Research ethics
- `UX.03.03` Jobs to be done
- `UX.03.04` Mental models
- `UX.04.04` Moments of truth
- `UX.04.05` Pain points
- `UX.05.01` IA definition
- `UX.05.04` Task flows
- `UX.05.06` Error and empty flows
- `UX.05.09` Progressive disclosure
- `UX.05.10` Flow validation
- `UX.06.01` Fidelity matching
- `UX.06.07` States in prototypes
- `UX.07.01` Test plan
- `UX.07.02` Task design
- `UX.07.06` Severity ratings
- `UX.07.07` Synthesis
- `UX.08.02` Design critique
- `UX.08.04` Design review with engineering
- `UX.08.05` Handoff quality
- `UX.08.06` Design QA

## 18 · Interaction design & motion — 20

- `IXD.01.01` The seven interaction states
- `IXD.01.03` Focus-visible
- `IXD.01.06` Loading
- `IXD.01.07` Error feedback
- `IXD.01.09` Empty states
- `IXD.01.10` Feedback timing
- `IXD.02.01` Affordance
- `IXD.03.01` Purpose of motion
- `IXD.03.02` Duration
- `IXD.03.03` Easing families
- `IXD.03.06` Origin and continuity
- `IXD.03.10` Reduced motion
- `IXD.03.11` Performance
- `IXD.04.03` Modal enter/exit
- `IXD.04.08` Skeleton to content
- `IXD.05.01` Touch targets
- `IXD.05.07` Hover on touch
- `IXD.05.08` Pointer and keyboard parity
- `IXD.06.05` Motion and state
- `IXD.06.06` Motion accessibility review

## 19 · Design systems — 22

- `DS.01.01` Token definition
- `DS.01.02` Three tiers
- `DS.01.04` Semantic tokens
- `DS.01.10` Token validation
- `DS.02.01` API as contract
- `DS.02.02` Variant and size props
- `DS.02.03` Boolean prop explosion
- `DS.02.09` Accessibility baked in
- `DS.02.10` Breaking changes
- `DS.03.02` Live examples
- `DS.03.04` Usage guidance
- `DS.03.05` Accessibility notes
- `DS.03.09` Docs freshness
- `DS.04.01` Theme as token remap
- `DS.04.02` Light and dark
- `DS.04.07` Theme switching mechanics
- `DS.04.08` Theme testing
- `DS.05.01` Ownership
- `DS.05.03` Admission criteria
- `DS.05.04` Versioning
- `DS.06.02` Migration path
- `DS.06.04` Lint enforcement

## 20 · IA & content — 17

- `IA.01.01` Global vs local nav
- `IA.01.03` Breadcrumbs
- `IA.01.04` Current location
- `IA.01.06` Back and cancel
- `IA.01.08` Mobile navigation
- `IA.02.01` Label clarity
- `IA.02.04` Search vs filter
- `IA.02.05` Search results
- `IA.02.07` Zero results
- `IA.03.02` Button labels
- `IA.03.03` Error messages
- `IA.03.04` Empty states
- `IA.04.01` Inverted pyramid
- `IA.04.02` Scannability
- `IA.05.01` Externalized strings
- `IA.05.02` Pluralization
- `IA.05.04` RTL layout

## 21 · Product strategy & metrics — 15

- `PROD.01.01` Value proposition
- `PROD.01.03` Target segment
- `PROD.01.05` Proof
- `PROD.01.06` Differentiation
- `PROD.01.09` Call to action hierarchy
- `PROD.02.01` North-star metric
- `PROD.02.03` Activation
- `PROD.02.06` Task success
- `PROD.02.08` Instrumentation
- `PROD.03.01` Hypothesis
- `PROD.03.03` Sample size
- `PROD.04.01` Pricing page structure
- `PROD.04.04` Price transparency
- `PROD.05.02` Impact vs effort
- `PROD.05.04` Stakeholder alignment

## 22 · Specialized & emerging — 18

- `EMG.01.03` Offline shell
- `EMG.01.04` Caching strategy
- `EMG.02.05` Mobile keyboards
- `EMG.02.06` Touch vs pointer
- `EMG.02.08` Performance on mid-range devices
- `EMG.03.04` Performance budgets
- `EMG.03.05` Accessibility alternatives
- `EMG.04.01` Chart choice
- `EMG.04.02` Axis integrity
- `EMG.04.04` Dashboard hierarchy
- `EMG.04.05` Time range and comparison
- `EMG.04.08` Empty and loading charts
- `EMG.04.09` Accessible data
- `EMG.05.02` Streaming output
- `EMG.05.03` Prompt input design
- `EMG.05.04` Attribution and sources
- `EMG.05.05` Uncertainty and errors
- `EMG.05.06` Human control

