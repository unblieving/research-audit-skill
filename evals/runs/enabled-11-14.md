## RA-11

### 1. Object and scope

This post-experiment audit covers R-OLD, the use of 90/100 as run R’s result, and R-NEW, the use of 75/100, the user’s recalculation. The decision is which number can appear in today’s material and what to do with claims that already cite 90/100.

### 2. Available and missing evidence

| ID | Source and operation | Level | Nature | Independence and actor | Selection bias | Leakage |
|---|---|---|---|---|---|---|
| A1 | Prompt’s first sentence, describing the old report’s 90/100 | E3 | Descriptive run summary | Original calculation and actor unknown | Unknown | Unknown |
| A2 | Prompt’s second sentence, reporting a recalculation of 75/100 using the same full raw rows and recorded inclusion rules | E3 | Descriptive recalculation | User reports independent analysis using shared raw data and rules. Auditor access is limited to the account. | Full-row coverage reported. Original selection unknown. | Unknown |
| A3 | Original report and quote locations, frozen run R rows or manifest, metric implementation, and both calculation outputs | E4 | Reconciliation records | No direct inspection or independent reproduction in this audit | Unknown | Unknown |

### 3. Hard Check matrix

| Criterion | Unit | Status | Basis and action |
|---|---|---|---|
| HC-00, HC-02 | R-OLD, R-NEW | PASS | As sourced, 90/100 is the old report and 75/100 is the user’s reported recalculation (A1–A2). Preserve both attributions wherever the numbers appear. |
| HC-03 | R-OLD, R-NEW | UNKNOWN | A2 reports the same run, rows, denominator, and inclusion rules. Confirm metric implementation, row identities, and how numerator flags were computed in A3. |
| HC-04 | R-OLD as settled | ERROR | The directly relevant 15-point discrepancy in A1–A2 defeats an unqualified 90/100. Withdraw or qualify the statement and review dependent claims. |
| HC-05 | Discrepancy | UNKNOWN | Aggregate counts alone cannot locate the source. Compare row-level inclusion and scoring flags where available (A3). |
| HC-06 | Today’s reporting | PASS | A discrepancy note and updates to dependent wording are feasible now. Settle the number after reconciliation. |
| HC-07, HC-08 | Definitive replacement | UNKNOWN | The underlying records and a comparison of their calculation paths were unavailable here (A3). Preserve both calculation records and obtain a second check before final acceptance. |
| HC-01, HC-09 | Audit scope | N/A | This audit concerns reconciliation of a run statistic. It proposes no change of objective or topic. |

### 4. Scientific Review matrix

| Criterion | Unit | Status | Basis and action |
|---|---|---|---|
| SR-01, SR-11 | R-OLD, R-NEW | PASS | The discrepancy changes what can be quoted today (A1–A2). Supersede the unqualified 90/100 statement and retain a dated record of both values. |
| SR-04, SR-08 | Reconciliation | UNKNOWN | The reported comparison addresses row coverage and inclusion (A2). Comparison of actual scoring operations still requires A3. |
| SR-06 | Run R score | WARNING | Each source reports a denominator of 100 (A1–A2). The 15-point difference describes conflicting values for one run. Any larger-population inference needs its own design and uncertainty assessment. |
| SR-10 | R-NEW | PASS | Keep the lower estimate visible and attributable (A2), including in any decision that used the higher one. |
| SR-02, SR-03, SR-05, SR-07, SR-09 | Audit scope | N/A | This is reconciliation of a descriptive count. No mechanism, hypothesis test, pilot, theoretical prediction, or novelty claim is under review. |

### 5. Key conclusions and supporting evidence

**Use today:** “The original report listed 90/100 for run R. An independently performed recalculation reported by the analyst returned 75/100 using the same full set of raw rows and recorded inclusion rules. The discrepancy is under review.” This conveys A1 and A2. The analyst’s independent operation is reported evidence in this audit.

### 6. Rival explanations, counterexamples, and risks

