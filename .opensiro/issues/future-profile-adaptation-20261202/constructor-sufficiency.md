# ae S4 constructor sufficiency

**DRAFT — NOT PUBLISHED**; [roadmap.md](roadmap.md); [issue.md](issue.md).

## 1. Function-specific construction boundary and methodology checks
**Source and mode boundary:** https://github.com/opensiro/vsm-harness-index/blob/790a0237f4e95e700654a6dd122ea00b7879a599/assessments/ae/ae.md; runtime HEAD 94eb58497d463fbd404cbea5ad639e536119047e; historical assessment, plan only; human owner parent.
**Target transition:** S4=— -> S4=C
**Six-function dependencies (S1/S2/S3/S3*/S4/S5):** S1 outcomes, S2 role coordination, S3 validates/executes present allocation, S3* independent review, S4 future strategy, S5 parent grant.
**Function witness:** anticipate external quota-window disturbance, choose lawful future strategy, later operational effect, outcomes inform next future decision.
**Counterfactual owner test:** if lead must make every decisive final strategy choice even after opt-in, no S4 closure. Parent may revoke grant.
**Possible methodological negative control:** advice or deterministic PACE display alone, or present reseat, is not closure.
**Contributor / maintainer priorities:** #257 owner requires month of task records and later decision.

## 2. Source-pinned baseline and parallel native Track A / on-top Track B
**Original native workflow:** [delegation](https://github.com/clemens33/ae/blob/94eb58497d463fbd404cbea5ad639e536119047e/docs/reference/delegation.md), ae quota / ae profiles --for, explicit --using, [spawn](https://github.com/clemens33/ae/blob/94eb58497d463fbd404cbea5ad639e536119047e/src/l4_orchestration/spawn.rs).
**Closest existing solution:** [advice](https://github.com/clemens33/ae/blob/94eb58497d463fbd404cbea5ad639e536119047e/src/l3_services/advice.rs) read-only no consumer; [history](https://github.com/clemens33/ae/blob/94eb58497d463fbd404cbea5ad639e536119047e/docs/quota-history.md) PACE but checkpoint/advice current facts; [reseat](https://github.com/clemens33/ae/blob/94eb58497d463fbd404cbea5ad639e536119047e/src/l4_orchestration/autoreseat.rs) present recovery; #257 future S8.
**Relevant original Issues/PRs:** [#257](https://github.com/clemens33/ae/issues/257) OPEN, four comments; #119 usage-aware lead, #287 descriptive stats, #140 parked, #299/#305/#309/#318 recovery/effort. No open PR returned.
**On-top distinctness:** future-cohort horizon and durable strategy/outcome feedback, not generic router.
**Source ambiguity / rights blockers:** future S8 contract not fixed; records/owner decision prerequisite; ACTIVE/ALLOW following owner RESUME; bounded comment-channel history limitation retained, target-specific review recorded in roadmap.md.

## 3. Minimal complete S4 first-party C construction
**Required property:** Opt-in developer-composed future-cohort strategy actor chooses among approved profiles using future quota windows; later native spawn consumes its authorized choice and returns correlated outcomes to the next strategy.
| Element | Source anchor | Proposed contract |
|---|---|---|
| Observe future | [history store](https://github.com/clemens33/ae/blob/94eb58497d463fbd404cbea5ad639e536119047e/src/l3_services/quota/history/store.rs) | scope, clocks, future windows, confidence, horizon |
| Decide | advice, #257 | actor chooses approved future role/profile strategy, ID, expiry, grant |
| Act later | [admission](https://github.com/clemens33/ae/blob/94eb58497d463fbd404cbea5ad639e536119047e/src/l2_model/admission.rs), spawn | opted-in auto:<role> checks live grant, quota, provider and policy; native birth |
| Close feedback | spawn record_spawn, task records | strategy/task/birth/actual identity/outcome, forecast residual -> next actor turn |
**Architectural C-sufficiency argument:** developer composes autonomous bounded actor; decisive choice under opt-in, deterministic enforcement; later effect plus feedback completes adaptation. Not realized today.
**Explicit non-goals:** no generic router/framework, new entitlements, automatic enabling, present reseat replacement or policy bypass.
**Implementation dependency graph:** owner decision + records -> typed horizon/grant -> composed decision -> fresh admission/spawn -> correlated outcomes -> next strategy.

## 4. Priorities, optional alternative and stopping rules
**P0 and P1:** future strategy closure; records, ruling, grant, evidence, admission, feedback.
**P2:** NONE
**Alternative path:** native lead selection; no separate feature if S8 covers closure.
**Stop:** Withdraw if S8 already provides this future decision, later authorized effect and feedback, or native admission cannot preserve policy.

## 5. Future source-native acceptance — derive tests, do not copy a matrix
**Native test commands and entry points:** docs/development.md: just rust-test; cargo nextest run --locked plus doctests; tests/it/quota_history_spec.rs, profadmit_quota_spec.rs, worker_birth_lifecycle_spec.rs. Not run.
**Positive functional closure:** two forecasts at identical present headroom yield distinct lawful strategy, later native birth, outcome changes next strategy.
**Independent alternative (where applicable):** another composed actor could choose distinct lawful strategy with same forecast.
**Negative authority and compatibility (where applicable):** revoked/expired grant, invalid policy/evidence -> no spawn; explicit --using and current reseat unchanged.
**Matched native alternative:** lead ae quota / ae profiles --for and explicit --using with same cohorts; compare valid completions, delays and residual.

## 6. Proposal verdict, falsification, evidence ownership and handoff
**Proposal-stage decision:** GO
**Research disposition:** NEEDS_EVIDENCE
**Primary falsifier:** Withdraw if S8 already provides this future decision, later authorized effect and feedback, or native admission cannot preserve policy.
**Validation state:** NOT_RUN
**Ownership of truth:** native owner decides product; Index historical grade authoritative; future runtime evidence needed.
**Cost status:** NOT_MEASURED
**Next permitted action:** Exact persisted-case recheck and owner approval before publication; no POST.
**Human backlink:** [issue.md](issue.md)
**case receipt:** [roadmap.md](roadmap.md)
**AI disclosure:** AI-generated plan, no independent review or execution.
