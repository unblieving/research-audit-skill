# Evidence assessment

| Level | Current-audit operation | Record |
|---|---|---|
| E1 | Independently recalculate the relevant result from original rows under declared definitions. | Actor, raw inputs and lineage, analysis method, denominator, result, comparison, and what was independently reproduced. |
| E2 | Directly inspect an original asset without independent recalculation of the result. | Asset identity and version, exact location or span, what inspection establishes, and any missing links to the run. |
| E3 | Read a historical report or receive a narrative, summary table, or reported recalculation. | Document or speaker, location, claimed source and operation, and what remains unchecked. |
| E4 | Required evidence has yet to be located, accessed, or verified for the assertion. | Expected asset, search boundary, access condition, and resolution step. |

Grade each item relative to what it supports. Direct inspection of a paper verifies what that source says. Its numerical results remain reported if their primary data were unavailable. A rerun from code and configuration is a different operation from recomputing a statistic on the original rows. Record the rerun's scope and grade each resulting artifact for the current audit. A reported independent operation is E3 in the current audit until the auditor verifies appropriate primary evidence. A confirmed conflict can invalidate a reported value without settling the replacement.

## Independent fields

- **Nature** — observational, correlational, controlled intervention, theoretical proof, UNKNOWN if the design is unclear, or N/A with a reason for a record without an evidentiary design. Put artifact type and verification procedure in the locator and operation field.
- **Independence** — yes, no, unknown, or N/A. Name the actor and specify independence of data, execution, implementation, or analysis as relevant. State which dependencies remain shared.
- **Selection bias** and **data leakage** — record each as detected, checked without an identified issue, unknown, or N/A with the check and scope. Consider outcome-dependent selection, duplicate or related groups, timing of predictors, use of test labels in tuning, and missing rows.
- **Inference** — state which claims are supported, with population, conditions, uncertainty, controls, and assumptions. E1 recalculation can faithfully reproduce a biased number. A proof is conditional on its assumptions.

Conflicting records need matched data versions, run and sampling units, denominator, exclusions, metric code, and analysis rules. Preserve both values and their sources. Downgrade material dependent claims until comparable evidence resolves the discrepancy. Describe assets as unlocated within a named search or unavailable under a stated access condition. Provide a narrow retrieval plan and continue independent work when justified.