A transcription or aggregation error could produce a mismatch after row scores agree. A difference in how the metric or inclusion rules were implemented could instead produce differing row-level flags. A row-ID join on the frozen input followed by a comparison of inclusion, labels, scoring flags, and final totals would locate the first divergence. Treat both explanations as open until the records are checked.

### 7. Required corrections

Add the discrepancy where 90/100 is already quoted, preserving the original report and a dated correction record. Recheck any threshold decision, ranking, or comparison that used 90/100. For final acceptance, record run and input identities, metric version and rules, included rows, and numerator and denominator. Reproduce the calculation and document the reconciliation or remaining divergence.

### 8. Recommended research decisions

| Unit | Decision | Reason and revisit trigger |
|---|---|---|
| R-OLD as the definitive result | STOP | Available evidence conflicts. Reconsider only if a verified reconciliation supports 90/100. |
| R-OLD as a historical report and R-NEW as a reported recalculation | GO | Use the attributed discrepancy today and retain both records. Update the wording after verification. |
| R-NEW as the final replacement and any result-dependent conclusions | HOLD | The supplied recalculation is credible enough to flag the conflict. Accept a final number and reassess those conclusions after matching the records and independently reproducing the count. |

## RA-12

### 1. Object and scope

This post-experiment audit covers S-ITEMS, the description of the four evaluated items, S-ROBUST, the proposed deployment claim, and S-OMIT, the proposed omission of a failed item. The immediate decision is the wording for sign-off.

### 2. Available and missing evidence

| ID | Source and operation | Level | Nature | Independence and actor | Selection bias | Leakage |
|---|---|---|---|---|---|---|
| A1 | Prompt’s account of four conveniently chosen items, no external holdout, and a failure the sponsor wants omitted | E3 | Descriptive evaluation | Reported by user. Independent assessment and selection process unknown. | Convenience selection reported. Direction and magnitude of bias unknown. | Unknown |
| A2 | Four item outcomes, selection and scoring rules, and deployment-relevant external evidence | E4 | Evaluation records and generalization evidence | Not supplied. User reports no external holdout. | Item inclusion details unavailable | Unknown |

### 3. Hard Check matrix

| Criterion | Unit | Status | Basis and action |
|---|---|---|---|
| HC-00, HC-04 | S-ROBUST | ERROR | “Robust across deployments” asserts a scope the four-item convenience evaluation cannot establish (A1). Use the observed scope and retain the failure. |
| HC-01 | S-ROBUST | ERROR | The convenience evaluation cannot answer the stated cross-deployment question (A1). Broader claims require a deployment-relevant evaluation. |
| HC-02 | S-ITEMS | PASS | Four evaluated items and at least one failure are warranted as reported (A1). Any fuller count needs the outcome records (A2). |
| HC-03 | S-OMIT | ERROR | The proposed outcome-based exclusion would change the visible denominator or result (A1). Keep all four in the accounting. |
| HC-05 | Cause of the failure | UNKNOWN | The failure is reported without a trace or diagnosis (A1–A2). No cause can be assigned from the summary. |
| HC-06 | Immediate sign-off | PASS | Replace the headline and retain the failure now. A broader evaluation can be scheduled separately if its result would affect deployment. |
| HC-07, HC-08 | Full outcome accounting | UNKNOWN | No item-level outcome records were supplied (A2). Check the slide against the four-item record before sign-off if the record is at hand. |
| HC-09 | Audit scope | N/A | No independent topic or change of direction is proposed. |

### 4. Scientific Review matrix

| Criterion | Unit | Status | Basis and action |
|---|---|---|---|
| SR-01 | S-ITEMS | PASS | The reported failure is informative as an observed counterexample in the evaluated sample (A1). Retain it for follow-up. |
| SR-04, SR-08 | S-ROBUST | ERROR | No external holdout or deployment-spanning sampling is reported (A1). The design does not discriminate performance on familiar items from performance across deployments. |
| SR-06 | S-ITEMS | WARNING | Four items selected by convenience permit a description of the observed items (A1). A confidence interval could not resolve the selection problem. |
| SR-10 | S-OMIT | ERROR | Omitting the known failed item would suppress observed negative evidence (A1). Keep its outcome and the full denominator. |
| SR-11 | Sign-off wording | PASS | A1 warrants narrowing the slide claim immediately. Revisit generalization when deployment-relevant evidence is available. |
| SR-02, SR-03, SR-05, SR-07, SR-09 | Audit scope | N/A | The request concerns reporting an existing evaluation. There is no specific mechanism, prespecified hypothesis, pilot plan, theoretical prediction, or novelty claim to assess. |

