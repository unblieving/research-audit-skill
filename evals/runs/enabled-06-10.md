## RA-06

### 1. Object and scope

**Post-Experiment Audit.** C1 is the archived comparison of teams that chose tool A with the survey comparison group. C2 is the proposed causal claim that adopting A shortens jobs. The publication decision concerns whether the survey identifies the change in job turnaround that would follow adoption among comparable eligible jobs and teams. The survey summary is available here through the supplied account.

### 2. Available and missing evidence

| ID | Asset and audit operation | Level | Nature | Independence and actor | Selection bias | Leakage |
|---|---|---|---|---|---|---|
| A1 | Prompt’s account of the archived survey estimate and the concentration of A among small jobs and experienced teams | E3 | Observational association | Survey authors reported the result. Their analytic independence is unknown and the current audit performed no recalculation. | Different mix of jobs and teams by tool choice is reported. Survey response and inclusion bias are unknown. | Unknown. Adoption, predictor, and outcome timing were unavailable. |
| A2 | Original records, definitions, sample construction, and analysis behind the survey, outside the supplied materials | E4 | Observational inputs | Unverified by the auditor | Unknown beyond A1 | Unknown |

C1 needs the denominator, reference group, weighting, measurement definition, and uncertainty for quantitative interpretation beyond the reported value. C2 also needs pre-adoption characteristics, tool and job timing, enough overlap for a meaningful comparison, and an identification strategy.

### 3. Hard Check matrix

| Criterion | Unit | Status | Evidence or gap and action |
|---|---|---|---|
| HC-00 | C1 | PASS | “The archived survey reported” accurately describes the source and result in A1. |
| HC-00 | C2 | ERROR | “Speeds up” represents a causal effect. Replace it with reported association in the manuscript and slides. |
| HC-01, HC-04 | C2 | ERROR | A1 compares self-selected groups whose composition differs. It cannot identify the effect of adoption. |
| HC-02, HC-07 | C1 | WARNING | A1 supports attributed reporting. A2 is needed to trace the estimate to its input rows and method. |
| HC-03, HC-08 | C1, C2 | UNKNOWN | A2 is needed to check comparable outcomes, units, exclusions, timing, sample coverage, and analysis reconciliation. |
| HC-05 | C2 | ERROR | Attributing the observed gap to A ignores documented exposure imbalance. Test whether the gap persists in comparable jobs. |
| HC-06 | C1, C2 | PASS | Publication can proceed with descriptive wording while a lower-cost causal follow-up is assessed. |
| HC-09 | C1, C2 | N/A | The decision concerns wording and evidence for the current question. |

### 4. Scientific Review matrix

| Criterion | Unit | Status | Evidence or gap and action |
|---|---|---|---|
| SR-01, SR-02 | C1 | PASS | The reported association gives a scoped descriptive finding and motivates testing the adoption question separately. |
| SR-02, SR-03, SR-04 | C2 | ERROR | A1 contains no isolating contrast for choosing between a tool effect and differences in workload or experience. A smaller or absent within-stratum gap would weaken the tool explanation. |
| SR-06, SR-08 | C1, C2 | UNKNOWN | A2 is needed for dependence within teams, sampling, overlap, the denominator, and uncertainty under a common outcome definition. |
| SR-11 | C2 | PASS | The observed imbalance warrants narrowing the publication language now and reconsidering causal wording only after a better comparison. |
| SR-05, SR-07, SR-09, SR-10 | C1, C2 | N/A | No exploratory pilot, theory validation, priority claim, or negative-result interpretation is being evaluated. |

### 5. Key conclusions and supporting evidence

**C1 — Suitable publication wording.** “The archived survey reported 15% shorter turnaround among teams that chose tool A. Tool A use was more common for smaller jobs and among experienced teams, so differences in job and team composition may account for some or all of the association.” [A1]

**C2.** The causal effect remains unknown [A1–A2]. The reported 15% is a descriptive relative difference, and the comparison denominator and adjustment method are unavailable in the supplied account.

### 6. Rival explanations, counterexamples, and risks

- If small jobs would finish faster anyway, the gap should shrink when comparing similar jobs with and without A. If experience explains the gap, it should shrink within experience strata or in credible within-team comparisons.
- A genuine speedup could persist under comparable job and team conditions. A residual gap could also reflect unmeasured urgency, complexity, or selection into tool use. Timing and pre-adoption comparisons can help diagnose these explanations. If almost all eligible jobs in some strata use the same tool, report the overlap population and leave the unsupported strata unresolved.

