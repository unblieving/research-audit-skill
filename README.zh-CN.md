# Research Audit Skill

以证据为基础的科研审查与实验验证。

> 科研审查不是为了证明当前研究正确，而是为了挑战它。

Research Audit 是面向机器学习、人工智能及其他实证科研领域的纯指令 Agent Skill。它针对具体主张、实验和决策开展审查，追踪证据，检验竞争性解释，保留负结果，并建议能改变科研决策的最小检查。无需运行时依赖包、数据库或 MCP Server。

## 审查模式

| 模式 | 重点 |
|---|---|
| Idea Audit | 科学价值、近邻文献、研究空缺、原创性、可检验性与成本 |
| Pre-Experiment Audit | 假设、对照、基线、样本设计、指标、不确定性与停止条件 |
| Execution Audit | 实际代码与配置、日志、样本完整性、协议偏离与资源消耗 |
| Post-Experiment Audit | 独立核算、统计、解释、反例与泛化 |
| Project Audit | 科研主线、历史结果、文献重合、边际价值与后续决策 |

可以显式指定模式，也可以由 Skill 根据请求判断。对于跨阶段决策，科研逻辑审查流程从待解释的现象出发，明确科学问题与边界，选择判别性实验，再依据证据决定继续、调整、独立验证或停止。[科研逻辑审查流程](skills/research-audit/references/modes.md#research-logic-workflow)

## 矩阵示例

| 审查单元 | 原则 | 状态 | 判断 | 决策 |
|---|---|---|---|---|
| 优化器归因 | HC-04 | ERROR | 实验同时更换了优化器与数据增强设置。 | REVISE 因果主张。 |
| 已观察到的组合配置对比 | HC-04 | PASS | 报告中的 3 个百分点差异仅适用于被比较的两组设置。 | GO，用于限定范围的描述。 |
| 后续对照 | SR-04 | WARNING | 单因素效应及交互仍未确定。 | 若可行，GO，开展限定成本的隔离试验。 |

两个矩阵使用 PASS、WARNING、ERROR、UNKNOWN 和 N/A。决策建议使用 GO、REVISE、HOLD 和 STOP。关键错误阻止依赖它的主张通过验收。每项决策都标明适用范围。参见[完整合成审查](examples/bundled-treatment.md)和[报告模板](skills/research-audit/templates/audit-report.md)。

## 在 Codex 中安装和使用

在本仓库本地副本的根目录执行下列命令，将完整 Skill 目录复制到用户级发现位置。仅用于单一项目时，可改为复制到目标项目的 `.agents/skills/`。保留目录名 `research-audit`。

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

如果列表没有显示此 Skill，请启动或重启 Codex。示例指令为 `使用 $research-audit 的 Post-Experiment Audit 模式，审查附件结果是否支持这项因果主张。` 请提供具体主张、对照和可用资产。[Codex Skills 指南](https://learn.chatgpt.com/docs/build-skills)

## 兼容性与局限

目录遵循 [Agent Skills 规范](https://agentskills.io/specification)。行为对比在 Codex 子 Agent 中通过显式读取文件执行。客户端原生自动发现、CLI 和 IDE 调用，以及其他 Agent Skills 宿主仍待验证。参见[评估输入、输出和局限](evals/README.md)。

此实验性 alpha 版本依赖可取得的证据以及宿主的推理和工具能力。文献或原始数据可能无法访问。Skill 无法独立核验不可获得的结果、保证查新穷尽或授予执行权限。

## 作者、贡献者与许可证

作者及著作权人为 `unblieving`。贡献者记录在仓库提交历史中。项目采用 [MIT 许可证](LICENSE)。参见[贡献指南](CONTRIBUTING.md)和[设计来源](docs/design-provenance.md)。
