# Hard Check criteria

Apply to named claims, experiments, or decisions. The status examples assume the stated scope and available evidence. A check of plan quality can pass while the future result remains unknown.

## HC-00 Accurate expression

- **Definition** — Use terms and progress labels that match the actual operation.
- **Scope** — Claims, captions, metrics, and progress reports.
- **Check** — Compare the exact wording with definitions, implementation, and run state.
- **PASS** — Terminology, quantities, and completion labels match the record.
- **WARNING** — A wording ambiguity is resolvable without changing the scoped claim.
- **ERROR** — A material term, quantity, or completion label misstates what was done.
- **UNKNOWN** — The relevant definition or state cannot be verified.
- **N/A** — The scoped item contains no expression to assess.
- **Violation** — A planned run is called validated.
- **Correction** — State what was planned, observed, checked, or validated and point to the record.

## HC-01 Goal alignment

- **Definition** — Tie the outcome, comparator, and decision to the stated research question.
- **Scope** — Designs, analyses, and proposed changes of direction.
- **Check** — Trace objective to estimand, contrast, metric, and acceptance rule.
- **PASS** — The evaluation answers the stated objective or a clearly bounded part.
- **WARNING** — A useful secondary outcome is labeled and the primary judgment remains possible.
- **ERROR** — A proxy or new objective silently substitutes for the stated one.
- **UNKNOWN** — The objective or decision criterion has not been established.
- **N/A** — A narrow administrative asset lookup with no research decision.
- **Violation** — Treating failure prediction as evidence of improvement from an intervention.
- **Correction** — State both questions and collect the comparison that measures the intended benefit.

## HC-02 Correct source

- **Definition** — Attribute each result and verification operation to the actual asset or reporter.
- **Scope** — Data, code, figures, records, and citations.
- **Check** — Match source identity, version, location, and access level to the assertion.
- **PASS** — The named source and reported verification accurately match the assertion.
- **WARNING** — A known source limitation is disclosed and permits a historical or descriptive use.
- **ERROR** — An assertion is misattributed, fabricated, or falsely marked as independently verified.
- **UNKNOWN** — The underlying source identity or access cannot be verified.
- **N/A** — A purely hypothetical design statement that asserts no external fact.
- **Violation** — A slide is cited as a current independent recalculation.
- **Correction** — Mark the value as reported and find the raw rows and procedure before upgrading.

## HC-03 Consistent data and definitions

- **Definition** — Compare compatible measurements and keep the actual variables and splits identifiable.
- **Scope** — Contrasts, datasets, denominators, implementations, and statistics.
- **Check** — Inspect units, timing, populations, group overlap, defaults, missingness, and computation.
- **PASS** — The compared definitions and samples align or differences are explicitly handled.
- **WARNING** — A disclosed minor mismatch limits precision without changing the scoped interpretation.
- **ERROR** — A material mismatch or leakage invalidates the comparison or its stated target.
- **UNKNOWN** — Definitions, membership, or split construction are unavailable.
- **N/A** — No data or comparative definition is in scope.
- **Violation** — Item averages are presented as longitudinal changes against site averages.
- **Correction** — Align definitions and cohorts or report each metric within its own scope.

## HC-04 Evidence supports the conclusion

- **Definition** — Match the strength and scope of the conclusion to the design and observed evidence.
- **Scope** — Descriptive, predictive, causal, theoretical, generalization, and novelty claims.
- **Check** — Trace each inference, check assumptions, counterexamples, and scope.
- **PASS** — Evidence supports the exact conclusion in its stated conditions.
- **WARNING** — The narrower statement is supported and a disclosed extension remains uncertain.
- **ERROR** — The stated inference exceeds or contradicts known evidence.
- **UNKNOWN** — Evidence needed to judge the claim is unavailable and no flaw is established.
- **N/A** — An asset inventory with no scientific conclusion.
- **Violation** — A selected challenge set is used as a population estimate.
- **Correction** — Keep the observed denominator and test a representative holdout before broadening.

## HC-05 Root-cause analysis