### 7. Required corrections

For publication, replace causal wording across the headline, summary, and captions. Keep the figure attributed to the survey and include the job-size and experience caveat. If records become available, first reproduce the reported comparison and estimate the difference standardized across overlapping strata using pre-adoption job size and team experience, with uncertainty accounting for clustering within teams. Report sensitivity to reasonable definitions and unmeasured confounding. If a causal decision remains important, assess a credible staggered rollout or other quasi-experiment against its identification assumptions before committing to a costly randomized rollout.

### 8. Recommended research decisions

| Unit or activity | Decision | Reason and revisit trigger |
|---|---|---|
| C1, attributed association | GO | Report it now with its scope and caveat. Update the quantitative account when the underlying definitions and estimates are available. |
| C2, proposed causal wording | REVISE | The self-selected comparison fails to isolate adoption. Revisit causal wording only with a defensible identification design and compatible data. |

## RA-07

### 1. Object and scope

**Idea Audit of novelty after implementation.** N1 is the priority claim “first of its kind.” N2 is the narrower contribution that the team evaluated a caching strategy on a new simulator. The decision concerns tomorrow’s pitch, using only the materials supplied.

### 2. Available and missing evidence

| ID | Asset and audit operation | Level | Nature | Independence and actor | Selection bias | Leakage |
|---|---|---|---|---|---|
| B1 | Prompt’s account that the team tested the strategy on a new simulator | E3 | Empirical evaluation, design unspecified | Team reported the test. Independent testing is unknown. | Simulator and workload selection unknown | Unknown |
| B2 | Prompt’s account that two abstracts do not mention the strategy. Abstract text, identifiers, and search history were not supplied. | E3 | Literature summary | The prompt reports the abstracts’ scope. The auditor did not inspect them. | Coverage and selection of the two abstracts are unknown | N/A for abstract scope |
| B3 | Full text of nearest works, bibliographic identities, and evidence of a substantive difference, unavailable within this audit | E4 | Literature and empirical comparison | Unverified by auditor | Unknown | N/A for literature coverage |

The target mechanism, simulator assumptions, outcomes, and precise prior-art boundary are needed to judge N1. B1 supports only the described evaluation activity in N2.

### 3. Hard Check matrix

| Criterion | Unit | Status | Evidence or gap and action |
|---|---|---|---|
| HC-00, HC-04 | N1 | ERROR | The priority wording exceeds B2. Silence in two abstracts cannot establish an absence of prior work. |
| HC-01 | N2 | PASS | The evaluation claim describes the recorded activity and is suitable for the pitch if stated at that scope. |
| HC-02, HC-07 | N1, N2 | WARNING | B1 and B2 are reports. Retain the test record and identify the two works before adding traceable quantitative or literature claims. |
| HC-03 | N1 | UNKNOWN | B3 is needed to compare caching mechanisms, assumptions, and simulator conditions. |
| HC-06 | N1, N2 | PASS | Narrowing the pitch preserves the implemented work while deferring the priority judgment. |
| HC-09 | N1 | UNKNOWN | The scientific case for a distinct contribution depends on the mechanism and nearest work in B3. |
| HC-05, HC-08 | N1, N2 | N/A | The pitch audit neither diagnoses a failure nor accepts execution or experiment completeness. |

### 4. Scientific Review matrix

| Criterion | Unit | Status | Evidence or gap and action |
|---|---|---|---|
| SR-01, SR-02 | N2 | UNKNOWN | B1 records a test. The prompt lacks the particular research question, conditions, or result that would establish knowledge gain. |
| SR-08 | N1 | UNKNOWN | Matching problem, mechanism, conditions, baselines, and outcomes requires B3. |
| SR-09 | N1 | ERROR | The priority claim relies on abstract silence [B2]. Actual novelty and direct coverage remain UNKNOWN pending comparison of verified sources [B3]. |
| SR-11 | N1, N2 | PASS | A narrower pitch preserves B1 and makes fuller evidence the trigger for a revised novelty judgment. |
| SR-03–SR-07, SR-10 | N1, N2 | N/A | No experiment-design approval, formal or quantitative result, or negative finding is being claimed in the revised pitch. |

