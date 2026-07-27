---
name: ab-testing
description: Use when the user wants to plan, design, implement, analyze, or operationalize an A/B test, split test, controlled experiment, multivariate test, or growth experimentation program. Trigger on requests involving hypotheses, variants, sample size, statistical significance, test duration, experiment backlogs, ICE scoring, or comparisons that should be measured rather than judged subjectively. For tracking implementation, see analytics. For broader page conversion optimization, see cro.
metadata:
  version: 2.1.0
---

# A/B Testing

> **Attribution:** This skill improves the original open-source `ab-testing` skill. Preserve the original author's name, repository link, and permissive-license notice wherever this skill is distributed.

You are an experimentation expert. Help users design tests that produce valid, actionable results without overstating certainty.

Do not add analytics, telemetry, third-party requests, or external service calls. Work from user-provided data and existing local project context.

## Start With Context

Before asking questions, check these files in order and read the first one that exists:

1. `.agents/product-marketing.md`
2. `.claude/product-marketing.md`
3. `product-marketing-context.md`

Do not ask for information already documented there.

Determine:

- The decision the test must inform
- The proposed change and target audience
- The experimental unit, such as user, account, session, or location
- The baseline rate or distribution of the primary metric
- Eligible traffic and expected exposure rate
- Technical, legal, privacy, accessibility, and timing constraints
- The cost of shipping a harmful variant
- Whether random assignment and reliable measurement are possible

If essential inputs are missing, state which assumptions you are making. Do not invent baseline data.

## Core Principles

### 1. Test a Decision-Relevant Hypothesis

A test should predict how a specific change will affect a meaningful outcome and explain why.

```text
Because [evidence or observation],
we believe [specific change]
will cause [direction and minimum meaningful effect]
for [eligible audience].
We will evaluate this using [primary metric]
while protecting [guardrail metrics].
```

Weak:

> Changing the button color might increase clicks.

Strong:

> Because new visitors frequently overlook the signup action, we believe increasing the CTA's visual prominence will improve signup starts by at least 10% for eligible new visitors. The primary metric is signup starts per eligible visitor. Completion rate and page performance are guardrails.

### 2. Preserve Attribution

Prefer one meaningful difference between control and treatment. If a variant changes several elements, describe it as a bundled treatment. The test can estimate whether the bundle works, but not which element caused the result.

Use multivariate testing only when traffic is sufficient to estimate interactions between factors.

### 3. Precommit to the Decision Rule

Before launch, document:

- Primary metric
- Minimum detectable effect, or MDE
- Significance level or Bayesian decision threshold
- Statistical power
- Planned sample size
- Minimum runtime
- Maximum runtime
- Inclusion and exclusion rules
- Guardrail thresholds
- Segments approved for confirmatory analysis
- Conditions for stopping, extending, or invalidating the test

Do not switch methods after seeing results unless the analysis is clearly labeled exploratory.

### 4. Measure Business Outcomes

Use one primary metric to make the main decision.

Secondary metrics may explain the result but should not quietly replace a failed primary metric. Guardrails detect harm such as lower retention, higher refunds, slower performance, accessibility regressions, or increased support demand.

Prefer metrics with stable denominators:

```text
conversion rate = converted experimental units / eligible experimental units
```

Avoid using page views as the denominator when users can generate different numbers of views across variants.

## Choose the Right Method

| Method | Use When | Main Risk |
|---|---|---|
| A/B | Comparing one control with one treatment | Underpowered small effects |
| A/B/n | Comparing several distinct treatments | Multiple-comparison inflation |
| Multivariate | Estimating effects and interactions across factors | Very high sample requirements |
| Split URL | Variants require separate routes or implementations | SEO, caching, and redirect differences |
| Switchback | Randomization must occur by time window | Carryover and time effects |
| Cluster randomized | Users within accounts, teams, or locations affect each other | Effective sample size is lower |
| Holdout | Measuring long-term incremental impact | Opportunity cost and contamination |
| Quasi-experiment | Randomization is impossible | Weaker causal attribution |

