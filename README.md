# Research Audit Skill

Evidence-driven Scientific Research Audit and Experiment Validation.

> Research audit is not designed to justify research, but to challenge it.

Research Audit is an instruction-only Agent Skill for machine learning, AI, and other empirical research. It audits specific claims, experiments, and decisions. It traces evidence, tests rival explanations, preserves negative results, and recommends the smallest check that could change a decision. It needs no runtime packages, database, or MCP server.

## Audit modes

| Mode | Focus |
|---|---|
| Idea Audit | Scientific value, nearest literature, research gap, originality, testability, and cost |
| Pre-Experiment Audit | Hypotheses, controls, baselines, sample design, metrics, uncertainty, and stop rules |
| Execution Audit | Actual code and configuration, logs, completeness, deviations, and resource use |
| Post-Experiment Audit | Recalculation, statistics, interpretation, counterexamples, and generalization |
| Project Audit | Research direction, historical results, literature overlap, marginal value, and next decisions |

Specify a mode or let the Skill infer it from the request. For decisions spanning stages, the research logic workflow connects a motivating observation to a scoped question, discriminating tests, and an evidence-based decision to continue, revise, validate, or stop. [Research logic workflow](skills/research-audit/references/modes.md#research-logic-workflow)

## Example matrix

| Unit | Criterion | Status | Finding | Decision |
|---|---|---|---|---|
| Optimizer attribution | HC-04 | ERROR | The experiment changed optimizer and augmentation together. | REVISE the causal claim. |
| Observed bundle contrast | HC-04 | PASS | The reported 3-point difference applies to the two tested settings. | GO for scoped descriptive reporting. |
| Follow-up comparison | SR-04 | WARNING | The component effects and interaction remain unresolved. | GO for a bounded isolating test if feasible. |

The two matrices use PASS, WARNING, ERROR, UNKNOWN, and N/A. Recommendations use GO, REVISE, HOLD, and STOP. A critical error blocks the affected claim. Each decision has its own scope. See the [complete synthetic audit](examples/bundled-treatment.md) and [audit template](skills/research-audit/templates/audit-report.md).

## Install and use with Codex

From the root of a local copy of this repository, copy the entire Skill directory into the user-level discovery location. For project-only use, copy it into the target project's `.agents/skills/` instead. Keep the directory name `research-audit`.

**PowerShell**

```powershell
$skillRoot = Join-Path $HOME '.agents/skills'
New-Item -ItemType Directory -Force -Path $skillRoot | Out-Null
Copy-Item -Recurse -LiteralPath './skills/research-audit' -Destination $skillRoot
```

**Bash**

```bash
mkdir -p "$HOME/.agents/skills"
cp -R ./skills/research-audit "$HOME/.agents/skills/"
```

Start or restart Codex if the Skill does not appear. A typical request is `Use $research-audit in Post-Experiment Audit mode to review whether the attached results support the causal claim.` Include the claim, comparator, and available artifacts. [Codex Skills guide](https://learn.chatgpt.com/docs/build-skills)

## Compatibility and limits

The folder follows the [Agent Skills specification](https://agentskills.io/specification). Behavioral comparison used Codex subagents with explicit file loading. Native automatic discovery, CLI and IDE invocation, and other Agent Skills hosts remain unverified. See [evaluation inputs, outputs, and limitations](evals/README.md).

This experimental alpha depends on accessible evidence and the host's reasoning and tools. Literature or raw data can be unavailable. The Skill cannot independently verify unavailable results, guarantee literature exhaustiveness, or grant execution permission.

## Author, contributors, and license

Author and copyright holder `unblieving`. Contributors are credited in the repository history. Licensed under the [MIT License](LICENSE). See [contributing](CONTRIBUTING.md) and [design provenance](docs/design-provenance.md).
