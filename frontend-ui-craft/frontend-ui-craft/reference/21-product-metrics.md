# D21 · Product strategy & metrics — 5 sections · 40 concepts

> Load sections on demand. IDs are stable; never renumber.

## §1 Product framing & value proposition — 9

- `PROD.01.01` **Value proposition** [P0] · Why: the page must answer "why this". Apply: outcome, audience, differentiator, proof — in one sentence. Fails: "The best platform for modern teams".
- `PROD.01.02` **Positioning** [P1] · Why: decides comparisons. Apply: category, alternative, and the axis you win on. Fails: competing on every dimension at once.
- `PROD.01.03` **Target segment** [P0] · Why: specificity drives conversion. Apply: name the role, company size, and trigger. Fails: "for everyone".
- `PROD.01.04` **Problem-solution fit** [P1] · Why: features without pain do not sell. Apply: evidence of the problem, current workaround, cost of inaction. Fails: a solution looking for a problem.
- `PROD.01.05` **Proof** [P0] · Why: claims need evidence. Apply: metrics, logos, testimonials with names, real screenshots. Fails: anonymous quotes and fake counters.
- `PROD.01.06` **Differentiation** [P0] · Why: the alternative is "do nothing". Apply: one axis competitors cannot claim, shown not told. Fails: a feature list identical to three rivals.
- `PROD.01.07` **Pricing model fit** [P1] · Why: price signals value and audience. Apply: usage, seat, or tier model aligned to how value grows. Fails: per-seat pricing for a value that is not per-seat.
- `PROD.01.08` **Objection handling** [P1] · Why: unanswered doubt blocks action. Apply: address security, migration, price, and lock-in on the page. Fails: a security question left to sales.
- `PROD.01.09` **Call to action hierarchy** [P0] · Why: one action converts better than five. Apply: one primary CTA, low-commitment secondary, repeated at decision points. Fails: "Book a demo", "Start free", "Contact us" of equal weight.

## §2 Metrics: funnels, retention, HEART — 9

- `PROD.02.01` **North-star metric** [P0] · Why: aligns teams. Apply: one metric reflecting delivered value, plus guardrails. Fails: revenue as the only north star.
- `PROD.02.02` **Funnels** [P1] · Why: locates drop-off. Apply: define steps by user intent, measure conversion between each. Fails: a funnel with steps users do not perceive.
- `PROD.02.03` **Activation** [P0] · Why: signup is not value. Apply: define the first meaningful outcome and measure time to it. Fails: counting signups as success.
- `PROD.02.04` **Retention** [P1] · Why: the real product-market signal. Apply: cohort curves, D1/D7/D30, flattening indicates fit. Fails: reporting a single retention percentage.
- `PROD.02.05` **HEART framework** [P2] · Why: balances happiness, engagement, adoption, retention, task success. Apply: pick 1–2 per area, tie to goals. Fails: 20 metrics with no decisions.
- `PROD.02.06` **Task success** [P0] · Why: UX quality in product terms. Apply: completion rate, time on task, error rate, assistance needed. Fails: measuring page views as success.
- `PROD.02.07` **Guardrail metrics** [P1] · Why: prevents local optimization. Apply: latency, error rate, support tickets, unsubscribe. Fails: growth tactics that raise churn.
- `PROD.02.08` **Instrumentation** [P0] · Why: unmeasured features cannot be improved. Apply: event schema, naming, properties, QA the events. Fails: three names for the same click.
- `PROD.02.09` **Metric pitfalls** [P1] · Why: vanity metrics mislead. Apply: pair every metric with a counter-metric and a decision. Fails: total signups growing while activation falls.

## §3 Experimentation & A/B testing — 8