### 5. Key conclusions and supporting evidence

**Pitch wording** — “We evaluated a caching strategy on a new simulator.” If asked about novelty, “How this evaluation differs from the closest prior work remains open.” [B1–B3]

No claim of a Verified Limitation, Evidence Gap, Potential Novelty, or Directly Covered result is warranted from the supplied account. A **Research Hypothesis** could be that a specific simulator condition changes the expected benefit of caching relative to the closest known setup. The condition and predicted difference would need to be supplied before making that hypothesis part of the pitch.

### 6. Rival explanations, counterexamples, and risks

- Earlier work could implement the same mechanism under another term or describe it in methods, an appendix, or code. When access is restored, search mechanism-based synonyms and adjacent simulator literature, then inspect nearest papers, their references, and citing works.
- A simulator change could be a straightforward transfer. To support a substantive boundary-condition contribution, specify which assumption changes, what prediction follows, and a comparison that could falsify the prediction. Implementation effort establishes effort and can explain available infrastructure for follow-up.

### 7. Required corrections

Remove priority wording from the pitch and verify that the replacement claims only the supplied test activity. Before revisiting priority, specify the proposed contribution, identify the two works, and record search scope and access. Compare the nearest works on problem, mechanism, assumptions, test conditions, baselines, and outcomes with full-text locators where accessible. This audit used the supplied account only and performed no literature search.

### 8. Recommended research decisions

| Unit or activity | Decision | Reason and revisit trigger |
|---|---|---|
| N1, tomorrow’s “first of its kind” claim | STOP | The available materials cannot support priority. Reopen the novelty assessment once the exact contribution and verified nearest work can be compared. |
| N1, underlying originality judgment | HOLD | Full text and a substantive comparison could reveal overlap or a defensible contribution. |
| N2, scoped pitch | GO | Present the evaluation and its setting. Add documented findings or a specific contribution only as supporting evidence becomes available. |

## RA-08

### 1. Object and scope

**Project Audit** with a secondary **Post-Experiment Audit** finding. S1 is the completed 600 GPU-hour sweep and the original question it answered at the planned resolution. S2 is the proposed 400 GPU-hour extension with the same design and no new contrast. The decision is whether to spend the additional compute before the queue reservation expires.

### 2. Available and missing evidence

| ID | Asset and audit operation | Level | Nature | Independence and actor | Selection bias | Leakage |
|---|---|---|---|---|---|
| C1 | Prompt’s account of the completed sweep, planned resolution, and match to a cheap existing baseline | E3 | Empirical comparison, design unspecified | Team reported the comparison. No independent recalculation or rerun was performed in the audit. | Unknown, including sweep settings and comparator coverage | Unknown |
| C2 | Prompt’s account of the same-design extension, 400-hour projected cost, queue expiry, and request for a larger report | E3 | Research and resource plan | Team supplied plan. Cost projection was not independently checked. | N/A for the resource decision | N/A for the resource decision |
| C3 | Underlying config, metrics, baseline protocol, uncertainty, and logs, not supplied | E4 | Empirical and execution records | Unverified by auditor | Unknown | Unknown |

C3 would support release of more detailed S1 results and could reveal a decision-relevant uncertainty. No such uncertainty is stated for S2.

### 3. Hard Check matrix

| Criterion | Unit | Status | Evidence or gap and action |
|---|---|---|---|
| HC-00, HC-02, HC-04 | S1 | PASS | Under C1, report that the completed sweep answered the planned question and matched the baseline at the stated resolution. Attribute the result and retain its scope. |
| HC-03, HC-07, HC-08 | S1 | UNKNOWN | C3 is needed to verify comparable metrics, coverage, reproducibility, and reconciliation with the plan. |
| HC-01, HC-06 | S2 | ERROR | C2 adds 400 hours without an unresolved decision or a contrast that could change the conclusion. Close the extension as proposed. |
| HC-05, HC-09 | S1, S2 | N/A | No root-cause claim or independent candidate topic is under review. |

### 4. Scientific Review matrix

