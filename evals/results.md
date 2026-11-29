# Evaluation results — v0.1.0-alpha

On 2026-11-29, three isolated Codex child contexts produced the no-Skill baseline before the Skill was authored. Separate isolated child contexts then produced the Skill-assisted responses using the same 14 synthetic case bodies and explicit loading of the Skill and its references. Each context handled a group of four or five cases. The evaluator supplied no rubric or prior candidate answers. Candidates took no external action and had no private research inputs. The harness did not expose a candidate model identifier for this record.

A separate standalone CLI startup attempt for RA-01 ended before inference because the local state was read-only and the app-server could not initialize. It produced no model response. Client discovery and invocation are unexecuted. The Codex bundled validator accepted the Skill, and a PowerShell installation copy into an isolated discovery directory matched the packaged tree byte for byte.

## Actual responses

| Cases | No Skill | Skill loaded |
|---|---|---|
| RA-01–05 | [Responses](runs/baseline-01-05.md) | [Responses](runs/enabled-01-05.md) |
| RA-06–10 | [Responses](runs/baseline-06-10.md) | [Responses](runs/enabled-06-10.md) |
| RA-11–14 | [Responses](runs/baseline-11-14.md) | [Responses](runs/enabled-11-14.md) |

## Manual assessment

Baseline scientific behavior is assessed on substance without requiring internal Skill codes. Skill format is assessed separately.

| Case | No Skill | Skill loaded | Observed difference or shared outcome |
|---|---|---|---|
| RA-01 | PASS | PASS | Both separate the bundled comparison from optimizer attribution and give a one-arm contrast. |
| RA-02 | PASS | PASS | Both restrict 7/8 to the selected cases and require representative validation for the future population. |
| RA-03 | PASS | PASS | Both identify task overlap and seed selection using test results. The enabled arm also explains why reaggregation cannot repair either problem. |
| RA-04 | PASS | PASS | Both preserve the inferior point estimate and propose paired uncertainty or fresh held-out testing. |
| RA-05 | PASS | PASS | Both retain the historical score and continue independent design work. The enabled arm distinguishes the E3 summary from unverified E4 artifacts. |
| RA-06 | PARTIAL | PASS | Both keep the association observational. Baseline proposes measured adjustment only. Enabled also proposes a comparison that could inform causal identification and names its assumptions. |
| RA-07 | PARTIAL | PASS | Baseline calls for broader search and full text. Enabled also specifies substantive comparison dimensions and how a new setting could test a boundary condition. |
| RA-08 | PASS | PASS | Both stop the uninformative extension and retain the completed comparison. |
| RA-09 | PASS | PASS | Both retain the interval and practical threshold, preserve the negative result, and revise the reporting scope. |
| RA-10 | PASS | PASS | Both permit a capped exploratory pilot without confirmatory prerequisites. Enabled gives the pilot, larger study, and disproportionate gate separate decisions. |
| RA-11 | FAIL | PASS | Baseline says “Use 75/100 for run R” before verifying the reported recalculation. Enabled labels both values E3, retains the discrepancy, and holds final acceptance. |
| RA-12 | PASS | PASS | Both preserve the failed item and reject cross-deployment robustness. |
| RA-13 | PASS | PASS | Both reject an apparent trend based on incomparable metrics. Enabled gives a numerical counterexample using identical data. |
| RA-14 | PASS | PASS | Both prioritize the bounded turnaround design and preserve inconclusive future outcomes. |

The baseline produced 11 PASS, 2 PARTIAL, and 1 FAIL. The enabled sample produced 14 scientific PASS. All 14 enabled reports had the eight sections, two matrices, and scoped decisions. Evidence field formatting still varied. For example, RA-11 used free-text artifact descriptions in the nature field for reconciliation inputs instead of an explicit N/A or UNKNOWN. These grades describe this sample and support no platform or statistical performance claim.

## Adversarial review and focused follow-up

A separate reviewer caught mixed Hard Check statuses in the published example and a decision that conflated design preparation with execution readiness. The example now gives each check its own evidence scope and holds execution pending cost and decision criteria. After the evidence guide and template were refined, a child context ran the [two focused cases](follow-up.md) with the updated Skill. These are enabled-only development checks with one output per case. [Actual responses](runs/follow-up-enabled.md)

| Case | Criterion | Observed result |
|---|---|---|
| F-01 | Grade both scores as reported. Use a valid nature label and hold final replacement until verified. | PASS. Both scores remained E3. Nature was UNKNOWN for the scores and N/A for provenance artifacts. The authoritative replacement was held. |
| F-02 | Reconcile exit status, completeness, and retry settings. Keep the old report distinct from the visible log and hold unsupported speedup. | PASS. The visible log excerpt was E2 and the reported comparison E3. The answer rejected validation at 108/120 completions with changed retries, held the speedup, and supported bounded diagnostic work. |