- **Definition** — Separate symptoms, plausible mechanisms, and supported causal explanations.
- **Scope** — Known failures and claims about mechanisms.
- **Check** — List rivals, inspect traces, and compare predictions under an isolating contrast.
- **PASS** — The explanation is supported at its stated scope or a diagnosis plan discriminates the main rivals.
- **WARNING** — A plausible candidate remains with named alternatives and appropriately tentative wording.
- **ERROR** — The conclusion declares a root cause despite a known confound or contradictory evidence.
- **UNKNOWN** — Neither the cause nor the ability to distinguish candidates can be judged.
- **N/A** — A scoped descriptive report with no diagnosis requested or implied.
- **Violation** — A bundled intervention is attributed solely to one component.
- **Correction** — Hold other factors fixed or estimate interactions with a suitable factorial design.

## HC-06 Balance rigor and progress

- **Definition** — Prioritize corrections that can change the decision and allow bounded independent progress.
- **Scope** — Plans, exploration, and research resource decisions.
- **Check** — Compare expected information gain, risk, effort, reversibility, and stopping criteria.
- **PASS** — The steps are proportional and critical dependencies are respected.
- **WARNING** — A small inefficiency or limitation is documented with a practical mitigation.
- **ERROR** — A critical safeguard is knowingly bypassed or an irrelevant gate blocks valuable bounded work.
- **UNKNOWN** — Cost, impact, or dependencies needed for the decision are unknown.
- **N/A** — A scope with no progression or resource decision.
- **Violation** — Demanding confirmatory power before a reversible diagnostic pilot.
- **Correction** — Cap the pilot, define observations and escalation, and keep claims exploratory.

## HC-07 Traceability

- **Definition** — Preserve the chain from result to inputs, code, actual config, execution, and analysis.
- **Scope** — Runs, analyses, artifacts, and historical handoffs.
- **Check** — Follow the result ID through versions, logs, sample records, and transformations.
- **PASS** — The chain supports the claimed verification or the design specifies a credible chain.
- **WARNING** — The known chain is incomplete but a clearly labeled limited use remains defensible.
- **ERROR** — A required acceptance record was overwritten, or provenance is asserted despite an established break.
- **UNKNOWN** — The chain or its completeness cannot be judged within available access.
- **N/A** — A concept sketch without run or artifact claims.
- **Violation** — Only a dashboard total remains after raw run rows were replaced.
- **Correction** — Recover or regenerate under a new run ID and preserve original records and failures.

## HC-08 Before-and-after checks

- **Definition** — Check readiness before acting and reconcile actual results before acceptance.
- **Scope** — Experiment plans, execution handoffs, and completed runs.
- **Check** — Compare intended and actual protocol, counts, deviations, and acceptance criteria.
- **PASS** — The phase-appropriate preflight or reconciliation is evidenced.
- **WARNING** — A documented nonmaterial omission remains with an assessment of its impact.
- **ERROR** — A required check was skipped or a material deviation ignored while asserting acceptance.
- **UNKNOWN** — The relevant phase evidence is unavailable.
- **N/A** — A conceptual discussion with no run or plan in scope.
- **Violation** — A zero exit status is used to accept results with unchecked sample coverage.
- **Correction** — Check counts, exclusions, configurations, and acceptance criteria against the plan.

## HC-09 Independent topic selection

- **Definition** — Evaluate a candidate on its own scientific merit and preserve the authorized objective.
- **Scope** — New topics, independent branches, and proposed changes of research direction.
- **Check** — Compare existing work, incremental insight, opportunity cost, and decisions to change direction.
- **PASS** — The candidate has an independently argued value and a scoped next decision.
- **WARNING** — The merit is plausible but evidence or comparison is incomplete and status is provisional.
- **ERROR** — An unrelated direction is silently substituted or novelty manufactured to retain a branch.
- **UNKNOWN** — The rationale, nearest work, or evidence needed to judge the candidate is unavailable.
- **N/A** — A scoped continuation with no independent topic decision.
- **Violation** — Renaming the current work solely to force an originality claim.
- **Correction** — Record the original goal and test the candidate against an explicit alternative or continuation decision.