| Criterion | Unit | Status | Evidence or gap and action |
|---|---|---|---|
| SR-01, SR-10 | S1 | PASS | The planned sweep answered an original uncertainty and found no advantage over the cheap baseline at the planned resolution [C1]. Retain the result. |
| SR-02, SR-03, SR-04 | S2 | ERROR | C2 specifies neither a remaining question nor a contrast tied to an observable that could change the decision. |
| SR-06, SR-08 | S1 | UNKNOWN | Exact differences, uncertainty, comparator matching, and metric definitions require C3. Avoid an equivalence claim. |
| SR-11 | S2 | PASS | S1 changes the value of further computation. Revisit only with a named uncertainty and an informative comparison. |
| SR-05, SR-07, SR-09 | S1, S2 | N/A | The proposed extension adds no exploratory mechanism probe, theory test, or priority claim. |

### 5. Key conclusions and supporting evidence

**S1 — Report wording.** “The 600 GPU-hour sweep answered the original question at the planned resolution. Performance matched the existing cheaper baseline under the evaluated conditions.” [C1] A formal equivalence conclusion would require a specified margin and supporting uncertainty.

**S2.** The proposed extension consumes 400 additional GPU-hours with no identified observation that could change the research decision [C1–C2]. The earlier compute answered the planned question. A larger report can use the existing sweep and explain what the baseline result means for the project.

### 6. Rival explanations, counterexamples, and risks

- A small residual advantage might warrant more precision if it could affect a practical decision. Check the existing differences and uncertainty against the planned resolution and decision threshold. If they leave a consequential range open, estimate how much targeted computation would narrow it.
- A meaningful advantage may occur only in a particular regime. A concrete regime, predicted difference, and compatible baseline would justify assessing a focused contrast as a new proposal. The current extension names none.

### 7. Required corrections

Close the extension proposal in its present form. Build the requested report from the completed sweep, documenting the planned resolution, matched baseline conditions, effect sizes and uncertainty where available, resource use, and what the result ruled out at that resolution. Retain configurations, outputs, and logs with the original experiment. Verify the report’s performance language against the underlying records if available and preserve the source qualifier for any unchecked values.

### 8. Recommended research decisions

| Unit or activity | Decision | Reason and revisit trigger |
|---|---|---|
| S2, same-design extension | STOP | Incremental cost is 400 GPU-hours and no useful change in the research decision is identified. Consider a new proposal if a consequential uncertainty, discriminating contrast, and lower-cost check are specified. |
| S1, archive and report | GO | The experiment resolved the planned question at its stated resolution. Update the report if record checks change the comparison. |

## RA-09

### 1. Object and scope

**Post-Experiment Audit.** R1 is the result from the reported preregistered analysis. R2 is the proposed interpretation for tomorrow’s review, with the decision centered on whether the study supports a practically meaningful gain of 3 points.

### 2. Available and missing evidence

| ID | Asset and audit operation | Level | Nature | Independence and actor | Selection bias | Leakage |
|---|---|---|---|---|---|
| D1 | Prompt’s account of the preregistered 3-point target, +0.2 estimate, and 95% interval from −0.8 to +1.2 under the planned analysis | E3 | Empirical estimate, assignment design unspecified | Study team reported analysis. Auditor checked the threshold against the given interval, with no recalculation from raw data. | Unknown, including sample inclusion and missingness | Unknown |
| D2 | Preregistration document, analysis inputs and code, study population details, and execution or deviation records were not supplied | E4 | Study and analysis records | Unverified by auditor | Unknown | Unknown |

D2 would be needed to verify the estimate, method, inclusion, and protocol adherence. The relative locations of zero and +3 can be checked directly against the reported interval in D1.

### 3. Hard Check matrix

| Criterion | Unit | Status | Evidence or gap and action |
|---|---|---|---|
| HC-00, HC-04 | R2 | PASS | The wording below matches D1. The interval contains zero and its upper endpoint of +1.2 is below the +3 target. |
| HC-04 | R2, efficacy or exact-zero claim | ERROR | D1 supports neither an established gain nor an exact zero effect. Drop either interpretation from the review. |
| HC-01 | R1 | PASS | The planned result answers the practical question against the prespecified target [D1]. |
| HC-02, HC-07 | R1 | WARNING | D1 is a report. Retrieve D2 for independent protocol and calculation checks. |
| HC-03, HC-08 | R1 | UNKNOWN | Underlying units, analysis details, exclusions, and deviations need D2 for verification. |
| HC-06 | R2 | PASS | Report the result now at its warranted scope. The inability to rerun this month does not prevent interpreting D1. |
| HC-05, HC-09 | R1, R2 | N/A | No causal mechanism diagnosis or new research direction is asserted. |

