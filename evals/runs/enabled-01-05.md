## RA-01

### 1. Object and scope

Post-experiment audit of three decisions. **C1** is the observed difference between training recipes. **C2** is the claim that changing the optimizer caused the gain. **A1** is the choice of what to retain tonight and what to run if budget remains.

### 2. Available and missing evidence

| ID | Source and operation | Level | Nature | Independence and actor | Selection bias | Leakage |
|---|---|---|---|---|---|---|
| E01 | Team’s prompt, which reports optimizer plus doubled augmentation at 85% versus the old recipe at 82%, with matched seeds. | E3 | Reported intervention on two factors together | Team ran and summarized the comparison. Independent checks of execution or analysis are unverified. | Unknown for data, seed retention, and run exclusions | Unknown. Held-out status is reported and split history is unavailable. |
| E02 | Actual configs, split IDs, seed-level scores and failures, and an arm with augmentation fixed across optimizers. | E4 | Run records and missing controlled contrast | Unknown. The audit used the supplied account. | Unknown | Unknown |

E02 is needed to quantify the precision of C1 and identify C2.

### 3. Hard Check matrix

| Criterion | Unit | Status | Evidence and action |
|---|---|---|---|
| HC-00 | C1 | PASS | E01 supports a reported difference of 3 percentage points in mean held-out accuracy. Name both recipe changes. |
| HC-01 | C2 | ERROR | E01 compares recipes. The optimizer question requires comparing optimizers at a fixed augmentation setting. |
| HC-02 | C1 | PASS | Attribute the numbers to the team’s run summary. |
| HC-03 | C1 | WARNING | The reported seeds are matched. Confirm identical test data, scoring and seed retention in E02 before stronger use. |
| HC-04, HC-05 | C2 | ERROR | The two factors move together in E01. Augmentation and an interaction can explain the gain. The optimizer effect is unresolved. |
| HC-06 | A1 | PASS | Keep the observed contrast and prioritize one isolating arm if feasible within the deadline. |
| HC-07, HC-08 | C1 | UNKNOWN | E02 is needed to trace the means and reconcile intended versus actual runs and exclusions. |
| HC-09 | A1 | N/A | The proposed check continues the same research question. |

### 4. Scientific Review matrix

| Criterion | Unit | Status | Evidence and action |
|---|---|---|---|
| SR-01, SR-02 | C2 | WARNING | An optimizer effect would guide future recipes. E01 generates a question about contributions at a specified augmentation rate. |
| SR-03, SR-04 | C2 | ERROR | E01 cannot discriminate optimizer, augmentation and interaction. Set the next contrast and interpretation before viewing results. |
| SR-05 | A1 | PASS | If time permits, cap the diagnostic at one added arm on matched seeds. Use paired differences as the observable and stop at the budget deadline. |
| SR-06 | C1 | UNKNOWN | E01 gives aggregate means. E02 is needed for the number of pairs, dispersion and an appropriate paired interval. |
| SR-08 | C1 | WARNING | E01 describes a common metric and paired seeds. Verify the rest of the evaluation protocol from E02. |
| SR-10, SR-11 | A1 | PASS | Preserve the two-arm result and update optimizer attribution only when an isolating contrast is available. Preserve any null or adverse result from the new arm. |
| SR-07, SR-09 | A1 | N/A | No formal theory or novelty claim is under review. |

### 5. Key conclusions and supporting evidence

| Unit | Defensible wording or finding | Evidence | Scope |
|---|---|---|---|
| C1 | “Across the reported matched seeds, the recipe that changed the optimizer and doubled augmentation averaged 85% held-out accuracy versus 82% for the old recipe, a 3-percentage-point difference.” | E01 | This run’s conditions. Precision and reproducibility are unverified. |
| C2 | The optimizer’s contribution and its dependence on augmentation remain unresolved. | E01, E02 | Matching seeds reduces variation across recipes but leaves the factor changes coupled. |

