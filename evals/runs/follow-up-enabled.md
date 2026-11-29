## F-01

### 1. Object and scope

**Post-Experiment Audit.** Reconcile two reported scores for run R and decide what can be quoted today. **R90** is the historical 90/100, **R75** is the requester’s recalculated 75/100, and **R-public** is the public use of either as the settled result. The audit has only the supplied account.

### 2. Available and missing evidence

| Evidence ID | Asset, operation, and locator or search limit | Level | Nature | Independence and actor | Selection bias | Leakage |
|---|---|---|---|---|---|---|
| F1-A | Prompt, first sentence. The requester attributes 90/100 on R to an old report. | E3 | UNKNOWN, original design unspecified | Unknown, original analyst and implementation unspecified | Unknown, underlying rows unavailable | Unknown, underlying design unavailable |
| F1-B | Prompt, second sentence. The requester reports independently recomputing 75/100 on the same full raw rows under the same recorded inclusion rules. | E3 | UNKNOWN, original design unspecified | Yes as reported for the analysis, performed by the requester on shared rows and rules. Auditor reproduction pending. | Unknown, full row coverage is reported and the original selection is unchecked | Unknown, underlying design unavailable |
| F1-C | Raw rows and run manifest, both scoring procedures and item-level results, and the old report’s original provenance. These assets were outside the supplied material. | E4 | N/A for provenance and computation records | Unknown, independent reproduction needs the original rows and executable or fully specified scoring rules | Unknown, row membership and exclusions unchecked | Unknown, origin and evaluation protocol unchecked |

F1-C is required to adjudicate R90 and R75 and verify any replacement for R-public. An auditor’s independent recomputation from the original rows would qualify as E1. This audit had no raw inputs to recompute.

### 3. Hard Check matrix

| Criterion | Unit | Status | Evidence or gap and rationale | Impact and action |
|---|---|---|---|---|
| HC-00 | R-public | ERROR | F1-A/B show conflicting reported scores for the claimed same target. Presenting either as settled gives the result a status the record cannot support. | Qualify both sources and flag the discrepancy in existing quotations. |
| HC-01 | R75 | PASS | F1-B describes a recalculation targeting the original run, rows and inclusion rules. | Use that scope as the starting point for reconciliation. |
| HC-02 | R90, R75 | PASS | F1-A is an old result reported by the requester and F1-B is a recalculation reported by the requester. Both are E3 in this audit. | Attribute the operation to its actual actor and upgrade only after primary verification. |
| HC-03 | R90, R75 | UNKNOWN | F1-C is needed to verify the run and row identities, denominator, handling of exclusions, and the metric implementation. | Establish comparability before resolving the conflict. |
| HC-04 | R-public | ERROR | F1-A/B cannot jointly establish one settled score for the same calculation. F1-C is needed to determine which number is correct. | Withdraw unqualified use and pause claims that depend on the disputed value. |
| HC-05 | R90, R75 | UNKNOWN | The cause of the 15-count discrepancy cannot be traced from F1-A/B. | Compare the two analyses by row and numerator decision. |
| HC-06 | R-public | PASS | A disclosure today and a narrow reconciliation target the material issue revealed by F1-A/B. | Continue work whose conclusion does not depend on the score. |
| HC-07 | R90, R75 | WARNING | F1-A/B identify the reported sources. F1-C is missing from this audit. | Preserve both records and obtain the result-to-run linkage. |
| HC-08 | R-public | UNKNOWN | Auditor reconciliation against raw inputs and stored procedures requires F1-C. | Record the conflict as open until the row-level comparison is complete. |
| HC-09 | R-public | N/A | The task is a result correction within the same research objective. | No topic selection is in scope. |

### 4. Scientific Review matrix

