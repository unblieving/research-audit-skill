# Synthetic example — bundled treatment

## 1. Object and scope

Post-Experiment Audit. C1 claims optimizer causation. C2 describes the observed bundle comparison. D1 concerns a follow-up design. No raw rows were supplied.

## 2. Available and missing evidence

| Evidence | Locator and operation | Level | Nature | Independence | Selection bias | Leakage |
|---|---|---|---|---|---|---|
| A1 | Synthetic brief reports held-out mean accuracy of 85% versus 82% on matched seeds. Optimizer and augmentation both changed. | E3 | Controlled intervention, bundle as reported | Unknown, no independent check | Unknown | Unknown |
| A2 | Per-seed outcomes, actual configuration and split membership were unavailable in the brief. | E4 | UNKNOWN | Unknown | Unknown | Unknown |

## 3. Hard Check matrix

| Criterion | Unit | Status | Evidence or gap | Impact and action |
|---|---|---|---|---|
| HC-00 | C2 | PASS | A1 identifies the measured accuracy difference and the joint change. | Use bundle wording. |
| HC-01 | C2 | PASS | The observed bundle contrast measures the requested accuracy endpoint (A1). | Keep its descriptive objective explicit. |
| HC-02 | C2 | PASS | A1 is attributed to the synthetic brief. | Label the contrast as reported. |
| HC-07 | C2 | WARNING | A2 prevents tracing the reported aggregate back to paired rows and the actual configuration. | Limit use to reported comparison. |
| HC-08 | Underlying run | UNKNOWN | The original readiness and reconciliation records were unavailable (A2). | Check planned versus actual counts and configuration when recovered. |
| HC-03 | C2 | UNKNOWN | A2 prevents confirming split integrity and implementation. | Recover the split and actual configuration before verifying. |
| HC-04, HC-05 | C1 | ERROR | A1 changes two factors simultaneously. | Block optimizer attribution. |
| HC-04 | C2 | PASS | A1 supports an explicitly reported contrast. | Keep it within the evaluated conditions. |
| HC-06 | D1 | PASS | Designing one added arm can clarify a specific contrast without committing resources. | Estimate cost and match budget and seeds before execution. |
| HC-09 | D1 | N/A | No independent topic or direction change is proposed. | — |

## 4. Scientific Review matrix

| Criterion | Unit | Status | Evidence or gap | Impact and action |
|---|---|---|---|---|
| SR-01, SR-02 | D1 | PASS | A matched added arm addresses an observable question about optimizer changes at the higher augmentation rate. | Define the minimum worthwhile effect. |
| SR-03 | D1 | WARNING | The new comparison is testable. The minimum effect and criteria for support, weakening, or inconclusive data remain to be specified. | Set those criteria before outcome access. |
| SR-04 | C1 | ERROR | A1 cannot distinguish augmentation, optimizer, or interaction. | Use an isolating contrast. |
| SR-06, SR-08 | C2 | UNKNOWN | A2 lacks per-seed uncertainty and protocol verification. | Recover paired results and check definitions. |
| SR-10, SR-11 | D1 | PASS | Preserve both arms and report unfavorable follow-up outcomes. | Update only the inference the follow-up addresses. |
| SR-05, SR-07, SR-09 | C1 | N/A | This audit makes no exploration, formal theory, or novelty judgment. | — |

## 5. Key conclusions and supporting evidence

A1 supports the statement “Mean held-out accuracy was reported as 85% for the combined changes and 82% for the older configuration on matched seeds.” A2 limits independent validation. The optimizer-specific effect remains unknown.

## 6. Rival explanations, counterexamples, and risks

Augmentation alone or a treatment interaction could explain the bundle contrast. Compare the original optimizer with increased augmentation against the new optimizer at the same augmentation rate. The optimizer effect at the lower rate would require the fourth arm.

## 7. Required corrections

Replace optimizer attribution with the measured bundle contrast. Verify that the revised wording specifies the conditions and does not imply independent verification.

## 8. Recommended research decisions

| Unit | Decision | Basis | Revisit trigger |
|---|---|---|---|
| C1 | REVISE | Attribution is unsupported. | Isolating evidence on matched conditions. |
| C2 | GO | A limited, reported contrast is useful. | Raw inputs support direct verification. |
| D1 design | GO | One additional matched arm can answer the local question. | Specify the cap, minimum effect, and stopping rule. |
| D1 execution | HOLD | Actual cost and the intended decision criteria have yet to be specified. | Confirm feasibility within the cap and lock the analysis criteria. |
