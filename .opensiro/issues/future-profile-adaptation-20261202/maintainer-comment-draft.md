A possible addition to the future S8 acceptance criteria (not a request to enable automatic choice before the owner's 2026-11-08 ruling).

The current [advice implementation](https://github.com/clemens33/ae/blob/94eb58497d463fbd404cbea5ad639e536119047e/src/l3_services/advice.rs) is read-only, and [quota history](https://github.com/clemens33/ae/blob/94eb58497d463fbd404cbea5ad639e536119047e/docs/quota-history.md) provides PACE without being consumed by advice. [Auto reseat](https://github.com/clemens33/ae/blob/94eb58497d463fbd404cbea5ad639e536119047e/src/l4_orchestration/autoreseat.rs) already deals with current pressure and should stay as it is.

Could S8 distinguish a **future-cohort strategy** from picking the profile for a current task? An opt-in, developer-composed actor could choose among already approved profiles for the next planned cohort using an explicit forecast horizon. A scoped, expiring strategy receipt would be consumed by a later opted-in spawn only after fresh admission, provider diversity, quota and grant checks; explicit --using stays authoritative.

The planned task records could link strategy, task, actual birth/served identity and completion or review outcome, returning forecast-vs-actual observations to the next strategy. A fixture with identical present headroom but different future-window evidence should yield distinct lawful next-cohort outcomes; a revoked plan must create no worker. Compare against lead choice with ae quota / ae profiles --for on matched cohorts.

This is an S4 future adaptation hypothesis from [OpenSiro's accepted ae assessment](https://github.com/opensiro/vsm-harness-index/blob/790a0237f4e95e700654a6dd122ea00b7879a599/assessments/ae/ae.md), not a generic router or a claim that current recovery is deficient. If S8 already intends this decision/effect/feedback contract, no separate feature is needed. The month of task records and subsequent owner decision remain prerequisites; benefit is unmeasured.

Prepared with AI assistance; no independent human review or implementation implied.