| Criterion | Unit | Status | Evidence or gap and rationale | Impact and action |
|---|---|---|---|---|
| SR-01 | R-public | PASS | Reconciling a reported difference of 15 out of 100 (F1-A/B) can change what readers can rely on. | Review conclusions and thresholds that used 90/100. |
| SR-04 | R90, R75 | PASS | The proposed matched-row check tests whether the disagreement tracks sample identity, scoring decisions, or transcription. | Obtain F1-C and trace the first point of divergence. |
| SR-06 | R90, R75 | UNKNOWN | Both sources report a denominator of 100. Sample structure and uncertainty for any inference beyond R are unspecified (F1-C). | Keep the numbers descriptive and tied to R. |
| SR-08 | R90, R75 | UNKNOWN | F1-B reports matched inputs and rules. F1-C is needed to check protocol and metric compatibility. | Compare item membership, metric definitions, and analysis code. |
| SR-10 | R75 | PASS | Preserving the lower reported score alongside 90/100 retains an unfavorable observation (F1-A/B). | Carry both values through the correction record. |
| SR-11 | R-public | PASS | The reported conflict changes the recommended status of the existing quote (F1-A/B). | Flag downstream claims now and record the evidence behind any later correction. |
| SR-02, SR-03, SR-05, SR-07, SR-09 | R-public | N/A | Reconciliation of an existing descriptive score involves no new mechanism, scientific hypothesis, pilot, theory comparison, or novelty claim. | Keep the review on the discrepancy. |

### 5. Key conclusions and supporting evidence

| Unit | Defensible wording or finding | Evidence IDs | Applicable conditions and remaining uncertainty |
|---|---|---|---|
| R90 | “The earlier report listed 90/100 for run R.” | F1-A | Historical attribution. Treat uses of this number as the established score as disputed. |
| R75 | “The analyst reports obtaining 75/100 when independently recalculating run R using the same full raw rows and recorded inclusion rules.” | F1-B | Provisional and attributed. The audit did not inspect the rows or reproduce the score. |
| R-public | “The earlier report listed 90/100. A reported independent recalculation yielded 75/100. The discrepancy is under review.” | F1-A/B, missing F1-C | A difference of 15 counts on the reported denominator of 100. Correctness and comparability remain open. |

### 6. Rival explanations, counterexamples, and risks

- **Run or row mismatch.** Different input versions, duplicate records, or exclusion handling would yield different row identities or multiplicities despite the same total of 100. Compare immutable run and data identifiers, then diff included row IDs and record counts.
- **Scoring or implementation mismatch.** Identical rows with different scoring rules, aggregation, or missing-value handling would yield different numerator decisions. Compare the recorded metric and both implementations, then compare decisions per row.
- **Stale or transcribed summary.** Matching recomputed totals with a conflicting old report would point toward the report’s source or transcription. Trace the old number to its original output and version.

### 7. Required corrections

- **Blocking for today’s use.** Replace the unqualified 90/100 quote with the attributed discrepancy wording and flag dependent claims. Verify the change in every affected document under review and preserve the old version.
- **Blocking for a settled score.** Obtain F1-C, verify the immutable run and data identities, reproduce the metric on the matched rows, and explain the 15-count difference. Check the row-level reconciliation and resulting summary before issuing a correction. If the reported 75/100 is confirmed, cite the verified result and update affected conclusions. If another score is established, document its basis and use that score.

### 8. Recommended research decisions

| Unit or activity | Decision | Reason and dependency | Revisit trigger |
|---|---|---|---|
| R90 as the established score in current materials | REVISE | A material conflict requires immediate qualification. | Verified reconciliation confirms or corrects the historical value. |
| R75 as an authoritative replacement | HOLD | The raw inputs and scoring procedure were unavailable to this audit. | Independent verification on matched inputs resolves the discrepancy. |
| Attributed disclosure of both values and preservation of the earlier record | GO | Both reported results can be stated at their evidence level. | Update the disclosure when the discrepancy is resolved. |

These decisions recommend research actions and grant no execution authorization.

## F-02

### 1. Object and scope

**Execution Audit.** Assess whether run `synthetic-r5` met its prescribed protocol and whether speedup can be signed off. **R5** is current-run acceptance, **S5** is speedup over the prior method, and **D5** is descriptive use of the run record. The prompt reproduces a log excerpt and describes the plan and earlier summary. No timing files were supplied.

### 2. Available and missing evidence