- `PROD.03.01` **Hypothesis** [P0] · Why: an experiment needs a prediction. Apply: change, audience, expected effect, metric. Fails: "let's test the button color".
- `PROD.03.02` **Randomization unit** [P1] · Why: determines valid inference. Apply: user or session, consistent assignment, no mid-experiment changes. Fails: randomizing per request.
- `PROD.03.03` **Sample size** [P0] · Why: avoids false positives. Apply: power analysis before launch, minimum detectable effect. Fails: calling a winner after 200 users.
- `PROD.03.04` **Duration** [P1] · Why: captures weekly cycles. Apply: whole weeks, full business cycle, no peeking. Fails: stopping on day 2 when it looks good.
- `PROD.03.05` **Guardrails in tests** [P1] · Why: a win on clicks can lose revenue. Apply: monitor latency, errors, refunds, support. Fails: a faster CTA that breaks checkout.
- `PROD.03.06` **Multiple comparisons** [P2] · Why: p-hacking. Apply: pre-register the primary metric, correct or separate exploratory analysis. Fails: 12 variants and one "significant".
- `PROD.03.07` **Practical significance** [P1] · Why: statistical significance is not value. Apply: compare effect size to cost and risk. Fails: a 0.2% lift that costs a quarter of engineering.
- `PROD.03.08` **Experiment culture** [P2] · Why: learning requires honesty. Apply: publish results including failures, no blame. Fails: only successful tests are recorded.

## §4 Conversion & pricing psychology — 7

- `PROD.04.01` **Pricing page structure** [P0] · Why: the highest-stakes page. Apply: 3 tiers, recommended highlighted, per-tier audience, annual toggle, FAQ. Fails: six tiers and no recommendation.
- `PROD.04.02` **Anchoring** [P1] · Why: order changes perception. Apply: highest tier first or a highlighted middle; show the comparison value. Fails: cheapest plan framing the whole product.
- `PROD.04.03` **Decoy and middle-tier effects** [P2] · Why: context shapes choice. Apply: a middle tier that is clearly the best value. Fails: a middle tier with no distinct advantage.
- `PROD.04.04` **Price transparency** [P0] · Why: hidden costs destroy trust. Apply: total cost, billing period, overage rules, cancellation. Fails: fees revealed at checkout.
- `PROD.04.05` **Free trial vs freemium** [P1] · Why: different conversion mechanics. Apply: trial for high-value products, freemium for network effects. Fails: a 14-day trial for a monthly-use tool.
- `PROD.04.06` **Risk reversal** [P1] · Why: lowers the cost of trying. Apply: money-back, cancel anytime, no card for trial, clear data export. Fails: "contact sales to cancel".
- `PROD.04.07` **Urgency ethics** [P1] · Why: fake scarcity destroys trust. Apply: real deadlines only, explain the reason. Fails: a countdown that resets on reload.

## §5 Stakeholders, prioritization, roadmap — 7

- `PROD.05.01` **Prioritization frameworks** [P1] · Why: makes trade-offs explicit. Apply: RICE/ICE or value vs effort, scored and visible. Fails: loudest voice wins.
- `PROD.05.02` **Impact vs effort** [P0] · Why: quick clarity. Apply: rank on user impact and cost, revisit quarterly. Fails: a backlog sorted by ticket age.
- `PROD.05.03` **Roadmap communication** [P1] · Why: expectations and trust. Apply: outcomes and themes, not dates for everything. Fails: a Gantt chart treated as a contract.
- `PROD.05.04` **Stakeholder alignment** [P0] · Why: conflicting priorities stall delivery. Apply: shared goals, written decisions, explicit trade-offs. Fails: design, sales, and eng optimizing different metrics.
- `PROD.05.05` **Scope negotiation** [P1] · Why: shipping beats perfect. Apply: cut scope, not quality; define the smallest valuable release. Fails: a launch slipping for a nice-to-have.
- `PROD.05.06` **Feedback synthesis** [P1] · Why: individual requests are not requirements. Apply: group by problem, count sources, look for patterns. Fails: building the last customer's feature.
- `PROD.05.07` **Post-launch review** [P1] · Why: learning requires reflection. Apply: what shipped, what changed in metrics, what to do next. Fails: moving on with no measurement.
