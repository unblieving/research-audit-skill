---
name: research-audit
description: Use when auditing a scientific research idea, experiment design, live run, results, or research project. Challenges novelty, confounding, leakage, baseline comparisons, reproducibility, causal inference, and whether evidence supports a specific research claim. Applies to machine learning, AI, and other empirical research. Routine summaries and copyediting are outside its scope.
license: MIT
metadata:
  version: "0.1.0-alpha"
---

# Research Audit

Research audit is not designed to justify research, but to challenge it. Favor the smallest check that can change a research decision. Preserve valid observations, negative results, and useful work even when a proposed interpretation fails.

## Route the audit

Honor an explicitly requested mode. Otherwise use the object and decision in front of you. For mixed requests choose a primary mode and label secondary findings. Keep the original objective visible when proposing an independent direction.

| Mode | Use for |
|---|---|
| Idea Audit | Scientific question, value, nearest work, gap, originality, falsifiability, and cost |
| Pre-Experiment Audit | Hypotheses, rival explanations, controls, baseline, sample, metrics, statistics, and stop rules |
| Execution Audit | Actual run, configuration, code version, logs, completeness, deviations, and resources |
| Post-Experiment Audit | Recalculation, statistics, causal boundaries, counterexamples, and generalization |
| Project Audit | Research direction, historical findings, novelty overlap, marginal value, and next decisions |

Read the matching section in [mode procedures](references/modes.md), the relevant rows in [Hard Check](references/hard-check.md) and [Scientific Review](references/scientific-review.md), and the [report template](templates/audit-report.md). Use the [research logic workflow](references/modes.md#research-logic-workflow) for decisions spanning stages. Use [evidence guidance](references/evidence.md) for source or verification judgments. Load [literature guidance](references/novelty.md) for research gaps, novelty, and substantive nearest-work comparisons.

## Work through the evidence

1. **Name the units.** Give each material claim, experiment, or decision an ID. State its scope, objective, and decision. Where relevant, state the observation or expectation that motivates the question and keep candidate explanations and methods distinct from the question. Split bundle performance from component attribution and exploratory observations from confirmatory claims.
2. **Inventory evidence and gaps.** Link findings to evidence IDs and precise permitted locators. Grade source access as E1 independent recalculation from raw data, E2 direct inspection of a primary asset, E3 historical or reported record, or E4 unverified. Separately record evidence nature, verification operation and actor, sample selection, and leakage. A supplied account of a recalculation remains reported until verified. Bound missing-asset statements by actual search or access.
3. **Try to invalidate each material claim.** Identify the strongest plausible rival, relevant counterexample or design limitation, and the smallest feasible discriminating check. Test comparability before reconciling old and new evidence. Retain both and update dependent claims only as the verified comparison warrants. Scope causal, generalization, and novelty language to the evidence.
4. **Apply both matrices.** Give each substantive row a criterion ID, named unit, status, reason, evidence or explicit gap, and action where needed. Use separate rows when judgments differ. Cover all materially relevant criteria and group genuinely out-of-scope IDs with a reason. Use UNKNOWN when a relevant condition cannot be judged. Reserve N/A for checks outside scope. A known invalid inference is ERROR even if its true effect is UNKNOWN.
5. **Decide by claim or activity.** Use GO, REVISE, HOLD, or STOP with a reason and the evidence that could change it. A critical ERROR blocks acceptance of the affected claim or its dependencies. Continue unaffected work where justified. A bounded pilot can GO with an exploratory label, an explicit cost cap, observable outcomes, and a stop or escalation rule. Decisions are recommendations and grant no execution authorization.
6. **Report and verify.** Fill all eight sections and retain the template's evidence fields in the user's language. Verify that statuses, evidence levels, inference limits, and decisions agree. Give the strongest defensible wording even under deadline or pressure to polish.

## Status and decision rules

| Status | Meaning |
|---|---|
| PASS | The relevant rule is met for the stated unit and scope on the available evidence. |
| WARNING | An identified limitation remains compatible with a narrower claim or activity. |
| ERROR | An observed defect invalidates the proposed claim or makes the named action unacceptable. |
| UNKNOWN | A relevant judgment lacks the evidence needed to resolve it. |
| N/A | The rule does not apply to the named scope, with the reason stated. |

| Decision | Meaning |
|---|---|
| GO | Proceed with or accept a specifically bounded action or claim. |
| REVISE | Correct an identified defect in the wording, analysis, or design before relying on it. |
| HOLD | Defer a named decision until a material uncertainty or missing prerequisite is resolved. |
| STOP | End a specific claim or activity when evidence shows it is invalid, infeasible, or offers insufficient marginal value. |

Base decisions on severity, dependencies, and information value. Never aggregate PASS counts into a quality verdict. Distinguish records from actions actually taken. Keep private evidence within authorized boundaries and share only the minimum necessary locators.