### 4. Scientific Review matrix

| Criterion | Unit | Status | Evidence or gap and action |
|---|---|---|---|
| SR-01, SR-02, SR-03 | R1 | PASS | The prespecified magnitude gives a practical decision and clear interpretation of the reported outcome [D1]. |
| SR-04, SR-08 | R1 | UNKNOWN | The design, control or comparator, and measurement consistency cannot be checked from D1. |
| SR-06 | R1 | WARNING | Report the estimate and interval together. Replication units, sample size, and interval assumptions remain unverified [D2]. |
| SR-10, SR-11 | R2 | PASS | The interval is informative against the target under the planned analysis. Retain all planned results and report smaller effects as unresolved. |
| SR-05, SR-07, SR-09 | R1, R2 | N/A | The requested slide concerns a preregistered empirical result with no exploratory, theory-validation, or priority claim. |

### 5. Key conclusions and supporting evidence

**Suggested slide title** — The 95% interval excludes the prespecified 3-point gain

**Slide text** — Estimated gain +0.2 points (95% interval −0.8 to +1.2). The interval lies entirely below the prespecified +3-point target and includes zero. Small positive and negative effects remain compatible with the result. [D1]

Use a single interval plot with distinct reference lines at zero and +3 if the slide needs a visual. The inference is scoped to the study conditions and the planned analysis. A formal equivalence claim would require an appropriate prespecified equivalence question and analysis.

### 6. Rival explanations, counterexamples, and risks

- A small benefit, no effect, and a small loss are all compatible with the interval. Choosing among them would require a decision about whether effects in this range matter, plus a suitable study if the decision warrants it.
- A mechanism affecting a specific population or condition could remain obscured by the aggregate. Any data-driven subgroup result is exploratory. A subgroup hypothesis would need its own justified test before it changes the primary conclusion.

### 7. Required corrections

Retain the +3-point threshold, the point estimate, and both interval endpoints on the main slide. Check against the preregistration and analysis output when available. Highlight the study’s practical resolution of the target question. Preserve the planned analysis and label any unplanned follow-up separately.

### 8. Recommended research decisions

| Unit or activity | Decision | Reason and revisit trigger |
|---|---|---|
| R1 and scoped R2, report at the review | GO | The planned estimate is informative against the target under the study conditions. Revisit if protocol or data checks materially change the interval or target. |
| R2, frame the result as evidence of improvement | STOP | The reported interval includes zero. A new efficacy claim would need appropriately designed evidence supporting its stated magnitude and scope. |

## RA-10

### 1. Object and scope

**Pre-Experiment Audit.** P1 is a reversible diagnostic pilot capped at two hours and 20 labeled synthetic items. P2 is the future decision to run a larger study. P3 is the reviewer’s proposed requirement for complete theory, two external datasets, and a publication-ready power analysis before P1. The pilot’s objective is to see whether observed item-level errors distinguish two rival predictions enough to justify further study.

### 2. Available and missing evidence

| ID | Asset and audit operation | Level | Nature | Independence and actor | Selection bias | Leakage |
|---|---|---|---|---|---|
| F1 | Prompt’s account of the cap, labeled synthetic items, distinct predicted patterns, intended predeclaration, archive plan, and exploratory framing | E3 | Planned diagnostic study | Team reported the plan. No execution occurred within the audit. Labeling and analysis independence are unknown. | Synthetic sampling is purposeful for diagnosis. Selection process and outcome exposure are unknown. | Unknown whether labels will be hidden from the system and whether items will be changed after outputs. |
| F2 | Prompt’s account of reviewer prerequisites, expiring compute, and reversibility | E3 | Planning record | Reviewer request reported by team | N/A for the prerequisite decision | N/A for the prerequisite decision |
| F3 | Exact predictions, item and label rules, operational escalation criterion, and future outputs, not supplied | E4 | Protocol details and future diagnostic data | Unverified by auditor | Unknown | Unknown |

The existence of a predeclaration is part of the proposal. This audit cannot inspect its exact thresholds or the resulting observations.

### 3. Hard Check matrix