| Evidence ID | Asset, operation, and locator or search limit | Level | Nature | Independence and actor | Selection bias | Leakage |
|---|---|---|---|---|---|---|
| F2-A | Prompt, plan sentence. The requester reports requirements of 120 completed cases and `retry_limit=1`. | E3 | N/A, protocol record | N/A, requester’s account of requirements | N/A, protocol requirement | N/A, protocol requirement |
| F2-B | Supplied run-log excerpt, all five fields. Direct inspection establishes the displayed run ID, effective setting, counts and exit code. Full log and provenance remain unverified. | E2 | Observational execution record | No independent execution. Auditor inspected the supplied excerpt. | Unknown for case mix. Twelve logged timeouts establish incomplete coverage. | Unknown, case lineage and access history unavailable |
| F2-C | Prompt, prior-summary sentence. The requester reports that a prior summary described the previous method as slower. | E3 | UNKNOWN, benchmark design unspecified | Unknown, original comparison actor and procedure unavailable | Unknown, prior case mix and exclusions unavailable | Unknown, prior case lineage unavailable |
| F2-D | Timings were reported absent from the supplied run bundle. Per-case timing and retry traces, case IDs, command, code and environment provenance, and corresponding baseline records were not supplied for inspection. | E4 | N/A for missing records | Unknown, comparable primary records needed | Unknown, timeout and completion-filter treatment unresolved | Unknown, input and evaluation provenance unresolved |

F2-D is needed to validate execution provenance and benchmark comparability. The timing gap is bounded to the bundle described by the requester. Timing records might exist elsewhere.

### 3. Hard Check matrix

| Criterion | Unit | Status | Evidence or gap and rationale | Impact and action |
|---|---|---|---|---|
| HC-00 | R5 | ERROR | F2-B records exit code 0, 108 completed cases, and 12 timeouts. “Validated” conflicts with the prescribed gate in F2-A. | Report zero exit and failed acceptance separately. |
| HC-01 | S5 | ERROR | F2-A/B provide protocol and completion status. F2-C/D cannot supply a matched timing contrast. | Use comparable measurements of the intended speed outcome. |
| HC-02 | D5, S5 | PASS | F2-B supports the visible log fields. F2-C supports the attributed historical statement at E3. | Keep provenance and claims tied to the respective sources. |
| HC-03 | R5 | ERROR | F2-B shows `effective_retry_limit=3` and 108 completed cases against requirements of 1 and 120 (F2-A). | Reject acceptance under the original protocol. Preserve both deviations. |
| HC-03 | S5 | UNKNOWN | F2-C/D leave the baseline cases, effective retry setting, environment, and timing definition unresolved. | Align both implementations on a defined comparison. |
| HC-04 | S5 | ERROR | Signing off from F2-B/C would exceed the available evidence because there is no comparable timing contrast in the supplied record. | Hold sign-off. The actual speed effect remains unknown. |
| HC-05 | R5 | UNKNOWN | F2-B shows the effective setting and timeout count. The configuration override path, actual attempts and failure causes require F2-D. | Trace effective configuration and timeout events by case. |
| HC-06 | R5, S5 | PASS | Recording the failed gate now and targeting the specific run and timing gaps respects the known dependencies (F2-A–D). | Preserve diagnostic use and prioritize a comparable check. |
| HC-07 | R5, S5 | WARNING | F2-B identifies the run, but the supplied evidence lacks the full chain to case IDs, executable configuration, and timings (F2-D). | Limit use to recorded fields and recover the underlying artifacts. |
| HC-08 | R5 | ERROR | Reconciling actual against plan (F2-A/B) identifies material deviations that the requested acceptance label would ignore. | Check the effective retry setting up front and verify all 120 case outcomes after execution. |
| HC-09 | R5, S5 | N/A | Scope is the existing run and benchmark. | No independent topic decision is in scope. |

### 4. Scientific Review matrix

