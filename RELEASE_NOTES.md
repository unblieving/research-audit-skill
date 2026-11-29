# Research Audit Skill v0.1.0-alpha

The first experimental alpha packages five research audit modes as a portable instruction-only Skill. It identifies unsupported claims, traces evidence and missing inputs, preserves negative results, and recommends scoped next decisions.

- Ten Hard Checks and eleven Scientific Review criteria
- Separate evidence source, evidence nature, independence, selection and leakage fields
- Novelty review with a documented access boundary
- One complete synthetic audit, comparative behavior records, and English and Chinese documentation

In a single comparison over 14 synthetic scenarios, manually loaded Codex subagents met all 14 scientific behavior checks. The baseline met 11, partially met two, and failed one. The trial did not exercise native skill discovery or establish performance across hosts. See the [evaluation record](evals/results.md) and [installation guide](README.md#install-and-use-with-codex). Licensed under [MIT](LICENSE).
