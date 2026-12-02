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
MIT checked; no separate CLA/DCO/AI restriction found in inspected root/.github paths. Fork parent and push verified. Initial PAUSE/DORMANT superseded by explicit owner RESUME on 2026-12-02; ACTIVE/ALLOW recorded at 60546853018398b0226cd576b4a884b78d41dfd5. Owner ruling in #257 on 2026-11-08: automatic choice only after month of task records and subsequent decision.

## Existing work / overlap
[#257](https://github.com/clemens33/ae/issues/257) OPEN, four comments read; S8 auto:<role> already planned. #119 usage-aware lead, #287 descriptive stats not routing, #140 closed parked router, #299/#305/#309/#318 closed recovery/effort, #303 owner vision not schedule. No open original PR returned. History discovery: bounded archive 5e641ec9401b40800080791b2e490491522b1734, no candidate records, native search no errors; #257 and unrelated #59. Initial missing-meta blocker resolved. Live bounded history scan complete for the selected fork and named archive; classifier HISTORY_UNVERIFIED remains for non-new-Issue channels. Exact #257 thread read in full (four comments, all clemens33, latest 6720071245); open/unlocked, no prior OpenSiro comment in thread. Native author:xLagerFeuer and commenter:xLagerFeuer searches both returned zero, incomplete_results=false. Discussions disabled. #59 is unrelated identity issue. No exhaustive historical novelty claim. Existing issue comment only, never duplicate issue.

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

**Existing-composition check — Upstream [#124](https://github.com/opensiro/upstream/pull/124), 1a90346e75d121960a5a1201a84c08b2f4caa2ca:** S4 baseline is —, not ?. Accepted Index blob remains current. A no-source-change candidate uses developer-authored [prompt/spawn_instructions](https://github.com/clemens33/ae/blob/94eb58497d463fbd404cbea5ad639e536119047e/docs/getting-started/config.md#text-only-a-seat-that-may-spawn-needs) for an authorized lead/colead, quota/PACE, advice, explicit spawn --using, [memo/ask/review](https://github.com/clemens33/ae/blob/94eb58497d463fbd404cbea5ad639e536119047e/docs/reference/helpers.md), worker outcomes and peer review to carry a future-cohort decision to the next batch. This could close a prompt-level prospective loop; NOT_TESTED. The [delegation contract](https://github.com/clemens33/ae/blob/94eb58497d463fbd404cbea5ad639e536119047e/docs/reference/delegation.md) grants routine profile choice, not arbitrary policy changes; the [orchestrator charter](https://github.com/clemens33/ae/blob/94eb58497d463fbd404cbea5ad639e536119047e/contrib/aeorchestrator/CHARTER.md) prohibits spawn from that seat. No plugin/SDK path ([VISION](https://github.com/clemens33/ae/blob/94eb58497d463fbd404cbea5ad639e536119047e/VISION.md)). Advice is read-only, history is not read by advice, and spawn records birth/brief but no typed future-strategy receipt or consumption contract. Existing generic prompt/memo and profile selection do not establish an equivalent function-specific prospective decision/feedback constructor under Methodology 0.3.9; neither do they prove it impossible. No source changes are necessary to trial the prompt-level alternative. Only if it fails to establish equivalent decision ownership and closure, propose the smallest #257 integration: a bounded prospective decision receipt, opt-in consumption with fresh policy/authority checks and correlated forecast/outcome return. Hard receipt enforcement is not C itself. If equivalent native composition is established, withdraw the feature proposal and route to Index re-review; no regrade here.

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
Trial the no-source-change composition first; extend future #257 S8 acceptance only if not equivalent; reuse typed facts, PACE, admission and birth journal. No generic router or plugin. [constructor-sufficiency.md](constructor-sufficiency.md).

## Specification and domain alternatives
Current native lead with ae quota / ae profiles --for baseline; deterministic display alone not autonomous decision. No additional feature if native S8 covers closure.

## Cost experiment
- Cost status: NOT_MEASURED
Matched cohorts versus lead choice: valid completions, latency, retries/reseats, account-window forecast residual. No task quota attribution or results.

## Delivery and publication
- Result: PLAN_ONLY
- External issue: DRAFT — NOT PUBLISHED
[issue.md](issue.md), [maintainer-comment-draft.md](maintainer-comment-draft.md). Destination https://github.com/clemens33/ae/issues/257; ACTIVE/ALLOW; exact comment draft, REUSE_EXISTING channel review recorded below. Pending mechanical recheck and explicit exact owner approval; no external action.

- Publication review source HEAD: 94eb58497d463fbd404cbea5ad639e536119047e
- Publication review action: original_issue_comment
- Publication review destination: https://github.com/clemens33/ae/issues/257
- Publication review title SHA256: be2cc5e3da1a5a9859a6ea1d09467d0f8b245ad8529bc43876f94271f0ae649d
- Publication review history SHA256: da2ebb254a5c21521d75eed264ca5f9ebc4a077003ee92a0fe3dd7c6ba80dcd3
- Publication review resolution: REUSE_EXISTING
- Publication review rationale: Reuse native [#257](https://github.com/clemens33/ae/issues/257): existing S8 proposes opt-in automatic choice, not a separate feature request. [Owner ruling](https://github.com/clemens33/ae/issues/257#issuecomment-6720071245) reserves automatic choice until one month of task records. The additive acceptance question is whether a no-source-change lead composition already closes the future-cohort loop, and only if not, the minimum missing prospective decision and return path; not current routing, discovery or reseat. Full target thread has four maintainer comments and no OpenSiro comment; bounded publisher searches empty. Withdraw if native S8 already intends this closure. HISTORY_UNVERIFIED for comment channel is retained, no global novelty asserted; exact target-specific review supports a separately approved comment only.