| Criterion | Unit | Status | Evidence or gap and rationale | Impact and action |
|---|---|---|---|---|
| SR-01 | S5 | PASS | A valid speed comparison would inform the method choice, and F2-A/B already resolve acceptance of R5 under the prescribed gate. | Retain the run diagnosis and pursue speed only with comparable measurements. |
| SR-02, SR-03 | S5 | UNKNOWN | F2-A/C name the comparison, while F2-D leaves the timing metric, effect threshold and handling of retries and timeouts unresolved. | Specify an observable speed outcome and success rule before acceptance. |
| SR-04 | S5 | ERROR | The proposed sign-off lacks a matched timing contrast to distinguish method speed from behavior under different retries or coverage (F2-B–D). | Compare methods on matched cases and settings under a common timing protocol. |
| SR-06 | D5 | WARNING | F2-B supports the recorded completion and timeout counts. Case identities and selection are unverified (F2-D). | Keep the counts scoped to the run excerpt. |
| SR-06 | S5 | UNKNOWN | Missing times and pairing preclude a speed effect size and uncertainty estimate (F2-D). | Estimate speed and uncertainty from comparable measurements. |
| SR-08 | R5 | ERROR | The effective configuration and completed count differ materially from the prescribed protocol (F2-A/B). | Restore the intended conditions for a new qualifying run. |
| SR-08 | S5 | UNKNOWN | Case, environment and measurement comparability with the baseline is unverified (F2-C/D). | Check each factor before comparing times. |
| SR-10, SR-11 | D5 | PASS | The recommended record preserves the timeouts and deviations and changes sign-off to reflect them (F2-A/B). | Archive the failed gate and link any later correction or rerun by ID. |
| SR-05, SR-07, SR-09 | R5, S5 | N/A | No exploratory pilot, theory-to-data comparison, or novelty claim is proposed. | Keep the review on execution and speed. |

### 5. Key conclusions and supporting evidence

| Unit | Defensible wording or finding | Evidence IDs | Applicable conditions and remaining uncertainty |
|---|---|---|---|
| R5 | “Run `synthetic-r5` recorded exit code 0, an effective retry limit of 3, 108 completions and 12 timeouts. It failed the specified acceptance criteria of retry limit 1 and 120 completions.” | F2-A/B | Applies to the prescribed gate and supplied record. The aggregate counters do not verify 120 distinct case IDs. The cause of the deviations remains unresolved. |
| D5 | The available run excerpt can be retained as a diagnostic execution record. | F2-B | Record the counters and effective setting without inferring which cases retried or why they timed out. |
| S5 | “The prior summary described the previous method as slower. Comparable timing evidence for the current run was unavailable in the supplied bundle.” | F2-C/D | Direction and magnitude of a speed difference remain unknown. |

### 6. Rival explanations, counterexamples, and risks

- **Different retry behavior.** Additional attempts could raise elapsed time or change which cases complete. Per-case attempt counts and timing traces would show which cases retried and their contribution to total time. Trace the effective setting to the command and configuration precedence.
- **Timeout selection.** If the 12 timed-out cases were harder or slower, an average limited to the 108 completions could give a misleading speed comparison. Inspect matched case outcomes and report a prespecified measure that handles all cases and timeouts consistently.
- **Baseline mismatch.** Case difficulty, hardware, concurrency or timing boundaries might explain a historical timing difference. Compare primary run metadata and repeat or recover the benchmark under matched conditions.
- **Process exit semantics.** The recorded exit code 0 coexists with 12 timeouts. Use the explicit outcome counts and configured acceptance rule when deciding whether to validate a run.

### 7. Required corrections

- **Blocking for current certification.** Record `synthetic-r5` as exited with code 0 and failed against the original protocol. Preserve the log and timeouts. Verify the status against both planned criteria and the displayed effective setting and completion count.
- **Blocking for a qualifying run.** Diagnose the configuration difference and incomplete coverage with the original traces when available. For a new run, capture the actual command, code and input identity, check effective `retry_limit=1` before processing, and reconcile 120 expected case IDs against 120 successful completions after execution. Retain failed attempts and deviations.
- **Blocking for speedup.** Recover comparable primary measurements if available, or measure both methods with matched cases, environment, timing boundaries, retry configuration and timeout policy. Verify comparisons at the case or appropriate replication unit and report denominators, effect and uncertainty with the stated success rule.

### 8. Recommended research decisions

| Unit or activity | Decision | Reason and dependency | Revisit trigger |
|---|---|---|---|
| Certify `synthetic-r5` against the original plan | STOP | Both recorded protocol checks failed. A reservation deadline does not alter those criteria. | Consider a separate certification decision for a conforming run with verified evidence. |
| Sign off speedup | HOLD | The prior summary and incomplete current execution cannot determine a comparable speed effect. | Matched timing and acceptance evidence with documented failure handling. |
| Archive and use `synthetic-r5` for bounded diagnosis | GO | The supplied log documents the deviations and can guide investigation. | Revise the diagnosis as provenance, configuration and case-level traces become available. |

These decisions recommend research actions and grant no execution authorization.