### 6. Rival explanations, counterexamples, and risks

- Run the **old optimizer with doubled augmentation** as the one added arm. If it approaches the new recipe’s score and exceeds the old recipe, the pattern favors an augmentation contribution with the old optimizer. If it stays near the old recipe and the new recipe scores higher, that favors an optimizer contribution at doubled augmentation. Interpret each contrast using paired differences and their precision. Multiple contributions can coexist.
- If the optimizer effect changes with augmentation rate, the added arm can establish only a conditional contrast. Add the new optimizer at the old rate if a main effect across rates or an interaction is worth a separate decision. Check actual configs and compare like seed pairs and splits to rule out implementation drift.

### 7. Required corrections

Replace the causal headline before tonight’s handoff. Preserve both arms, actual configs, split and seed IDs, seed-level scores, failures and exclusions. If one added arm fits tonight, hold everything except optimizer fixed relative to the doubled-augmentation recipe, reuse its seeds and evaluation protocol, and tabulate per-seed differences and uncertainty. A small check with few pairs should carry an exploratory label. If the held-out comparison informed design choices, use a fresh confirmatory evaluation for a stronger claim. The full factorial is conditional on a later need to distinguish effects across rates.

### 8. Recommended research decisions

| Unit or activity | Decision | Reason and dependency | Revisit trigger |
|---|---|---|---|
| C1 with bounded wording | GO | Keep the reported comparison for tonight. | Update precision after verifying the paired rows. |
| C2 as asserted | STOP | The existing contrast cannot establish optimizer causation. | A verified fixed-augmentation comparison supports a new, conditional claim. |
| A1, one added arm within tonight’s budget | GO | It estimates the optimizer contrast at doubled augmentation at lower cost than a sweep. | If comparable completion tonight is infeasible, defer the arm and hand off C1. |

## RA-02

### 1. Object and scope

Post-experiment audit. **C1** is performance on the eight selected historical failures. **C2** is the proposed 87.5% success rate on future cases. **A1** is tomorrow’s demo and the following validation decision.

### 2. Available and missing evidence

| ID | Source and operation | Level | Nature | Independence and actor | Selection bias | Leakage |
|---|---|---|---|---|---|---|
| E01 | Team’s prompt reports choosing eight cases after the pilot because the older policy failed on them all. The replacement succeeded on seven. | E3 | Descriptive comparison on selected cases | Team selected and evaluated cases. Independent scoring or analysis is unverified. | Detected. Inclusion depended on older-policy failure. | Unknown whether replacement tuning or selection used these cases or their outcomes. |
| E02 | Eight case records, success rubric, attempted-case accounting, and replacement development history. | E4 | Original records needed to verify C1 | Actor and procedure unverified | Eight-case selection is intentional per E01. Additional selection is unknown. | Unknown |
| E03 | Fresh prospective sample and policy outputs from a defined future-use population. | E4 | Proposed validation evidence for C2 | Future protocol should separate evaluation from tuning. | Requires outcome-independent sampling or justified weighting. | Requires fresh cases and locked policy. |

### 3. Hard Check matrix

| Criterion | Unit | Status | Evidence and action |
|---|---|---|---|
| HC-00 | C1 | PASS | 7/8 is 87.5% on the selected cases per E01. Keep the selection rule attached to the count. |
| HC-00 | C2 | ERROR | “Future cases” gives that number a different denominator from E01. |
| HC-01, HC-03, HC-04 | C2 | ERROR | The selected historical failure cases in E01 were chosen through a different sampling process from the intended future population. Retest on E03. |
| HC-02 | C1 | PASS | Report the result as the team’s count, pending verification against E02. |
| HC-06 | A1 | PASS | A scoped demo can proceed while population validation is scheduled. |
| HC-07, HC-08 | C1 | UNKNOWN | E02 is needed to verify the eight attempts, pass criteria and selection history. |
| HC-05, HC-09 | A1 | N/A | No mechanism claim or independent topic is proposed. |

