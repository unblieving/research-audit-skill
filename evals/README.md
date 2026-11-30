# Behavior evaluation

[Prompts](prompts.md) are synthetic. The [rubric](rubric.md) defines case-level expectations and a separate report-format check. [Results](results.md) records the observed comparison and links to the actual responses.

The [research logic follow-up](runs/research-logic.md) records the F-03 comparison on a working revision after v0.1.0-alpha.

## Reproduce the comparison

1. Freeze the prompt and rubric. Use a fresh agent context for each case and arm when possible. Give both arms the same prompt, evidence, tool scope, and model settings. Hide the rubric and prior responses from candidates.
2. Use no Research Audit instructions or resources in the baseline. In the enabled arm, load the Skill and its linked resources. Record whether loading was explicit or native, and confirm that references were available.
3. Save each original response, case ID, Skill version or revision, host and model if reported, execution date, and test conditions. Mark unexecuted or failed startup attempts explicitly.
4. Grade against the rubric before comparing arms. Record omissions and critical failures separately from report format. Repeat under fresh contexts before claiming reproducible improvement.

## Coverage limits

The initial comparison uses one output per case per arm and batches cases within isolated Codex child contexts. It uses manual review by the implementer. It does not establish variance, statistical performance, native client discovery, or compatibility with other agents. Role and file instructions differ by arm, so the comparison is a development check with a possible prompt-framing effect. Standalone CLI behavior and repeated wording micro-tests remain unexecuted.