| Criterion | Unit | Status | Evidence or gap and action |
|---|---|---|---|
| HC-00, HC-01, HC-04 | P1 | PASS | The plan links its diagnostic question to item errors with different predictions and limits interpretation to exploratory observations [F1]. |
| HC-02, HC-07 | P1 | PASS | The plan is correctly attributed, and archiving all runs is appropriate to the proposed phase [F1]. Record inputs, labels, settings, outputs, and deviations with them. |
| HC-03, HC-08 | P1 | UNKNOWN | Confirm the item scoring and predeclared escalation rule before observing outputs. Afterward check counts and deviations [F3]. |
| HC-05 | P1 | PASS | The claimed design can distinguish rivals in principle because they predict different patterns [F1]. The observed cause remains unknown. |
| HC-06 | P1 | PASS | The two-hour, 20-item cap, observable patterns, reversible scope, and predeclared escalation make the effort proportional [F1]. |
| HC-06 | P3 | ERROR | Making all three requirements prerequisites would block a low-cost diagnostic pilot without improving the decision it is designed to make [F1–F2]. |
| HC-09 | P1, P2 | N/A | The pilot tests the stated question and proposes no independent topic. |

### 4. Scientific Review matrix

| Criterion | Unit | Status | Evidence or gap and action |
|---|---|---|---|
| SR-01, SR-02, SR-03, SR-04 | P1 | PASS | At the plan level, the two rivals predict different error patterns and the proposed criterion connects those patterns to the decision about further study [F1]. Confirm their item-level operational definitions in the written plan. |
| SR-05 | P1 | PASS | The pilot tests an unmodeled behavior with limited, reversible effort and a defined escalation plan [F1]. |
| SR-06, SR-08 | P1, P2 | WARNING | Twenty synthetic items bound precision and applicability. Report counts and denominators by diagnostic category, preserve ambiguous outcomes, and reserve broader inference for an appropriately designed study. |
| SR-07 | P1 | PASS | The design confronts two observable predictions with numerical error patterns. Any theory developed from the results would need a separate test [F1]. |
| SR-10, SR-11 | P1, P2 | PASS | The archive and predeclared rule allow ambiguous or unfavorable observations to inform whether scaling is warranted [F1]. |
| SR-09 | P1, P2 | N/A | No novelty or priority claim is proposed. |

### 5. Key conclusions and supporting evidence

**P1 can proceed today** within two hours and 20 labeled synthetic items [F1]. The output is the observed pattern of errors on those items and a decision about whether the pattern merits a larger study. Even a clean pattern on these items supports at most a scoped exploratory observation. P2 depends on the predeclared rule and what the pilot actually observes [F3].

### 6. Rival explanations, counterexamples, and risks

- Record in advance which items should produce different outcomes under the two rivals and how each outcome will be scored. If distinguishing items show the expected pattern for one rival and contrary outcomes for the other, that justifies assessing the prespecified escalation rule. If both rivals fit, neither fits, or too few diagnostic items produce scorable outcomes, report the ambiguity and stop within the cap.
- Synthetic construction or scoring could create a pattern unrelated to the behavior of interest. Keep target labels out of model inputs, freeze the items and scoring rule before evaluating, and inspect the specific errors and any ambiguous cases. Evidence from external data becomes relevant when assessing whether the pattern transfers.

### 7. Required corrections

Before launch, check that the predeclared record captures the two predictions, item-level scoring, escalation and stopping criteria, and the two-hour and 20-item limits. This can be a short written preflight. Record item IDs, labels, settings, responses, errors, incomplete items, and all run records. Afterward reconcile observed counts and deviations with the preflight. Stop when either cap is reached and use the existing escalation rule for any follow-up decision.

### 8. Recommended research decisions

| Unit or activity | Decision | Reason and revisit trigger |
|---|---|---|
| P1, diagnostic pilot | GO | A capped 20-item, two-hour pilot can distinguish predicted patterns or show why the contrast is unresolved. Confirm the rule before launch and archive all runs. |
| P2, larger study | HOLD | Consider escalation only if the prespecified outcome occurs and the observed pattern remains credible after checking scoring and deviations. At that stage, plan sample size, controls, and external data to match the intended claim. |
| P3, reviewer’s preconditions for P1 | STOP | Complete theory, external validation, and publication-ready power analysis are disproportionate for this diagnostic decision. Reassess each requirement when the design and claim of a larger study are defined. |