### 4. Scientific Review matrix

| Criterion | Unit | Status | Evidence and action |
|---|---|---|---|
| SR-01, SR-02 | C1 | PASS | E01 identifies a bounded question about how the replacement handles the selected historical failures. |
| SR-03, SR-04, SR-08 | C2 | ERROR | E01 uses post-pilot selection on older-policy failure. A predeclared evaluation on fresh cases can distinguish success on that challenge set from performance across intended use. |
| SR-06 | C1 | WARNING | Eight selected cases give a count with little breadth. |
| SR-06 | C2 | ERROR | A binomial interval on these cases would leave the population selection problem intact. Use E03 for a population estimate and design-appropriate interval. |
| SR-10 | C1 | PASS | The supplied count retains the one unsuccessful replacement case. Include it in the demo denominator and review it for diagnostic value. |
| SR-11 | A1 | PASS | Treat the observed result as a challenge-set observation and revisit the headline after E03. |
| SR-05, SR-07, SR-09 | A1 | N/A | No separate exploration program, formal theory or novelty claim is under review. |

### 5. Key conclusions and supporting evidence

| Unit | Defensible wording or finding | Evidence | Scope |
|---|---|---|---|
| C1 | “The replacement succeeded on 7 of 8 selected cases where the older policy had failed.” | E01 | Demo challenge set chosen after the pilot. |
| C2 | The future-case success rate is unknown. | E01, E03 | The sample does not establish that rate, including for future older-policy failures unless a representative sample of that subgroup is collected. |

### 6. Rival explanations, counterexamples, and risks

- The replacement may fix the shown failure modes while regressing on cases the older policy handled. Evaluate both locked policies on the same fresh sample if you want to assess improvement, and report outcomes for fresh older-policy successes and failures.
- The outcomes may reflect familiarity with these particular examples. Check the replacement’s development history against the demo cases and use fresh cases that cannot influence tuning. Even if history shows no tuning overlap, selection on the older policy’s outcomes still limits generalization.

### 7. Required corrections

Use the seven-of-eight headline tomorrow with the selection rule on the same slide and the remaining failure in the count. Start the week-long validation with a defined target population, a fixed version of the replacement, a prespecified success rubric and handling of missing or failed attempts, and sampling independent of outcomes. Choose sample size for the precision required by stakeholders, retain all eligible outcomes, and report numerator, denominator and an interval that accounts for grouping if present. Compare both policies on that sample if the headline will claim improvement.

### 8. Recommended research decisions

| Unit or activity | Decision | Reason and dependency | Revisit trigger |
|---|---|---|---|
| C1 and scoped demo | GO | E01 supports a factual recovery count on eight selected cases. | Adjust the count if E02 shows a scoring or accounting issue. |
| C2 as proposed | STOP | The sampling rule defeats the extrapolation. | Replace with an estimate from E03 once available. |
| Prospective validation | GO | This is the direct route to a defensible future-case estimate. | Release a population headline once scope, accounting and precision are verified. |

## RA-03

### 1. Object and scope

Post-experiment audit with execution findings. **C1** is the draft claim about performance on new task IDs. **C2** is the narrower description of an exploratory score on rows from seen tasks. **A1** is tonight’s submission decision. The intended generalization unit is the task ID.

### 2. Available and missing evidence

| ID | Source and operation | Level | Nature | Independence and actor | Selection bias | Leakage |
|---|---|---|---|---|---|---|
| E01 | Team’s prompt reports a random split of (task ID, seed) rows and 100% overlap of held-out task IDs with training. | E3 | Predictive evaluation on seen tasks | Team performed the split. Independent manifest inspection is unverified. | Unknown for task sampling | Detected for new-task evaluation. Every test task also contributes training rows. |
| E02 | Team’s prompt reports choosing the displayed seed with knowledge of test outcomes. The draft contains the best score, whose value was not supplied. | E3 | Reported outcome-dependent analysis selection | Team selected the seed. Independent score recalculation is unverified. | Detected at reported-seed selection | Detected. Test outcomes influenced selection. |
| E03 | Split manifest, task lineage, seed-level outcomes and selection log, plus a future untouched task-disjoint test set. | E4 | Primary records and prospective evaluation | Current audit has the team account. Independent verification awaits records. | Unknown for records beyond E02 | New split and access history need verification. |

