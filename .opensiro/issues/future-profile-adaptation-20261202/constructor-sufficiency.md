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

**Existing-composition check — Upstream [#124](https://github.com/opensiro/upstream/pull/124), 1a90346e75d121960a5a1201a84c08b2f4caa2ca:** S4 baseline is —, not ?. Accepted Index blob remains current. A no-source-change candidate uses developer-authored [prompt/spawn_instructions](https://github.com/clemens33/ae/blob/94eb58497d463fbd404cbea5ad639e536119047e/docs/getting-started/config.md#text-only-a-seat-that-may-spawn-needs) for an authorized lead/colead, quota/PACE, advice, explicit spawn --using, [memo/ask/review](https://github.com/clemens33/ae/blob/94eb58497d463fbd404cbea5ad639e536119047e/docs/reference/helpers.md), worker outcomes and peer review to carry a future-cohort decision to the next batch. This could close a prompt-level prospective loop; NOT_TESTED. The [delegation contract](https://github.com/clemens33/ae/blob/94eb58497d463fbd404cbea5ad639e536119047e/docs/reference/delegation.md) grants routine profile choice, not arbitrary policy changes; the [orchestrator charter](https://github.com/clemens33/ae/blob/94eb58497d463fbd404cbea5ad639e536119047e/contrib/aeorchestrator/CHARTER.md) prohibits spawn from that seat. No plugin/SDK path ([VISION](https://github.com/clemens33/ae/blob/94eb58497d463fbd404cbea5ad639e536119047e/VISION.md)). Advice is read-only, history is not read by advice, and spawn records birth/brief but no typed future-strategy receipt or consumption contract. Existing generic prompt/memo and profile selection do not establish an equivalent function-specific prospective decision/feedback constructor under Methodology 0.3.9; neither do they prove it impossible. No source changes are necessary to trial the prompt-level alternative. Only if it fails to establish equivalent decision ownership and closure, propose the smallest #257 integration: a bounded prospective decision receipt, opt-in consumption with fresh policy/authority checks and correlated forecast/outcome return. Hard receipt enforcement is not C itself. If equivalent native composition is established, withdraw the feature proposal and route to Index re-review; no regrade here.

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
**Alternative path:** no-source-change lead composition above; no separate feature if equivalent closure is established.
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
