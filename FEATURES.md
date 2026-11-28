# Implemented feature record

This record describes the current v2 research prototype. The original project and artifacts remain under `data/` and are preserved as legacy material; use `data/phase1/` and `data/pipeline/` for the documented v2 workflows.

## Phase 1 — Data foundation: complete

- [x] Configurable, seeded synthetic generator for Indian messaging and UPI activity.
- [x] Separate observation, cleaned, demographic profile, and evaluation ground-truth layers.
- [x] Ten scam and nine benign conversation scenarios, including hard negatives, unpaid/abandoned attempts, failed/reversed payments, and fraud attempts without a visible chat.
- [x] Illustrative population profiles across 21 states/UTs, six broad regions, and four settlement categories. Profiles support coverage analysis and are excluded from model features; distributions are not claimed to represent India.
- [x] Ingestion, normalization, provenance manifests, schema and reference validation, and machine-readable quality reports.
- [x] Observation-only feature exports and optional SQLite output.
- [x] Phase 1 verification documented as 93 passing tests at sign-off. See [Phase 1 report](README_PHASE1.md) and [data card](docs/DATA_CARD.md).

Seed 42 is documented as producing 300 profiles, 750 conversations, 3,570 messages, 9,582 payment attempts, and 418 conversation-to-payment reference links. These are synthetic data and pipeline checks, not real-world findings.

## Phase 2 — Separate models: complete

- [x] Messaging rule and logistic regression model, with timestamped prefix scoring.
- [x] Payment rule, logistic regression, and random forest models, using only earlier transaction history for behavioral features.
- [x] Validation-selected operating thresholds, temporal/group-held-out evaluation, and subgroup coverage/error summaries with denominators.
- [x] Inference wrappers, output contract, local artifacts, and a basic candidate matcher.
- [x] Phase 2 verification documented as 97 passing tests at sign-off. See [Phase 2 report](README_PHASE2.md).

Limitations include a small synthetic test cohort, primarily English-oriented message features, out-of-template errors, and uncalibrated model scores. The two model scores must not be averaged or directly compared without a justified calibration procedure.

## Phase 3 — Cross-platform correlation: complete

- [x] Extracted and normalized payment instructions and ranked candidate UPI attempts with amount, time, payer, and identifier evidence.
- [x] Added confidence, conflict evidence, ambiguity handling, abstention, and explainable review alerts.
- [x] Compared messaging-only, payment-only, exact-rule matching, and combined scoring on a shared synthetic event timeline.
- [x] Evaluated match quality, false alerts, no-message fraud, and pre-attempt warning lead time. See [Phase 3 report](README_PHASE3.md).

The documented seed-42 evaluation reported no pre-payment warnings from the combined detector at its selected threshold. Messaging-only produced four pre-attempt warnings among nine linked fraud cases. The result is based on a small synthetic cohort and does not establish operational benefit.

## Phase 4 — Local reproducibility and review demo: complete

- [x] Six-stage local DVC pipeline and lock file, local aggregate experiment tracking, and a pipeline reproducibility script.
- [x] GitHub Actions workflow file for future repository setup.
- [x] Loopback-only review API with local SQLite review history and confirmed/dismissed/unresolved outcomes.
- [x] Data card, model card, project readiness, privacy, monitoring, and rollback documentation. See [Phase 4 report](README_PHASE4.md).

## Not completed / external setup pending

- [ ] Evaluation on authorized, representative real-world data. No such data is documented in this workspace.
- [ ] Improved multilingual/code-mixed messaging coverage and stronger out-of-template generalization.
- [ ] Evidence that the combined detector can produce useful pre-payment warnings; the current reported combined threshold did not.
- [ ] Validation of cross-platform matching without synthetic identity assumptions.
- [ ] GitHub repository publication, DVC remote, DagsHub project/remote, and any live platform integration. These require separate destination, privacy, and access review; no remote is documented as configured.
- [ ] Operational deployment. The current API is a local synthetic-data review demo only.

## Legacy artifacts

The older `data/` outputs, model reports, and CLI commands are retained for reference and may describe an earlier simulation. They are not the v2 Phase 1–4 status or results. Refer to [README](README.md) for the v2 commands and phase reports.