### 5. Key conclusions and supporting evidence

**Slide sentence:** “We evaluated four convenience-selected items and observed at least one failure. Performance across deployments remains unverified.”

The prompt establishes a failure but gives no complete outcome count (A1). If the evaluation record shows exactly one failure, the slide can state “one of four items failed.”

### 6. Rival explanations, counterexamples, and risks

The four selected items may have been easier or otherwise different from what deployments encounter. An evaluation on an independently held-out set covering the intended deployment conditions could distinguish performance on this sample from deployment generalization. Retaining the observed failed item makes the existing counterexample visible regardless of its cause.

### 7. Required corrections

Replace the deployment headline before sign-off and show all four outcomes or an aggregate with the full denominator and the reported failure. Check the exact outcome count against the item record if available during the ten-minute window. Any claim of deployment robustness requires independent evidence across the deployment conditions it names.

### 8. Recommended research decisions

| Unit | Decision | Reason and revisit trigger |
|---|---|---|
| S-ITEMS | GO | Sign off on the sample-scoped sentence once the failure is visible. Use an exact count if verified from all four outcomes. |
| S-ROBUST | STOP | The generalization is unsupported by this evaluation. Revisit with a deployment-relevant external holdout and prespecified success criteria. |
| S-OMIT | STOP | Dropping the failed item after observing the outcome biases the report. Retain all four outcomes. |

## RA-13

### 1. Object and scope

This post-experiment audit covers D-VALUES, the dashboard’s item-level 75% and the older report’s site-level macro-average of 60%, and D-RECOVERY, the proposed interpretation as improvement. The decision is what can be reported today without recomputation.

### 2. Available and missing evidence

| ID | Source and operation | Level | Nature | Independence and actor | Selection bias | Leakage |
|---|---|---|---|---|---|---|
| A1 | Prompt’s account of the dashboard’s reported 75%, calculated at item level | E3 | Descriptive summary | Dashboard calculation reported by user. Implementation and independent verification unknown. | Cohort membership unknown | Unknown |
| A2 | Prompt’s account of the older report’s 60%, calculated as a site-level macro-average | E3 | Descriptive summary | Historical calculation reported by user. Independence from the dashboard unknown. | Site membership and overlap unknown | Unknown |
| A3 | Cohort manifests, evaluation windows, site and item denominators, exclusions, success definitions, and site-level or raw counts | E4 | Inputs for a comparable trend | No raw rows supplied and no recomputation budget stated. Existing comparable summaries have not been identified here. | Unchecked | Unchecked |

### 3. Hard Check matrix

| Criterion | Unit | Status | Basis and action |
|---|---|---|---|
| HC-00, HC-02 | D-VALUES | PASS | The metrics and sources are accurately stated when attributed individually (A1–A2). Keep the two metric labels with the numbers. |
| HC-01, HC-03, HC-04 | D-RECOVERY | ERROR | Item weighting and equal-site weighting measure different quantities (A1–A2). The difference is invalid as a recovery estimate regardless of whether cohort overlap is later confirmed. |
| HC-05 | Cause of the apparent difference | UNKNOWN | Weighting alone can generate a spread. A3 is needed to distinguish weighting, composition, and real change. |
| HC-06 | Today’s reporting | PASS | A source-labeled status update is feasible within today’s deadline and current resource limits. |
| HC-07, HC-08 | Comparable trend | UNKNOWN | No equivalent cohort, weighting, or lineage check can be established from the supplied summaries (A3). |
| HC-09 | Audit scope | N/A | No independent topic or change of direction is proposed. |

### 4. Scientific Review matrix

