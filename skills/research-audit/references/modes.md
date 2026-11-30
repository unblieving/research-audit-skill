# Procedures by mode

## Idea Audit

- State the motivating phenomenon. For an apparent theory–observation mismatch, name the conditions on each side and check whether they are comparable. Define the question, target conditions, and what an answer would change before assessing a proposed method.
- Compare verified nearest work and bound novelty using the literature guidance. Evaluate scientific value, cost, feasibility, and the most informative small test. Identify what warrants testing, reframing, or archiving the question.

## Pre-Experiment Audit

- Define the target relationship, estimand, and units of assignment and analysis before selecting the design. For each decision-relevant rival, map its predicted observations to a controlled contrast or other discriminating test. Use compatible controls, a simple baseline, and decision-time inputs. State which part of the core question each proposed experiment answers.
- Check sample and group design, randomization or pairing as relevant, leakage, metrics, uncertainty plan, thresholds, exclusions, stopping and escalation rules. Match safeguards to exploration or confirmation.

## Execution Audit

- Verify the actual command, code and configuration identity, input lineage, index or group membership, seeds, logs, retries, failures, completeness, timing, and resource use where material. Log departures from the plan and their consequences.
- Distinguish planned, running, exited, successful execution, accepted data, and validated claims. Inspect actual run evidence before assigning a later state.

## Post-Experiment Audit

- Recalculate material summaries when authorized raw inputs permit. Compare denominators, exclusions, units, intervals, paired or clustered structure, and simple baselines.
- Synthesize positive and negative results around the original question. Inspect counterexamples and sensitivity. State what changed in understanding and under which conditions, including when a practically meaningful effect was ruled out. Distinguish diagnosis, causal identification, and generalization. Identify what needs independent validation before extending the conclusion to a new population or setting.

## Project Audit

- Review the original objective and what the evidence has resolved. Record an unexpected observation as exploratory and assess whether it bears on the original question. When the user asks whether to pursue a side branch on its own terms, assess that decision under HC-09 using its own merit, nearest work, and opportunity cost. For that direction-only decision, HC-01 is N/A. Apply HC-01 to a goal substitution or a claim that the side branch answers the original question.
- Reconcile conflicting evidence and name the evidence gap or rival that could still change the decision. Rank options by likely information gain, meaningfulness, incremental cost, and dependencies. Name which claim or branch should proceed, be revised, wait, or stop, and state the evidence or condition that would change the recommendation.

## Research logic workflow

Use this map to locate the decision under review and revisit the relevant earlier step when evidence warrants it. Apply the requested mode's procedure and use the existing decision tokens for each scoped claim or activity.

```mermaid
flowchart TD
    A["Identify a phenomenon or a theory–observation mismatch"] --> B["Formulate the core scientific question"]
    B --> C["Compare nearest work and assess scientific value"]
    C --> D{"Does the question warrant further work?"}
    D -->|Reframe| B
    D -->|Insufficient value| E["Archive the question and findings"]
    D -->|Decision blocked| Q["Hold until a material prerequisite is met"]
    D -->|Warrants a test| F["Define the question and its scope"]
    F --> G["State competing hypotheses and their predictions"]
    G --> H["Design controls and evaluation criteria"]
    H --> I["Run discriminating tests"]
    I --> J["Synthesize positive and negative findings"]
    J --> K{"Does the evidence establish a scoped insight?"}
    K -->|Unresolved| L{"Can a worthwhile check resolve a material gap?"}
    L -->|Yes| P["Revisit the question, rivals, or design as warranted"]
    P --> F
    L -->|Check blocked| Q
    L -->|No| E
    K -->|Yes| M["State the conclusion within the tested conditions"]
    M -->|Evidence warrants it| N["Develop an explanation or method"]
    M -->|Broader claim proposed| O["Independently validate and assess generalization"]
    N -->|Broader claim proposed| O

    classDef question fill:#FFF2CC,stroke:#BF9000,color:#333333
    classDef experiment fill:#DAE8FC,stroke:#6C8EBF,color:#333333
    classDef conclusion fill:#D5E8D4,stroke:#82B366,color:#333333
    class A,B,C,D,F,G question
    class H,I,J,L,P experiment
    class M,N,O conclusion
```

A valid result that weakens a hypothesis can establish a scoped insight. An imprecise or invalid test leaves a gap. Base any algorithm development on the scientific question and the evidence. The workflow describes research decisions. An audit recommends actions under the existing authorization rules.