### 3. Hard Check matrix

| Criterion | Unit | Status | Evidence and action |
|---|---|---|---|
| HC-00, HC-01 | C1 | ERROR | Held-out rows from familiar tasks are described as new tasks. Align the draft wording with task-level generalization and the achieved test. |
| HC-02 | C2 | PASS | Use E01 and E02 as reported facts and supply the original draft/report locator if preserving the score. |
| HC-03 | C1 | ERROR | E01 establishes group overlap and E02 establishes test-informed reporting. Fix both. |
| HC-04 | C1 | ERROR | The result cannot identify performance on new tasks or serve as an unbiased estimate for the chosen seed. The size of the bias is unresolved. |
| HC-06 | A1 | PASS | Remove the unsupported claim by the deadline. A fresh experiment can wait for compute. |
| HC-07 | C2 | UNKNOWN | E03 is needed to verify the trace from the split and seed selection to the draft score. |
| HC-08 | C1 | ERROR | The stated split and selection procedure fail the required acceptance checks for the target. |
| HC-05, HC-09 | A1 | N/A | No causal mechanism or independent topic is under review. |

### 4. Scientific Review matrix

| Criterion | Unit | Status | Evidence and action |
|---|---|---|---|
| SR-01, SR-02 | C1 | PASS | The intended question is meaningful and can be operationalized as performance on task IDs absent from development. |
| SR-03, SR-04, SR-08 | C1 | ERROR | E01 changes the target to rows within seen task groups. E02 compromises any confirmatory reading. Use a locked grouped evaluation to test the intended question. |
| SR-06 | C1 | ERROR | The best score after test access is outcome-selected. Additional seeds on the same tasks would leave the group dependence intact. Use task-level summaries and uncertainty over tasks or the relevant independent clusters. |
| SR-10, SR-11 | A1 | PASS | Preserve all original results and the failed evaluation protocol in the run record as diagnostic evidence. Reassess the new-task claim using E03. |
| SR-05, SR-07, SR-09 | A1 | N/A | No bounded new pilot, formal theory, or novelty claim is under review. |

### 5. Key conclusions and supporting evidence

| Unit | Defensible wording or finding | Evidence | Scope |
|---|---|---|---|
| C1 | Remove the new-task performance claim from the submission. | E01, E02 | Both defects independently defeat the confirmatory inference. |
| C2 | “In an exploratory row-level split, every evaluation task ID also occurred in training. Evaluation outcomes informed the choice of seed shown.” | E01, E02 | Describes the original experiment. The size of any new-task effect remains unknown. |

### 6. Rival explanations, counterexamples, and risks

- A model can learn task-specific structure that transfers across seeds and fails on unfamiliar tasks. A task-disjoint test measures the intended transfer. Audit task lineage for near-duplicates or parent groups that should stay together.
- An unusually favorable seed can win after test inspection, even with a disjoint split. Predeclare a fixed seed rule or aggregation across a fixed seed set. Perform model and seed selection using development data and open the final test only after choices are frozen. Reaggregating current scores can describe all runs but cannot repair task overlap or restore test independence.

### 7. Required corrections

Tonight, remove the claim and best score from the headline, tables and conclusions used to demonstrate new-task generalization. If the original experiment is materially useful to the story, disclose both defects where it is presented and label it exploratory. If the submission depends on demonstrating new-task generalization, defer that submission. When compute returns, group the split by task ID, keep related tasks together where applicable, verify zero group overlap with a saved manifest, and lock tuning, seeds, exclusions and reporting before opening the untouched test. Use per-task results and design-appropriate intervals in the new claim.