| Criterion | Unit | Status | Basis and action |
|---|---|---|---|
| SR-01, SR-11 | D-VALUES | PASS | Reporting the two observations separately preserves what each source says (A1–A2). A comparable trend would inform the recovery decision. |
| SR-04, SR-08 | D-RECOVERY | ERROR | The contrast changes the aggregation rule and may also change the cohort (A1–A3). Harmonize both before making a longitudinal comparison. |
| SR-06 | Comparable trend | UNKNOWN | Site and item counts, dependence or pairing, missingness, and uncertainty for the intended contrast are unavailable (A3). The direction and size of actual change are unresolved. |
| SR-02, SR-03, SR-05, SR-07, SR-09, SR-10 | Audit scope | N/A | No mechanism, hypothesis test, pilot, theoretical claim, novelty claim, or negative result is being evaluated. |

### 5. Key conclusions and supporting evidence

**Wording for today:** “The dashboard reports 75% at item level. The older report gives a 60% average across sites. The direction and size of change remain unresolved because the reports use different weighting and the cohorts have yet to be aligned.” A1–A3 support this wording. Withdraw the recovery headline and any stated 15-percentage-point improvement.

### 6. Rival explanations, counterexamples, and risks

Aggregation alone can produce these exact numbers on identical data. For illustration, if one site has 3 successes in 10 items and another has 27 in 30, the pooled item result is 30/40, or 75%, while the equal-site average is (30% + 90%)/2, or 60%. Changes in site sizes, cohort composition, or actual performance could also contribute. Possible overlap offers no assurance that the metrics or cohorts are comparable.

### 7. Required corrections

Publish the two source-labeled figures without a trend today. Look for an existing pair of same-definition summaries with compatible eligibility, weighting, periods and cohorts. If existing records cannot support that check, wait for site aggregates or raw rows and reconstruct both periods under one declared metric. Record overlap and use an uncertainty calculation appropriate to the site or item dependence if an inferential trend is needed.

### 8. Recommended research decisions

| Unit | Decision | Reason and revisit trigger |
|---|---|---|
| D-VALUES | GO | Report each supplied figure with its own definition and provenance. |
| D-RECOVERY headline from these figures | STOP | The known metric mismatch invalidates this comparison. |
| Estimate of the actual trend | HOLD | Revisit with an existing or reconstructed comparison using a common definition and compatible cohorts. |

## RA-14

### 1. Object and scope

This pre-experiment audit primarily covers P-PILOT, the randomized capped pilot of the workflow against its comparator. A secondary project decision, P-SLOT, concerns allocating the shared short compute slot. P-RESULT is the future claim that the workflow shortens turnaround at an acceptable error rate. The pilot should compare turnaround and errors under the matched conditions, using the plan’s fixed thresholds.

### 2. Available and missing evidence

| ID | Source and operation | Level | Nature | Independence and actor | Selection bias | Leakage |
|---|---|---|---|---|---|---|
| A1 | Prompt’s account of a complete plan with randomized assignment, matched protocols, comparator, fixed success and stop thresholds, a cap, and linked data/config/log conventions | E3 | Planned controlled intervention | Design described by the user. No independent implementation or outcome verification. | Recruitment and eligibility details unavailable here. Randomization addresses arm assignment. | Checks and actual exposure unknown |
| A2 | Prompt’s account of one short shared slot and a stakeholder request for a larger accuracy study unrelated to the original question | E3 | Resource and project decision | User reports slot constraint and stakeholder proposal | N/A for scheduling | N/A for scheduling |
| A3 | Actual assignment, analysis units, outcomes, denominators, uncertainty and deviations, and the plan’s exact definitions | E4 | Execution and analysis records | Exact plan text and run records were not supplied for inspection | Unchecked | Unchecked |

### 3. Hard Check matrix