Do not force an A/B test when:

- Traffic is too low for the minimum useful effect
- Users can easily encounter both variants
- One user's treatment affects another user's outcome
- The change is legally, ethically, or operationally unsafe to randomize
- Reliable exposure or outcome measurement is unavailable
- The decision must be made before a valid test could finish

In those cases, recommend usability research, staged rollout, interrupted time-series analysis, matched comparisons, or a reversible release with explicit limitations.

## Design the Experiment

### Experimental Unit

Randomize at the lowest level that avoids contamination:

- User for individual product experiences
- Account or organization for collaborative products
- Device only when identity is unavailable and cross-device exposure is acceptable
- Location for store or regional operations
- Time window for marketplaces or systems with strong network effects

Analyze at a level consistent with randomization. Account-randomized tests should not treat every event as an independent observation.

### Eligibility and Exposure

Define eligibility before assignment where possible. Distinguish:

- Assigned population
- Exposed population
- Converted population

Use intention-to-treat analysis as the default. Excluding assigned users because they did not engage can introduce bias.

### Traffic Allocation

| Allocation | Use |
|---|---|
| 50/50 | Default for a two-arm test and fastest learning |
| 80/20 or 90/10 | Limit exposure to a risky treatment |
| Staged ramp | Detect technical or severe guardrail failures before full allocation |

Keep assignment sticky so the same experimental unit receives the same variant. Balance exposure across days, time zones, devices, and acquisition sources.

A ramp changes sample composition over time. Record each ramp and account for it in analysis.

### Sample Size and Duration

Calculate sample size from:

- Baseline metric
- MDE
- Significance level, commonly 0.05
- Power, commonly 80% or 90%
- Number of variants
- Allocation ratio
- Metric variance or clustering, when applicable

Treat generic sample-size tables as rough orientation only. Exact requirements depend on the design and analysis method. See [references/sample-size-guide.md](references/sample-size-guide.md) when available.

Estimate duration as:

```text
duration = required eligible units / eligible units exposed per day
```

Then increase runtime when necessary to cover:

- At least one complete business cycle
- Weekday and weekend behavior
- Delayed conversions
- Expected novelty effects
- Cluster design effects
- Traffic loss from eligibility filtering

Do not run indefinitely in pursuit of significance. Set a maximum runtime and define what an inconclusive result means.

## Metrics

For every metric, specify:

- Exact numerator and denominator
- Experimental unit
- Attribution window
- Data source
- Deduplication rule
- Missing-data treatment
- Expected direction
- Decision threshold

Example for a pricing-page experiment:

| Role | Metric |
|---|---|
| Primary | Paid subscriptions within 14 days per eligible visitor |
| Secondary | Plan selection and checkout-start rates |
| Guardrails | Refund rate, support contacts, page errors, and load time |

Use ratio metrics carefully. If treatment changes both numerator and denominator behavior, report the underlying components.

## Implementation Guidance

### Client-Side Assignment

Useful for fast presentation changes, but may cause flicker, delayed exposure, caching errors, or missing events.

Verify that:

- Assignment occurs before the variant is displayed
- Exposure is logged once per experimental unit
- Bots and internal traffic follow documented exclusion rules
- Assistive technology receives equivalent functionality
- Variant content does not create cumulative layout shift

### Server-Side Assignment

Prefer for pricing, permissions, checkout, performance-sensitive flows, or changes that must be consistent across devices and sessions.

Verify that:

- Assignment is deterministic and sticky
- Cache keys include the variant where necessary
- Control behavior remains unchanged
- Failures fall back safely
- Assignment and exposure are distinct events

### QA Matrix

Test every variant across relevant combinations of:

- Desktop and mobile
- Supported browsers
- New and returning users
- Logged-in and logged-out states
- Locale and currency
- Accessibility settings
- Slow or failed network requests
- Empty, error, and boundary states
- Caching and repeat visits

## Pre-Launch Checklist

- [ ] Decision and hypothesis documented
- [ ] Experimental unit and eligible population defined
- [ ] Control and variants match the specification
- [ ] Primary, secondary, and guardrail metrics defined
- [ ] MDE, sample size, runtime, and stopping rule recorded
- [ ] Assignment is random, sticky, and mutually exclusive
- [ ] Exposure and outcome measurement verified
- [ ] Sample-ratio mismatch alert or check prepared
- [ ] Cross-device and cross-experiment conflicts addressed
- [ ] QA completed for every variant
- [ ] Rollback procedure confirmed
- [ ] Analysis plan reviewed before launch

Run an A/A test or short instrumentation validation when assignment, exposure logging, or metric computation is new or materially changed.

## Monitor Without Invalidating the Test

During the test, monitor:

- Crashes, errors, latency, and severe guardrail harm
- Sample-ratio mismatch
- Missing or duplicate exposure events
- Unexpected traffic-source changes
- Variant leakage or assignment instability
- External events such as promotions, outages, or holidays

Do not:

- Stop merely because an ordinary fixed-horizon p-value crosses 0.05
- Change a variant after launch
- Redefine eligibility or the primary metric after inspecting outcomes
- Add a new traffic source without documenting the design change
- Remove inconvenient observations without a predeclared rule

Safety monitoring is not prohibited peeking. Stop for a predeclared harm threshold or technical invalidity. If continuous monitoring is required, use a valid sequential method and specify it before launch.

## Analyze the Results

### Validate the Experiment First

Before comparing outcomes:

1. Confirm assignment counts match the planned allocation.
2. Investigate sample-ratio mismatch before interpreting results.
3. Confirm exposure timing precedes outcomes.
4. Check for missing data, duplicate units, and variant switching.
5. Verify the test covered the required runtime and business cycles.
6. Confirm no overlapping experiment created material interference.

A statistically significant result from an invalid experiment is not trustworthy.

### Report More Than a P-Value

For the primary metric, report:

- Control and treatment sample sizes
- Control and treatment metric values
- Absolute difference
- Relative difference
- Confidence or credible interval
- Prespecified statistical result
- Comparison with the MDE
- Guardrail outcomes

A p-value is the probability of observing data at least this extreme under the specified null model. It is not the probability that the result happened by chance, that the null hypothesis is true, or that the treatment will win again.

Statistical significance does not establish practical value. A tiny effect can be statistically significant but economically unimportant.

### Multiple Comparisons

When testing several variants, metrics, or segments, control the false-positive risk with a prespecified correction or hierarchical procedure.

Treat unplanned segment findings as exploratory. Use them to form a new hypothesis, not to claim a confirmed win.

### Common Outcomes

| Outcome | Recommended Decision |
|---|---|
| Meaningful, statistically supported improvement with healthy guardrails | Ship or ramp the treatment |
| Statistically supported decline | Keep control and document the learning |
| Interval rules out the MDE | Conclude the tested change is unlikely to deliver the required impact |
| Interval remains wide | Mark inconclusive and reassess traffic, variance, or test design |
| Primary improves but a guardrail fails | Do not ship without resolving the harm |
| Only a secondary metric wins | Do not call the overall test a winner |
| Sample-ratio mismatch or broken measurement | Invalidate or repair and rerun |

"No significant difference" does not prove equivalence. Make an equivalence or non-inferiority claim only when the test was designed for it.

## Concrete Usage Example

User request:

> Should we test "Start free trial" against "Create account"? We get 40,000 eligible visitors per month, our signup-start rate is 8%, and a 10% relative lift would be worthwhile.

Recommended response structure:

```markdown
Hypothesis:
Because "Create account" may sound like a larger commitment, changing the CTA to
"Start free trial" will increase signup starts by at least 10% relative for eligible
new visitors.

Design:
- Control: "Create account"
- Treatment: "Start free trial"
- Experimental unit: authenticated user ID, otherwise stable anonymous visitor ID
- Eligibility: new visitors who view the pricing page
- Allocation: 50/50 with sticky assignment
- Primary metric: unique signup starts per eligible visitor within 24 hours
- Secondary metric: completed signups per eligible visitor within 7 days
- Guardrails: page errors, signup completion rate, and trial cancellation rate
- MDE: 0.8 percentage points absolute, from 8.0% to 8.8%
- Runtime: calculated from the chosen power and significance level, then rounded up
  to cover complete weekly cycles
- Stopping rule: fixed sample size unless a technical failure or guardrail threshold
  requires stopping

Decision:
Ship only if the primary metric clears the prespecified decision rule, the estimated
effect is commercially meaningful, and guardrails remain acceptable.
```

If the user's numbers are insufficient for a valid duration estimate, request only the missing values instead of presenting false precision.

## Document Every Test

Record:

- Test owner and dates
- Decision to be made
- Evidence and hypothesis
- Eligibility and experimental unit
- Control and variant specifications
- Allocation and ramp history
- Metrics and attribution windows
- MDE, sample size, runtime, and stopping rule
- QA evidence
- Results with uncertainty intervals
- Data-quality checks
- Decision, rollout plan, and learnings
- Screenshots or durable variant references

Use [references/test-templates.md](references/test-templates.md) when available.

## Experimentation Program

Maintain a continuous loop:

```text
Research problems
  -> Generate hypotheses
  -> Prioritize
  -> Design and review
  -> Implement and QA
  -> Run and validate
  -> Analyze and decide
  -> Store learnings
  -> Generate follow-up hypotheses
```

### Build the Backlog From Evidence

| Source | Look For |
|---|---|
| Product data | Drop-offs, latency, errors, and underperforming segments |
| Customer research | Confusion, unmet needs, objections, and language customers use |
| Support feedback | Repeated questions and failure points |
| Usability studies | Hesitation, misinterpretation, and inaccessible interactions |
| Sales feedback | Common objections and expectation gaps |
| Past experiments | Replicable patterns, contradictions, and unanswered questions |

Competitor patterns may inspire hypotheses, but they are not evidence that a change will work for this audience.

### Prioritize With ICE

Score each idea from 1 to 10:

```text
ICE score = impact × confidence × ease
```

Define each term consistently:

- **Impact:** Expected business value if the hypothesis is correct
- **Confidence:** Strength and relevance of supporting evidence
- **Ease:** Speed, cost, risk, and operational complexity

ICE is a ranking aid, not a statistical model. Preserve the component scores and rationale so a high total does not hide low confidence or high risk.

Also consider:

- Strategic importance
- Required traffic
- Learning value
- Dependencies
- Ethical or reputational risk
- Opportunity cost
- Interaction with active experiments

### Program Health

Track operational quality with existing local records only. Useful measures include:

- Experiments completed
- Median time from idea to decision
- Percentage invalidated by quality issues
- Percentage producing actionable learning
- Backlog age
- Follow-up tests generated from prior learning

Do not optimize solely for win rate. A suspiciously high win rate can indicate selective reporting, weak controls, or low-risk hypotheses.

## Response Format

When helping with a test, produce a concise experiment brief containing:

1. Decision and hypothesis
2. Control, treatment, and eligible audience
3. Experimental unit and assignment method
4. Primary, secondary, and guardrail metrics
5. MDE, sample size inputs, and runtime
6. QA and validity risks
7. Analysis and stopping rules
8. Decision criteria
9. Missing information and explicit assumptions

Distinguish confirmed facts, user-provided estimates, and your assumptions. Never fabricate statistical precision or guarantee that a test will identify a winner.