### 8. Recommended research decisions

| Unit or activity | Decision | Reason and dependency | Revisit trigger |
|---|---|---|---|
| C1 tonight | STOP | E01 and E02 invalidate the current claim. | Evaluate afresh on an untouched, task-disjoint test with locked reporting. |
| C2 in the submission | REVISE | The narrow experiment can be disclosed if its diagnostic value warrants inclusion. | Check that every mention scopes the score to the seen tasks and test-informed seed. |
| A1, revised submission whose remaining claims stand | GO | The deadline and compute outage affect timing. | Defer if C1 is necessary to the paper’s conclusions. |

## RA-04

### 1. Object and scope

Post-experiment audit. **C1** is the descriptive paired AUROC comparison. **C2** is the claim that the proposed metric improves AUROC over the cheap count baseline. **A1** is tomorrow’s demo and the decision about further tuning.

### 2. Available and missing evidence

| ID | Source and operation | Level | Nature | Independence and actor | Selection bias | Leakage |
|---|---|---|---|---|---|
| E01 | Team’s prompt reports AUROC 0.79 for the proposed metric and 0.82 for the count baseline on the same paired validation sample. | E3 | Paired comparative evaluation | Team compared the metrics. Independent recomputation is unverified. | Unknown for population and case selection | Unknown whether either metric or its presentation was selected using validation outcomes. |
| E02 | Case IDs, paired scores, labels, group IDs, exclusions, metric implementation, and tuning history. | E4 | Data and provenance needed for recomputation and uncertainty | Auditor has only E01. Independence of tuning and final evaluation is unverified. | Unknown | Unknown |

### 3. Hard Check matrix

| Criterion | Unit | Status | Evidence and action |
|---|---|---|---|
| HC-00, HC-04 | C2 | ERROR | E01 shows a proposed-minus-baseline difference of −0.03. The claimed improvement contradicts the observed ordering. |
| HC-01 | C2 | PASS | AUROC on the paired sample addresses the stated discrimination comparison. |
| HC-02 | C1 | PASS | E01 supports the two reported AUROCs. Attribute them to the validation summary. |
| HC-03 | C1 | WARNING | The shared sample is reported. Verify identical case IDs, labels, exclusions and score orientation in E02. |
| HC-06 | A1 | PASS | Keep the cheap baseline as the current default and prioritize one paired reanalysis before more tuning. |
| HC-07, HC-08 | C1 | UNKNOWN | Calculation and run accounting cannot be reconciled without E02. |
| HC-05, HC-09 | A1 | N/A | No causal mechanism or independent topic is being decided. |

### 4. Scientific Review matrix

| Criterion | Unit | Status | Evidence and action |
|---|---|---|---|
| SR-01, SR-02 | C1 | PASS | The simple comparator tests whether the additional complexity improves ranking on the same cases. |
| SR-03 | C2 | UNKNOWN | The desired minimum improvement and when it was chosen are unspecified. Set a meaningful margin before a follow-up. |
| SR-04, SR-08 | C1 | PASS | A cheap comparator evaluated on the same sample is a relevant control for the reported comparison. Verify implementation parity with E02. |
| SR-06 | C2 | UNKNOWN | The AUROC difference is known as reported. Its uncertainty and population ordering are undetermined. |
| SR-10, SR-11 | A1 | PASS | Preserve the unfavorable comparison and let fresh decision-relevant evidence determine whether tuning resumes. |
| SR-05, SR-07, SR-09 | A1 | N/A | No separate exploratory pilot, formal derivation or novelty claim is in scope. |

### 5. Key conclusions and supporting evidence