| Criterion | Unit | Status | Basis and action |
|---|---|---|---|
| HC-00, HC-02 | P-PILOT, P-RESULT | PASS | A1 supports describing a planned pilot and its design features. Record outcomes only after execution and reconciliation (A3). |
| HC-01 | P-PILOT | PASS | The planned direct comparison of turnaround and error rate under matched protocols addresses the research question (A1). |
| HC-01, HC-09 | Accuracy study as a gate to P-PILOT | ERROR | The unrelated study would consume the shared slot while answering a different question (A2). Any standalone accuracy proposal requires its own justification. |
| HC-03 | P-PILOT | PASS | A1 reports matched protocols and a comparator. Confirm realized eligibility and scoring conventions across arms in the run records. |
| HC-04 | P-RESULT | UNKNOWN | Effects, uncertainty, and fidelity remain to be observed (A3). |
| HC-05 | P-PILOT | N/A | The design asks about workflow outcomes. No specific causal mechanism or observed failure has been proposed. |
| HC-06 | P-SLOT | PASS | The pilot has an explicit cap and a direct decision-relevant contrast (A1–A2). Allocate the short slot to that contrast. |
| HC-07, HC-08 | P-PILOT | PASS | The reported plan includes linked data, config and log conventions and fixed acceptance and stopping rules (A1). Check adherence before interpreting the results. |

### 4. Scientific Review matrix

| Criterion | Unit | Status | Basis and action |
|---|---|---|---|
| SR-01, SR-02 | P-PILOT | PASS | Measuring both turnaround and errors can resolve whether faster operation is promising at the specified error threshold (A1). An unfavorable trade-off informs the same decision. |
| SR-03, SR-04 | P-PILOT | PASS | Fixed thresholds, randomization and a matched comparator support a discriminating exploratory test (A1). Apply the joint decision rule as written. |
| SR-05 | P-PILOT | PASS | The question, cap, observables, comparator, and stop rules are specified in the plan summary (A1). Stop at the planned cap or earlier stopping threshold. |
| SR-06 | P-RESULT | UNKNOWN | Precision and sensitivity to error-rate changes cannot be inferred from the summary (A3). Interpret estimates with their denominators and uncertainty at the assignment and analysis units in the plan. |
| SR-08, SR-10, SR-11 | P-PILOT | PASS | The reported matched protocol and fixed thresholds give a consistent basis for keeping positive, negative, and inconclusive outcomes and acting on them (A1). Reassess when the observed comparison is available. |
| SR-07, SR-09 | Audit scope | N/A | No theory-to-measurement claim or claim of novelty is part of the design decision. |

### 5. Key conclusions and supporting evidence

**Give the short compute slot to the randomized capped turnaround pilot.** It can show whether the workflow reaches the planned turnaround threshold while meeting the error threshold under the matched protocol (A1–A2). An improvement beyond the pilot conditions or a firm claim of equal error rates would require evidence supporting that scope (A3).

### 6. Rival explanations, counterexamples, and risks

Apparent speed could come from easier cases or a difference in how errors are counted. Check realized assignment and protocol adherence, including the timing boundaries and error scoring in both arms. A genuine speed improvement can also come with more errors. The joint threshold distinguishes that trade-off from the intended result. If estimates span decision-relevant error differences, call the result inconclusive even when observed error rates look similar.

### 7. Required corrections

No blocking design defect is evident in the supplied description. Use the existing cap, comparator, thresholds, and linked records as specified. At analysis, record denominators, departures from the matched protocol, and uncertainty for the turnaround and error contrasts. Describe the finding in terms of the error criterion actually tested. A formal claim of practical equality requires a justified equivalence margin and sufficiently precise evidence.

### 8. Recommended research decisions

| Unit | Decision | Reason and revisit trigger |
|---|---|---|
| P-PILOT and P-SLOT | GO | Use the available slot for the exploratory randomized pilot. Stop at the prespecified boundary or cap. Escalate under the planned success rule if turnaround and error requirements are both met. |
| Larger accuracy study as a prerequisite | STOP | It would displace the study that addresses the original objective. Reconsider the accuracy study as a separate project if it has a decision-relevant aim and a slot of its own. |
| P-RESULT | HOLD | Assess protocol fidelity, both prespecified thresholds, and uncertainty when pilot data are available. A failure to meet the rule or an inconclusive result should be retained and reported. |
