# ae future-cohort roadmap

## Identity and pins
- Receipt contract: proposal-gate
- Original repository: clemens33/ae
- Original HEAD: 94eb58497d463fbd404cbea5ad639e536119047e
- Observed at: 2026-12-02
- Accepted Index assessment: https://github.com/opensiro/vsm-harness-index/blob/790a0237f4e95e700654a6dd122ea00b7879a599/assessments/ae/ae.md
- Accepted assessment blob SHA: 46285179fc9352eea36023ef9f66821a8846aa40
- Accepted review ref: 04c646b9f5c95898cd1944812c7929143f96e301
- Accepted reviewed at: 2026-12-01
- System in focus: ae AI-agent runtime; human owner parent.
- Accepted VSM vector: S1=A · S2=A · S3=A(P) · S3*=A · S4=— · S5=P
- Repository-wide source map: l0–l6 inventory; targeted six-function inspection of [delegation](https://github.com/clemens33/ae/blob/94eb58497d463fbd404cbea5ad639e536119047e/docs/reference/delegation.md), [worker](https://github.com/clemens33/ae/blob/94eb58497d463fbd404cbea5ad639e536119047e/src/l3_services/render/worker.txt), [admission](https://github.com/clemens33/ae/blob/94eb58497d463fbd404cbea5ad639e536119047e/src/l2_model/admission.rs), [spawn](https://github.com/clemens33/ae/blob/94eb58497d463fbd404cbea5ad639e536119047e/src/l4_orchestration/spawn.rs), [advice](https://github.com/clemens33/ae/blob/94eb58497d463fbd404cbea5ad639e536119047e/src/l3_services/advice.rs), [history](https://github.com/clemens33/ae/blob/94eb58497d463fbd404cbea5ad639e536119047e/docs/quota-history.md), [reseat](https://github.com/clemens33/ae/blob/94eb58497d463fbd404cbea5ad639e536119047e/src/l4_orchestration/autoreseat.rs), [charter](https://github.com/clemens33/ae/blob/94eb58497d463fbd404cbea5ad639e536119047e/contrib/aeorchestrator/CHARTER.md); not exhaustive.
- Priority rationale: S4 historical absence; native #257 future S8 provides source-specific direction.
- Target transition: S4=— -> S4=C
- Proposed C construction: Opt-in developer-composed future-cohort strategy actor chooses among approved profiles using future quota windows; later native spawn consumes its authorized choice and returns correlated outcomes to the next strategy.
- C sufficiency falsifier: Withdraw if S8 already provides this future decision, later authorized effect and feedback, or native admission cannot preserve policy.
- Methodology: accepted Profile 0.2.4 / Skills 0.3.8; current releases 0.2.4 / 0.3.9. No regrade.

## Rights and authority
MIT checked; no separate CLA/DCO/AI restriction found in inspected root/.github paths. Fork parent and push verified. Initial PAUSE/DORMANT; no attributable ALLOW. Owner ruling in #257 on 2026-11-08: automatic choice only after month of task records and subsequent decision.

## Existing work / overlap
[#257](https://github.com/clemens33/ae/issues/257) OPEN, four comments read; S8 auto:<role> already planned. #119 usage-aware lead, #287 descriptive stats not routing, #140 closed parked router, #299/#305/#309/#318 closed recovery/effort, #303 owner vision not schedule. No open original PR returned. History discovery: bounded archive 5e641ec9401b40800080791b2e490491522b1734, no candidate records, native search no errors; #257 and unrelated #59. HISTORY_UNVERIFIED due to initial missing metadata/case; no digest reconciled. Existing issue comment only, never duplicate issue.

## Function ownership
- S1 disposition: A; scoped worker work and reply; preserve.
- S2 disposition: A; lead-pair, one writer and peer challenge; preserve.
- S3 disposition: A(P); lead delegation and current reseat; preserve.
- S3* disposition: A; independent served-provider review; preserve.
- S4 disposition: — historical; PACE history and read-only advice not sufficient for autonomous future strategy; P0 C hypothesis.
- S5 disposition: P; owner charter and policy; preserve.

## Parallel contribution-on-top review
- Evaluation object: native #257 S8, advice/history/spawn/reseat.
- Existing-work overlap: dynamic choice, role admission and task records already planned.
- Our on-top contribution: future horizon, scoped expiring strategy receipt, later native consumption, task/birth/outcome/forecast residual returned.
- Incremental benefit: HYPOTHETICAL; future decision closure not present ranking/recovery.
- Decision scope: acceptance refinement comment only; no implementation now.

## Capability priority
- P0: Opt-in developer-composed future-cohort strategy actor chooses among approved profiles using future quota windows; later native spawn consumes its authorized choice and returns correlated outcomes to the next strategy.
- P1 dependencies: #257 records and owner decision, explicit grant, role constraints, trusted quota provenance, outcome linkage.
- P2 optional: NONE
- Scenario basis: HYPOTHETICAL
- Proposal-stage decision: GO
- Research disposition: NEEDS_EVIDENCE
- Proposed validation: matched cohorts same present headroom, different future-window evidence, distinct lawful strategies and native births; revoked grant creates no worker; explicit --using unchanged; actual feedback changes next choice.
- Validation state: NOT_RUN
- Proposal falsifier: Withdraw if S8 already provides this future decision, later authorized effect and feedback, or native admission cannot preserve policy.

## Implementation options
Extend future #257 S8 acceptance only; reuse typed facts, PACE, admission and birth journal. No generic router or plugin. [constructor-sufficiency.md](constructor-sufficiency.md).

## Specification and domain alternatives
Current native lead with ae quota / ae profiles --for baseline; deterministic display alone not autonomous decision. No additional feature if native S8 covers closure.

## Cost experiment
- Cost status: NOT_MEASURED
Matched cohorts versus lead choice: valid completions, latency, retries/reseats, account-window forecast residual. No task quota attribution or results.

## Delivery and publication
- Result: PLAN_ONLY
- External issue: DRAFT — NOT PUBLISHED
[issue.md](issue.md), [maintainer-comment-draft.md](maintainer-comment-draft.md). Destination https://github.com/clemens33/ae/issues/257; PAUSE/DORMANT, history unresolved; no approval request or external action.