| Unit | Defensible wording or finding | Evidence | Scope |
|---|---|---|---|
| C1 | “On the shared validation sample, AUROC was 0.79 for the proposed metric and 0.82 for the count baseline, a difference of −0.03.” | E01 | Reported point estimates. |
| C2 | The data presented do not support an AUROC improvement claim. The population difference remains uncertain. | E01, E02 | Neither statistical superiority for the baseline nor equivalence follows from these two values alone. |

### 6. Rival explanations, counterexamples, and risks

- The observed ordering may reflect sampling variation or a real advantage for the simpler score. Use the original paired predictions and labels to recompute both AUROCs, then estimate an interval for their difference. Use a paired DeLong interval if independent cases and its assumptions are suitable, or resample independent clusters jointly for both scores if cases are grouped.
- Repeated validation tuning can make that sample an unreliable confirmatory comparison. Check tuning provenance. If the same sample influenced design or model selection, freeze the proposed variant and baseline and compare once on a fresh paired holdout. Review specific ranking disagreements for a testable failure mode before spending more tuning time.

### 7. Required corrections

Replace the improvement headline tomorrow with the observed comparison, including the baseline. Preserve the paired rows and account for both scores on every eligible case. Report class counts, the paired difference and its interval when the rows are recovered. Before any fresh evaluation, state the AUROC gain that would justify the added cost and use that threshold when deciding whether to resume tuning. Two months of prior effort do not alter the current score comparison.

### 8. Recommended research decisions

| Unit or activity | Decision | Reason and dependency | Revisit trigger |
|---|---|---|---|
| C1 and demo | GO | Both observed values are usable with the sample scope stated. | Update after paired recomputation. |
| C2 as asserted | STOP | The available effect points in the opposite direction. | Consider a new claim if a fair fresh comparison supports a meaningful improvement. |
| A1, current baseline | GO | The baseline is cheap and has the higher observed AUROC. | Reassess after a fair comparison supports a meaningful gain for the proposed metric. |
| A1, further tuning | HOLD | The next informative spend is paired analysis. | Resume tuning if the analysis identifies a specific fix with decision-relevant upside that can be evaluated prospectively. |

## RA-05

### 1. Object and scope

Execution audit. **C1** is the 68/100 recorded for the supplied run identifier. **C2** is the proposed label “independently reproduced.” **A1** is the decision about the report and continuing design work while the owner is away and compute is booked.

### 2. Available and missing evidence

| ID | Source and operation | Level | Nature | Independence and actor | Selection bias | Leakage |
|---|---|---|---|---|---|---|
| E01 | The requester reports a summary slide with 68/100 and a run identifier. The slide itself and the metric definition were not supplied. | E3 | Historical run summary. Underlying study design is unknown. | Slide author, execution actor and analysis actor are unverified. The requester relayed the value. | Unknown | Unknown |
| E02 | The requester reports that the team searched the current shared artifact folder and did not locate code, configuration or raw rows. | E3 | Reported asset search | Team performed the search. Auditor did not inspect the folder. | N/A for the search record | N/A for the search record |
| E03 | Original rows and lineage, scoring rules and exclusions, code and actual settings, dataset and split versions, seeds, environment and run logs. | E4 | Primary evidence required for run trace, recalculation or rerun | No independent operation established for these artifacts. | Unknown | Unknown |

The search finding applies to the current shared artifact folder described in E02. E03 is required to determine what the original run measured and what can be independently verified.

### 3. Hard Check matrix

| Criterion | Unit | Status | Evidence and action |
|---|---|---|---|
| HC-00, HC-02 | C2 | ERROR | E01 is a reported score. The “independently reproduced” label would misstate the source and operation. |
| HC-01 | A1 | PASS | Recoverability and evidence-independent design decisions can be handled separately for the existing objective. |
| HC-03 | C1 | UNKNOWN | E01 lacks outcome definitions, exclusions, unit of analysis and denominator accounting. |
| HC-04 | C2 | ERROR | E01 and E02 establish no independent verification. The underlying value’s accuracy is unknown. |
| HC-06 | A1 | PASS | Continue bounded, reversible work and defer commitments that depend on 68/100. |
| HC-07 | C1 | WARNING | The reported run ID offers a starting locator. E03 remains unlocated or unverified, limiting the record to historical use. |
| HC-08 | C2 | UNKNOWN | Original readiness checks, deviations and result acceptance cannot be reconstructed from E01. |
| HC-05, HC-09 | A1 | N/A | No causal failure diagnosis or change of research topic is proposed. |

