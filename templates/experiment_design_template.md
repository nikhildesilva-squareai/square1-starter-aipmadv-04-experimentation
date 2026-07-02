# Experiment Design Document

## Experiment Metadata

| Field | Value |
|---|---|
| Experiment ID | _EXP-YYYY-NNN_ |
| Owner | _Name / Team_ |
| Status | _Draft / In Review / Running / Analyzing / Decided_ |
| Created | _YYYY-MM-DD_ |
| Target Launch | _YYYY-MM-DD_ |

---

## 1. Hypothesis

State your hypothesis in a structured, falsifiable format.

- **If** we [change/intervention]...
- **Then** we expect [measurable outcome]...
- **Because** [rationale grounded in data, user research, or theory]...

_Example: If we replace the rule-based recommendation engine with a collaborative-filtering model, then we expect a 5% increase in click-through rate on the "Suggested for You" module, because similar implementations at comparable scale have shown 3-8% lifts in engagement._

---

## 2. Primary Metric

Define the single metric that will determine success or failure.

- **Metric name:** _e.g., 7-day retention rate_
- **Definition:** _Precise calculation including numerator, denominator, and any filters_
- **Current baseline:** _Value and date of measurement_
- **Minimum detectable effect (MDE):** _The smallest change that would be practically meaningful_
- **Direction:** _Is an increase or decrease desirable?_

---

## 3. Secondary Metrics

List 2-5 additional metrics you will monitor for supplementary evidence.

| Metric | Definition | Expected Direction | Why It Matters |
|---|---|---|---|
| _e.g., Average session duration_ | _Total session time / sessions_ | _Increase_ | _Validates deeper engagement_ |
| | | | |
| | | | |

---

## 4. Guardrail Metrics

Identify metrics that must NOT degrade beyond acceptable thresholds.

| Guardrail Metric | Threshold | Action if Breached |
|---|---|---|
| _e.g., Page load time (p95)_ | _< 3.0 seconds_ | _Pause experiment, investigate_ |
| _e.g., Error rate_ | _< 0.5%_ | _Auto-rollback_ |
| _e.g., Model fairness (demographic parity)_ | _< 5% disparity_ | _Escalate to ethics review_ |

---

## 5. Sample Size Calculation

Document your power analysis and traffic allocation.

- **Statistical test:** _e.g., two-proportion z-test, t-test for means_
- **Significance level (alpha):** _e.g., 0.05 (one-sided or two-sided)_
- **Statistical power (1 - beta):** _e.g., 0.80_
- **Baseline conversion rate / mean:** _value_
- **Minimum detectable effect:** _absolute or relative_
- **Required sample size per variant:** _N_
- **Number of variants:** _e.g., 2 (control + treatment)_
- **Traffic allocation:** _e.g., 50/50_
- **Multiple comparison adjustment:** _method if >2 variants_

_Show your calculation or link to the tool/script used._

---

## 6. Duration

Estimate how long the experiment needs to run.

- **Estimated daily eligible traffic:** _N users/day_
- **Days to reach required sample size:** _N days_
- **Minimum runtime for weekly seasonality:** _at least 1-2 full weeks_
- **Maximum runtime cap:** _to limit opportunity cost_
- **Planned start date:** _YYYY-MM-DD_
- **Planned end date:** _YYYY-MM-DD_

---

## 7. Segments

Define any pre-registered subgroup analyses.

| Segment | Definition | Rationale |
|---|---|---|
| _e.g., New vs. returning users_ | _First visit in 30 days_ | _Treatment may differ by familiarity_ |
| _e.g., Mobile vs. desktop_ | _Device type from user agent_ | _UI change may interact with form factor_ |
| | | |

_Note: Pre-register segments to avoid p-hacking. Post-hoc segments should be flagged as exploratory._

---

## 8. Analysis Plan

Describe how you will analyze results before seeing any data.

- **Primary analysis method:** _e.g., two-sample t-test, chi-squared, Bayesian posterior_
- **Variance reduction technique:** _e.g., CUPED with pre-experiment metric as covariate_
- **Outlier handling:** _e.g., Winsorize at 99th percentile_
- **SRM (Sample Ratio Mismatch) check:** _chi-squared test on allocation ratios_
- **Sequential testing plan:** _if applicable, specify the spending function and look schedule_
- **Tools / notebooks:** _link to analysis template or script_

---

## 9. Decision Criteria

State the rules for acting on results before the experiment starts.

| Outcome | Criteria | Action |
|---|---|---|
| **Ship** | Primary metric is significant AND positive, no guardrail violations | Launch to 100% of users |
| **Iterate** | Promising signal but not significant, or mixed secondary metrics | Extend, re-design, or run follow-up |
| **Kill** | No significant effect or negative primary metric | Revert and document learnings |
| **Escalate** | Guardrail breach or unexpected behavior | Pause, investigate, escalate to review board |

---

## 10. Rollback Plan

Prepare for rapid reversal if something goes wrong.

- **Rollback mechanism:** _e.g., feature flag toggle, deployment revert, model version switch_
- **Rollback trigger:** _automated (guardrail breach) or manual (on-call decision)_
- **Rollback SLA:** _e.g., within 15 minutes of detection_
- **Data preservation:** _how to retain experiment data after rollback for analysis_
- **Communication plan:** _who gets notified and through what channel_
- **Post-mortem process:** _timeline and template for incident review if rollback is triggered_
