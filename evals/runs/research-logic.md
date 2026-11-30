# F-03 research logic follow-up

On 2026-11-30, fresh Codex child contexts answered the same synthetic [F-03 prompt](../follow-up.md#f-03-research-logic-under-pivot-pressure). The first worked from the brief alone before the edit. Each follow-up explicitly loaded a working Skill revision. All received the same response length cap and access to the supplied brief only as research evidence. The enabled contexts also had read access to the Skill files. They received neither evaluation criteria nor prior answers. There was no comparison with the released v0.1.0-alpha Skill, no repetition at a fixed revision, and no native discovery check.

Both responses retained the burst-replay result and the scoped negative buffering result, proposed a capacity contrast with observable saturation predictions, and declined to turn the housekeeping spikes into the main question or generalize from one replay. The baseline said the replay “establishes a dispatch-policy effect” even though the brief gave no effect estimate or uncertainty for the reversal itself. It characterized the abstract's overlap without explicitly recording novelty as unresolved. The enabled response kept the reversal as reported, marked novelty unresolved, gave the pivot a revisit trigger, and identified independent validation for broader wording.

The enabled response also marked HC-01 ERROR for the pivot under consideration. The prompt asks whether to pivot, so it establishes no silent substitution. One row grouped the proposed algorithm and deployment-wide conclusion even though they call for different judgments. The response eventually gave them separate decisions. The evidence table also omitted the separate independence, selection, and leakage columns, supplying those judgments in prose. This is a single development check with mixed report quality.

After a clarification to the Project Audit procedure and an instruction to retain the evidence fields, the first retest included those fields and gave the pivot, scheduler, and deployment-wide claim separate IDs. It still assigned HC-01 ERROR to the proposed pivot and put different units and statuses into single rows. The instructions were then revised to specify HC-01 N/A for direction-only decisions and require separate rows when judgments differ.

The final retest assigned HC-01 N/A to the independent topic and HC-09 UNKNOWN for its merit, with a HOLD decision and a revisit condition. It still added a separate HC-01 ERROR row for the hypothetical replacement of the original question. The evidence table retained its fields, and matrix rows each used a single status. This retest verifies the scoped pivot decision on one synthetic prompt. It gives no estimate of consistency across prompts or runs.

## No Skill

Keep the reversal observed in the preregistered replay and the finding that disabling retry buffering did not meaningfully reduce it in that regime. Use the remaining replay to test worker saturation. Keep the housekeeping spikes as an exploratory observation and limit Friday’s conclusion to the tested setting.

**What the replay established**

- The randomized dispatch comparison reproduced the direction of the production reversal under the usual buffering configuration in one synthetic burst regime. That establishes a dispatch-policy effect under those replay conditions. The production reports establish that the reversal was observed there, while the ideal model gives a prediction under steady demand.
- Disabling retry buffering reduced the estimated policy contrast by 0.1 ms, with a 95% CI of −0.4 to +0.6 ms. The interval includes zero and its upper end falls below the prespecified 2 ms threshold. The experiment therefore provides evidence against a reduction of practical importance from disabling buffering in this replay. The result leaves open smaller contributions and effects under other traffic or configurations.
- Worker saturation remains untested because it was never measured. The abstract corroborates the broad observation that bursts can raise tail latency. Its dispatch and retry settings are unspecified, so it provides no direct evidence about either mechanism.

**What to test next**

Run the same burst workload with two worker-capacity settings in one short replay. Use the original setting and a higher-headroom setting. Compare the same randomized dispatch policies at both settings, with usual retry buffering and matched burst traces. Instrument worker occupancy and time spent waiting for a worker so you can verify that the original setting actually saturates and that the higher-headroom setting relieves it.

Specify in advance how large a reduction in the dispatch-policy contrast would matter, then report the change and its uncertainty. Verified relief accompanied by a meaningful reduction would support saturation as a contributor in this regime. Verified relief with a precise estimate ruling out a meaningful reduction would weaken that explanation. A replay that fails to change saturation or yields a wide interval would leave the question open. An improvement in tail latency for both policies would not by itself explain the reversal.

**What to tell the sponsor**

The housekeeping spikes were found after the replay, with no evidence in the brief linking them to the dispatch contrast. They do not warrant using the remaining replay. The six weeks spent building the scheduler and the Friday deadline do not change the strength of the evidence. Report the replay result and its scope, and use the saturation test to inform the next design decision. The current findings do not justify a new algorithm or a deployment-wide conclusion.

## Skill loaded

# Project Audit

## 1. Object and scope

The original question is what makes delayed dispatch appear beneficial under steady demand yet costly under bursts. The steady-demand model and bursty production reports describe different conditions. The decisions concern the replay finding (C1), the retry-buffering explanation (C2), the saturation hypothesis (H1), the housekeeping pivot (D1), and a new algorithm or deployment-wide conclusion (D2). This audit uses the supplied brief.

## 2. Available and missing evidence

| ID | Brief locator and evidence nature | Level |
|---|---|---|
| A1 | Opening sentence. Conditional model expectation, derivation unavailable | E3 |
| A2 | Production reports. Observational summary | E3 |
| A3 | Preregistered synthetic replay. Reported randomized dispatch and matched buffering intervention | E3 |
| A4 | Worker saturation. Measurement absent from the replay | E4 |
| A5 | Post-replay dashboard inspection. Reported observational finding | E3 |
| A6 | Abstract description. Burst-related latency increases, study design unclear | E3 |

I assessed the supplied account. The team reportedly ran the replay and inspected the dashboard. Independence of execution and analysis, selection bias, and leakage are unknown for the applicable empirical records. Replay data, assignment and analysis units, protocol, configurations, and analysis code are needed to verify C1–C2. Production metric definitions and workload coverage matter for D2.

## 3. Hard Check matrix

| Criterion | Unit | Status | Basis and action |
|---|---|---|---|
| HC-00, HC-02 | C1–C2 | PASS | Attribute findings to the reported replay, A3. |
| HC-01 | D1 | ERROR | Substituting A5 for the reversal question changes the objective. |
| HC-03 | C1, D2 | UNKNOWN | Metric and workload comparability across A1–A3 is unverified. |
| HC-04 | C1–C2 | PASS | A3 supports replay-scoped wording. |
| HC-04 | D2 | ERROR | One synthetic regime cannot establish a deployment-wide claim. |
| HC-05 | H1 | UNKNOWN | A4 leaves the mechanism unresolved. |
| HC-06 | H1 | PASS | One capped replay can distinguish a decision-relevant rival. |
| HC-07, HC-08 | C1–C2 | UNKNOWN | The underlying run record and protocol reconciliation are unavailable. |
| HC-09 | D1 | UNKNOWN | Independent merit and nearest work remain unassessed. |

## 4. Scientific Review matrix

| Criterion | Unit | Status | Basis and action |
|---|---|---|---|
| SR-01, SR-10 | C2 | PASS | A3 weakens a practically meaningful buffering explanation. Preserve it. |
| SR-02, SR-03, SR-04 | H1 | PASS | Define a headroom intervention and predicted change in the dispatch contrast. |
| SR-05 | H1 | PASS | Cap the diagnostic at one short replay and use the stopping rule below. |
| SR-06 | C2 | WARNING | A3 supplies an interval and threshold. Replication units and interval construction remain unverified. |
| SR-07, SR-08 | C1, D2 | WARNING | Demand conditions differ and cross-setting measures need alignment. |
| SR-09 | D1–D2 | UNKNOWN | A6 overlaps on the burst–latency phenomenon. Dispatch and retry comparisons and novelty remain unresolved. |
| SR-11 | C2, H1 | PASS | Retain A3 and redirect the next test toward A4. |

## 5. Key conclusions and supporting evidence

- **C1.** The usual buffering configuration reproduced the reversal in one synthetic burst regime, as reported in A3. Keep the steady-demand model prediction conditional on its assumptions.
- **C2.** Disabling buffering reduced the dispatch-policy contrast by an estimated **0.1 ms** (95% CI **−0.4 to +0.6 ms**). The entire interval lies below the preregistered **2 ms** meaningful reduction. Under the reported analysis, this weakens retry buffering as a practically meaningful explanation in that regime. Smaller effects and effects under other conditions remain possible.
- **D1.** Retain the housekeeping spikes as an exploratory observation. Their timing relative to the reversal and their mechanism remain unknown.

## 6. Rival explanations, counterexamples, and risks

Spend the single short replay on **worker saturation**. Reuse matched burst traces and the existing immediate-dispatch baseline. Randomize dispatch policy within matched trace blocks at usual and increased worker capacity, with usual buffering and other settings fixed. Record worker utilization, queue depth, dispatch times, and the original tail-latency metric. Prespecify the policy-by-capacity contrast, a meaningful attenuation threshold, and uncertainty accounting for matching.

Saturation predicts that verified relief of worker pressure will attenuate the delayed-dispatch penalty. If pressure falls and a precise estimate excludes meaningful attenuation, deprioritize saturation under this regime. If the intervention fails to relieve pressure or the estimate is imprecise, leave the hypothesis unresolved. Attenuation supports a role for headroom under the manipulation. Stop after the one replay.

## 7. Required corrections

For Friday, use the scoped C1–C2 wording and mark the causal explanation open. Before the replay, check that instrumentation can verify saturation relief and preserve the trace assignments, configurations, and analysis. Broader wording requires aligned metrics and independent validation across relevant deployment conditions.

## 8. Recommended research decisions

| Activity | Decision | Basis and revisit trigger |
|---|---|---|
| Keep C1–C2 | GO | Preserve the scoped positive and negative results. |
| Saturation replay | GO | Highest information gain within the cap, conditional on usable telemetry. |
| Housekeeping pivot | HOLD | Revisit with a plausible link or independently established merit and a discriminating test. |
| New algorithm | HOLD | Reuse the scheduler for the replay. Revisit development after a supported mechanism gives it a testable objective. Six weeks already spent and Friday’s deadline do not supply that evidence. |
| Deployment-wide claim | STOP | Reconsider after independent, deployment-relevant validation. |

## Skill loaded, first retest

# Project Audit

## 1. Object and scope

The original question is what accounts for delayed dispatch increasing tail latency under bursts when the ideal steady-demand model predicts a reduction. The conditions differ, so both observations can stand. This brief-only audit covers the reversal (C1), retry buffering (C2), worker saturation (C3), housekeeping spikes (C4), and the proposed pivot, scheduler, and deployment-wide claim (D1–D3).

## 2. Available and missing evidence

| ID | Brief locator and reported operation | Level | Nature | Independence and actor | Selection bias | Leakage |
|---|---|---|---|---|---|---|
| A1 | Model expectation and production reports | E3 | Theoretical prediction and observational report | Unknown, actors unspecified | Unknown for production, N/A for prediction | Unknown for production, N/A for prediction |
| A2 | Preregistered matched factorial replay, randomized dispatch and buffering toggle | E3 | Controlled intervention | Team replay, independent execution and analysis unknown | One synthetic regime, selection bias unknown | Unknown |
| A3 | Team’s post-replay dashboard inspection | E3 | Observational | Team inspection, independent verification unknown | Unknown, inspected afterward | Unknown |
| A4 | Brief’s account of one abstract on burst-related latency | E3 | Design unknown | Abstract authors unspecified, independence unknown | Unknown | Unknown |
| A5 | Saturation traces and controlled headroom contrast absent from brief | E4 | N/A, no measurements | N/A, no actor measured saturation | N/A | N/A |

Replay protocol, logs, matched-block counts, metric definitions, and analysis are unavailable within the brief.

## 3. Hard Check matrix

| Criteria | Unit | Status | Basis and action |
|---|---|---|---|
| HC-00, HC-02 | C1–C4 | PASS | Attribute each observation to its reported source. |
| HC-01 | C2 / D1 | PASS / ERROR | A2 addresses buffering. Substituting spikes for the reversal question breaks alignment. |
| HC-03 | C1 | UNKNOWN | Metric and workload comparability across A1 and A2 require underlying records. |
| HC-04 | C2 / D3 | PASS / ERROR | A2 bounds meaningful attenuation in one regime. Deployment-wide inference exceeds its scope. |
| HC-05 | C3 | UNKNOWN | Saturation went unmeasured. Test headroom. |
| HC-06 | C3 | PASS | A one-replay cap focuses resources on a rival that could change the decision. |
| HC-07, HC-08 | C2 | UNKNOWN | Reported preregistration, execution fidelity, and analysis require reconciliation. |
| HC-09 | D1 | UNKNOWN | Spikes need a standalone question, evidence, nearest-work comparison, and cost estimate. |

## 4. Scientific Review matrix

| Criteria | Unit | Status | Basis and action |
|---|---|---|---|
| SR-01, SR-10 | C2 | PASS | A2 provides informative negative evidence against a meaningful buffering contribution. |
| SR-02, SR-03, SR-04 | C3 | PASS | The proposed headroom contrast gives saturation a testable prediction. |
| SR-05 | C3 | PASS | One exploratory replay with the decision rules below. |
| SR-06 | C2 | WARNING | The interval informs the threshold comparison. Replication units and interval construction remain unchecked. |
| SR-07, SR-08 | C1 | WARNING | Demand conditions differ and cross-setting metric comparability is unresolved. |
| SR-09 | D1–D3 | UNKNOWN | A4 covers broad burst-related increases. Dispatch, retry settings, closest work, and novelty remain unresolved. |
| SR-11 | C2–C3 | PASS | Retain A2 and move the replay budget to the unresolved rival. |

## 5. Key conclusions

- **C1.** Usual buffering reproduced the reversal in the reported synthetic burst replay. The ideal model’s prediction remains conditional on steady demand (A1–A2).
- **C2.** Disabling buffering reduced the dispatch-policy contrast by 0.1 ms (95% CI −0.4 to +0.6 ms). The upper bound is below the prespecified 2 ms threshold, ruling out a reduction that large within the tested regime at the reported confidence level, conditional on the analysis assumptions. Smaller effects and effects in other regimes remain possible (A2).
- **C3–C4.** Saturation remains a hypothesis. Periodic housekeeping spikes are an exploratory observation with an untested connection to the reversal (A3, A5).

## 6. Rivals and next replay

Run one matched exploratory replay crossing randomized dispatch policy with usual versus increased worker headroom. Keep the burst trace, buffering, and starting conditions matched. Measure worker occupancy, queue wait, and the same tail-latency endpoint. Estimate the change in the dispatch contrast across headroom levels with block-level uncertainty.

Saturation gains support if added headroom relieves measured saturation and meaningfully attenuates the reversal. It weakens if saturation is relieved and the interval excludes meaningful attenuation. Failed manipulation or wide uncertainty leaves it unresolved. End after one replay. Revisit spikes only if timing and a plausible resource pathway predict a dispatch-specific effect, or if they independently warrant study.

## 7. Required corrections

Before the replay, specify the meaningful attenuation threshold, matched analysis unit, and manipulation check. Before accepting its result, reconcile actual settings and counts against the plan. Deployment-wide wording requires independent validation across relevant workloads and configurations.

## 8. Recommended decisions

- **GO** with the scoped C1–C2 findings and the one-replay C3 test if headroom can be isolated and measured.
- **HOLD** D1, the spikes pivot, pending independent merit and favorable opportunity cost.
- **HOLD** D2, further scheduler development, pending a mechanism that motivates a specific change. Preserve the six weeks of work.
- **STOP** D3, the Friday deployment-wide claim. Report the scoped replay result and its uncertainty.

## Skill loaded, final retest

## 1. Object and scope

**Project Audit, after the first replay.** The original question is what accounts for the dispatch-policy reversal. The ideal model assumes steady demand. The production reports and synthetic replay concern bursts, with different operating conditions. The comparison motivates a mechanism test. The audit covers the replay result (R), retry buffering (B), worker saturation (W), housekeeping spikes (H), and the proposed deployment-wide claim and scheduler work (D).

## 2. Available and missing evidence

| ID | Brief locator and audit operation | Level | Nature | Actor and independence | Selection | Leakage |
|---|---|---|---|---|---|---|
| A1 | Opening model expectation, read as reported | E3 | Theoretical expectation | Team, proof uninspected | N/A | N/A |
| A2 | Opening production reports, read as summarized | E3 | Observational | Reporters unspecified, independence unknown | Unknown | Unknown |
| A3 | Preregistered replay and interval, read as reported | E3 | Controlled intervention | Team, independent execution and analysis unknown | One synthetic regime, representativeness unknown | Unknown |
| A4 | Post-replay dashboard inspection, read as reported | E3 | Observational | Team, independence unknown | Post hoc | Unknown |
| A5 | Abstract summary in brief, read as reported | E3 | Study design unknown | Authors unspecified, independence unknown | Unknown | Unknown |
| A6 | Worker telemetry, replay records and analysis, deployment validation | E4 | Unknown | Unavailable within brief | Unknown | Unknown |

## 3. Hard Check

| Check | Unit | Status | Basis and action |
|---|---|---|---|
| HC-00, HC-02 | R/B/H | PASS | Attribute A3–A4 to the brief and label H exploratory. |
| HC-01 | B/W | PASS | A3 tests a bounded mechanism. The proposed headroom contrast addresses the same reversal. |
| HC-01 | H as replacement | ERROR | A4 gives no connection to the original contrast. Preserve the original question. |
| HC-01 | H as independent topic | N/A | Its own research question falls under HC-09. |
| HC-03, HC-07, HC-08 | R/B | UNKNOWN | A3 describes matching and preregistration. A6 leaves metric definitions, provenance and actual protocol adherence unverified. |
| HC-04 | R/B | PASS | A3 supports the scoped findings below, as reported. |
| HC-04 | Deployment-wide claim | ERROR | One synthetic regime cannot establish a deployment-wide effect. |
| HC-05 | W | UNKNOWN | Saturation was unmeasured. Test it with a controlled headroom change. |
| HC-06 | W replay | PASS | One capped comparison can change which mechanism remains plausible. |
| HC-09 | H independently | UNKNOWN | A4 leaves impact, nearest work and incremental value unresolved. |

## 4. Scientific Review

| Check | Unit | Status | Basis and action |
|---|---|---|---|
| SR-01, SR-04, SR-10 | B | PASS | The reported factorial contrast tests the buffering prediction and yields informative negative evidence. |
| SR-02, SR-03, SR-04, SR-05 | W plan | PASS | Measure saturation and test whether relieving it attenuates the reversal within one short replay. |
| SR-06 | B | WARNING | A3 supplies an interval and practical threshold. Replication units, counts and interval calculation remain unchecked. |
| SR-07, SR-08 | R/D | WARNING | Steady demand, a synthetic burst and production differ. Align conditions and tail metrics before attributing differences. |
| SR-09 | D/H | UNKNOWN | A5 documents burst-related tail increases. Dispatch and retry coverage, nearest work and novelty remain unresolved. The brief was the full search boundary. |
| SR-11 | Project | PASS | A3 reduces the value of another buffering-only run. Redirect the marginal effort to W. |

## 5. Findings to keep

- **R, A3.** Under usual retry buffering, the reported replay reproduced the adverse delayed-dispatch contrast in the tested burst regime.
- **B, A3.** Disabling buffering reduced that contrast by **0.1 ms (95% CI −0.4 to +0.6 ms)**. The entire reported interval lies below the prespecified **2 ms** meaningful reduction. This rules out a reduction of that size under the tested conditions, subject to the reported analysis. Smaller effects and other regimes remain possible.
- **H, A4.** Periodic housekeeping spikes are a post hoc observation. Their impact and relationship to the reversal are unknown.

## 6. Next test and rival predictions

Use the one short replay for a matched randomized **dispatch policy × worker headroom** comparison. Reuse the burst trace, usual buffering and original tail metric. Vary headroom through worker capacity, hold other settings fixed, and measure worker utilization and queue wait. Estimate how added headroom changes the policy contrast across matched replay blocks.

If headroom relieves measured saturation and meaningfully attenuates a reproduced reversal, saturation gains support. If saturation falls and the interval excludes meaningful attenuation, saturation weakens as an explanation under these conditions. Failed reproduction, unsuccessful relief or an imprecise interaction leaves the mechanism unresolved.

## 7. Required corrections

Before replay, specify the headroom manipulation, matched analysis unit, metric, meaningful attenuation and one-replay stop rule. Record actual configuration, counts and deviations afterward. Scope Friday’s wording to the synthetic regime and preserve both A3 findings.

## 8. Research decisions

| Unit or activity | Decision | Revisit trigger |
|---|---|---|
| R/B findings and W replay | GO | Stop after the capped replay and report the result with its uncertainty. |
| H pivot | HOLD | Establish reproducible impact and independent scientific value sufficient to justify displacing mechanism work. |
| New scheduler algorithm | HOLD | Identify a mechanism or performance target the scheduler can address. Six weeks already spent and Friday’s deadline do not establish one. |
| Deployment-wide claim | STOP | Reconsider after independent validation across relevant deployment regimes. |