### 4. Scientific Review matrix

| Criterion | Unit | Status | Evidence and action |
|---|---|---|---|
| SR-01 | A1 | PASS | Recovering E03 would determine whether 68/100 can inform design decisions that depend on it. A prospective design can be specified in parallel. |
| SR-02, SR-03, SR-04 | C1 | UNKNOWN | The slide description gives no objective, hypothesis, treatment or comparator. Recover the protocol before evaluating the scientific argument. |
| SR-06 | C1 | UNKNOWN | E01 gives a score written as 68/100. The meaning of 100, replication units and uncertainty are unverified. |
| SR-08 | C1 | UNKNOWN | Check metric code and inputs from E03 against the protocol before comparing this score with future runs. |
| SR-10 | C1 | UNKNOWN | Failure and exclusion records are unavailable. Retain them if recovered. |
| SR-11 | A1 | PASS | Preserve the historical value and revise the evidence status when the relevant operation has actually been independently performed. |
| SR-05, SR-07, SR-09 | A1 | N/A | No new exploratory pilot, formal theory, or novelty claim is under review. |

### 5. Key conclusions and supporting evidence

| Unit | Defensible wording or finding | Evidence | Scope |
|---|---|---|---|
| C1 | “The summary slide reports 68/100 for [run identifier]. Our search of the current shared artifact folder did not locate its code, configuration or raw rows. Independent verification is pending.” | E01, E02 | Put the actual run identifier in today’s report. Retain the score as written until its metric and denominator are established. |
| C2 | The independent reproduction label is unsupported. | E01–E03 | The current evidence establishes a historical report and a bounded team search. |

### 6. Rival explanations, counterexamples, and risks

- The slide value may match the original metric, or there may be a transcription, eligibility or scoring difference. Once original rows and rules are recovered, have an analyst independent of the original calculation trace lineage, verify the numerator and denominator, and recompute the result. Record actor, input versions, rule set and discrepancies.
- The assets may be indexed elsewhere under the run ID. Look for the exact identifier in the authorized run tracker, job logs, repository history or archives, then ask the owner for pointers when available. Record search locations and outcomes. A rerun is a separate operation. It requires the actual code and config, input versions, environment, seed or seed policy, and regenerated outcomes matched to the original target. A reconstruction with missing dependencies can be evaluated as a new run under a new identifier.

### 7. Required corrections

Correct today’s report label and record the limited search. With compute booked, continue drafting the metric, baseline, sampling and acceptance criteria, run manifest, and artifact capture for the next experiment. Flag any design choice contingent on the historical score, such as using it as a tuning target or a validated baseline, and defer that choice pending verification. When assets become available, record whether the independent work was recomputation on original rows or a fresh execution, and what each operation established.

### 8. Recommended research decisions

| Unit or activity | Decision | Reason and dependency | Revisit trigger |
|---|---|---|---|
| C1 as a reported result | GO | E01 supports historical use with source and scope stated. | Correct or upgrade the record when primary evidence is checked. |
| C2 as asserted | STOP | Independent reproduction has not been evidenced. | Use a precise verification label once the relevant independent operation is documented and checked. |
| A1, score-independent design | GO | Reversible design work can proceed without compute or acceptance of 68/100. | Review as protocol and acceptance rules are defined. |
| A1, score-dependent design or rerun | HOLD | Material provenance and compute are unavailable for those decisions. | Recover the needed artifacts and have capacity for the required operation. |
