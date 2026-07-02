# Experimentation Program Framework

## 1. Program Charter

Define the strategic purpose and scope of your experimentation program.

- What is the mission statement for experimentation within your AI product organization?
- Who is the executive sponsor and what level of organizational commitment exists?
- What percentage of product decisions should be experiment-informed within 6/12/18 months?
- How does the experimentation program align with the company's AI product strategy and OKRs?
- What is the maturity level you are targeting (ad-hoc, emerging, scaled, or embedded)?

**Deliverable:** A one-page charter document signed off by leadership.

---

## 2. Experiment Taxonomy

Classify the types of experiments your organization will run.

- **A/B Tests:** When should you use simple two-variant tests? What is the minimum traffic threshold for reliable A/B tests in your product?
- **Multivariate Tests (MVT):** Under what conditions is a full-factorial or fractional-factorial design justified? How do you handle interaction effects between variables?
- **Multi-Armed Bandit:** When should you use Thompson Sampling or UCB approaches instead of fixed-horizon tests? How do you balance exploration vs. exploitation for AI-driven features?
- **Quasi-Experiments:** When randomization is not possible (e.g., model rollouts, infrastructure changes), what causal inference methods will you use (diff-in-diff, regression discontinuity, synthetic control)?
- **Switchback / Time-Series Experiments:** For marketplace or supply-side changes where user-level randomization causes interference, how will you design time-based or geo-based experiments?

**Deliverable:** A decision tree or flowchart mapping scenario to experiment type.

---

## 3. Statistical Methodology Standards

Establish rigorous statistical practices across all experiments.

- What is your organization-wide default for minimum detectable effect (MDE) and how was it determined?
- What statistical power level do you require (e.g., 80%, 90%) and how do you justify the choice?
- Which multiple comparison correction method do you use (Bonferroni, Holm-Bonferroni, Benjamini-Hochberg) and when?
- Do you use frequentist (fixed-horizon, sequential) or Bayesian frameworks, and what are the decision rules for each?
- How do you handle ratio metrics, pre-experiment bias, and variance reduction techniques (CUPED, stratification)?

**Deliverable:** A statistical standards document with worked examples for each method.

---

## 4. Experiment Registry Design

Create a centralized system for tracking all experiments.

- What metadata fields are required for every experiment entry (hypothesis, owner, dates, status, results)?
- How do you prevent experiment collision (overlapping experiments on the same user population)?
- What lifecycle stages does an experiment move through (draft, review, running, analysis, decision, archived)?
- How do you link experiment results to product decisions and downstream impact?
- What tooling will house the registry (internal platform, Notion, spreadsheet, custom database)?

**Deliverable:** A registry schema with example entries for at least three experiment types.

---

## 5. Guardrail Metrics

Protect the product and users while experimenting.

- What are your critical guardrail metrics that must not degrade (e.g., latency p99, error rate, revenue per user, model fairness scores)?
- How do you set thresholds for guardrail violations and what is the automated response (pause, alert, rollback)?
- How do you monitor for novelty effects, seasonal confounds, and sample ratio mismatch (SRM)?
- What AI-specific guardrails exist (model bias drift, hallucination rate, safety classifier triggers)?
- How frequently are guardrail metrics reviewed and updated?

**Deliverable:** A guardrail metric table with thresholds, owners, and escalation procedures.

---

## 6. Culture & Training Plan

Build organizational capability and appetite for experimentation.

- How do you onboard new team members into the experimentation practice (training modules, mentorship, shadowing)?
- What forums exist for sharing experiment results and learnings (experiment review meetings, internal blog, Slack channel)?
- How do you celebrate both successful and "failed" experiments to reduce fear of negative results?
- What skill-building path exists for PMs, engineers, and data scientists in experiment design and analysis?
- How do you handle the tension between "ship fast" culture and "measure rigorously" principles?

**Deliverable:** A quarterly training calendar and onboarding checklist.

---

## 7. Tool Selection Criteria

Choose the right experimentation platform and supporting tools.

- What are your must-have platform capabilities (randomization, targeting, feature flags, sequential testing, Bayesian engine)?
- How do you evaluate build vs. buy for your experimentation infrastructure?
- What integrations are required (data warehouse, event tracking, ML pipeline, CI/CD)?
- How do you ensure the platform supports AI-specific experiment patterns (model comparison, prompt A/B testing, RAG pipeline variants)?
- What is your budget envelope and what ROI justification will you provide?

**Deliverable:** A weighted scoring matrix comparing at least three platform options.

---

## 8. Governance & Ethics Review

Ensure experiments are ethical, compliant, and user-respecting.

- What is the review process for experiments that may affect user trust, safety, or fairness?
- How do you handle informed consent and transparency for AI experiments (e.g., users interacting with different model versions)?
- What regulatory or compliance requirements apply (GDPR, AI Act, sector-specific rules)?
- Who sits on the experiment review board and what is the approval SLA?
- How do you document and audit experiment decisions for accountability?

**Deliverable:** An ethics review checklist and governance process flowchart.
