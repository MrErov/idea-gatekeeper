# Idea Gatekeeper

**在花费 token 或写代码之前，判断一个想法是否值得构建。**

<p>
  <a href="./README.md"><img src="https://img.shields.io/badge/README-English-287e84?style=for-the-badge" alt="English" height="28"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/README-Espa%C3%B1ol-287e84?style=for-the-badge" alt="Español" height="28"></a>
  <a href="./README.pt.md"><img src="https://img.shields.io/badge/README-Portugu%C3%AAs-287e84?style=for-the-badge" alt="Português" height="28"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/README-Fran%C3%A7ais-287e84?style=for-the-badge" alt="Français" height="28"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/README-%E6%97%A5%E6%9C%AC%E8%AA%9E-287e84?style=for-the-badge" alt="日本語" height="28"></a>
  <a href="./README.zh.md"><img src="https://img.shields.io/badge/README-%E4%B8%AD%E6%96%87-287e84?style=for-the-badge" alt="中文" height="28"></a>
</p>

<p>
  <a href="https://github.com/MrErov/idea-gatekeeper/releases"><img src="https://img.shields.io/github/v/release/MrErov/idea-gatekeeper?style=for-the-badge" alt="最新版本" height="28"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-397b53?style=for-the-badge" alt="许可证：MIT" height="28"></a>
</p>

<p>
  <img src="readme/assets/hero.svg" width="100%" alt="Idea Gatekeeper：用纯 Markdown 进行事前想法评估。CRITIC、ARCHITECT 和 SCORECARD 生成 YAML 裁决；真实示例输出：PIVOT。Alpha 0.1.0，MIT。">
</p>

Idea Gatekeeper 是一个不依赖特定 harness、纯 Markdown 的预检技能。它用对抗式批判、带明确非目标的 MVP 裁剪以及结构化 YAML 裁决，来评估商业想法、黑客松项目、新仓库或功能提案。

**状态：alpha `0.1.0`。** 这是一个小型个人技能，不是托管服务，也不是自动关卡。输出契约记录在 [`AGENTS.md`](AGENTS.md) 中；目前没有任何机制强制执行它。

**你带来：** 一个想法以及你实际了解的情况——笔记、文件或 `unknown`。**你得到：** 一份 Markdown 产物，包含 YAML 裁决、背后的提问与证据、最小 MVP、明确的非目标以及下一步。

## 为什么不直接问 LLM？

- **三道关卡，而不是一个提示词。** [CRITIC](CRITIC.md) 点名致命假设（kill assumption）——如果该假设为假，想法就失去存在理由——并在假设被确认时提前停止。[ARCHITECT](ARCHITECT.md) 裁剪出可逆的 MVP；[SCORECARD](SCORECARD.md) 写下裁决。
- **分数不是置信度。** `viability_score` 评估假设成立时的潜力；`evidence_level` 记录实际观察到的东西。`evidence_level: assumptions` 绝不能产生 `APPROVED`。
- **两种模式加一个快速通道。** 产品和服务用 `business`，功能和仓库用 `repo`（提问前以只读方式检查目标仓库），黑客松或紧迫截止日期用 3 个问题的快速通道。
- **无需运行时。** 四个 Markdown 文件和可选示例；没有包、数据库、SDK 或仪表盘。
- **代理可读的裁决。** YAML frontmatter 让下游步骤无需解析正文就能读取裁决——前提是它选择接入。

它**不是**市场调研（不浏览网页，不计算 TAM/SAM/SOM），**不是**规范或代码审查，也**不**保证想法一定成功。

## 快速开始

Idea Gatekeeper 是纯 Markdown：没有运行时、包或构建步骤。

**最快路径（无需安装）：** 在任何能读取 URL 的代理中，粘贴以下提示词并替换最后一行：

```text
回答前请阅读这四个文件：
https://raw.githubusercontent.com/MrErov/idea-gatekeeper/main/SKILL.md
https://raw.githubusercontent.com/MrErov/idea-gatekeeper/main/CRITIC.md
https://raw.githubusercontent.com/MrErov/idea-gatekeeper/main/ARCHITECT.md
https://raw.githubusercontent.com/MrErov/idea-gatekeeper/main/SCORECARD.md

然后将 Idea Gatekeeper 应用于这个想法：<你的想法>
```

如果你的代理无法读取 URL，请克隆仓库或将四个文件粘贴到上下文中。各模式的现成提示词见 [`templates/prompts.md`](templates/prompts.md)。

要将其安装为 OpenCode 技能，请克隆仓库（或下载它），然后从包含它的文件夹中执行：

```bash
git clone https://github.com/MrErov/idea-gatekeeper.git
mkdir -p ~/.config/opencode/skills
cp -r idea-gatekeeper ~/.config/opencode/skills/idea-gatekeeper
```

这些命令假定使用 POSIX shell（macOS、Linux 或 WSL）；在 Windows 上，请将文件夹复制到 `%USERPROFILE%\.config\opencode\skills\idea-gatekeeper`。

对于其他 harness 或聊天模型，将 [`SKILL.md`](SKILL.md)、[`CRITIC.md`](CRITIC.md)、[`ARCHITECT.md`](ARCHITECT.md) 和 [`SCORECARD.md`](SCORECARD.md) 加入上下文，并让它评估你的想法。[`templates/idea.template.md`](templates/idea.template.md) 是可选的输入模板。

然后发送想法：

```text
用 Idea Gatekeeper 评估这个商业想法：
<描述想法、用户、当前替代方案、证据和约束>
```

对于仓库功能，使用 `repo` 模式：`用 Idea Gatekeeper（repo 模式）评估这个仓库的功能提案：...`。对于黑客松或紧迫截止日期，使用下面的快速通道：3 个问题、单演示 MVP 和非目标。模式从请求中推断；如果不明确，技能会问一次。

技能会在聊天中返回产物，并询问是否保存。若要直接写入，请加上：*“将产物写入 `specs/idea-eval.md`。”*

## 黑客松快速通道

当团队只有几分钟而不是几天来决定构建什么时，使用快速通道。它最多提出 3 个关键问题，裁剪到单演示 MVP，并要求一份 **不构建清单**。

1. **从截止时间开始。** 发送：`快速通道：我们在黑客松上还有 10 分钟。我们应该构建 <想法> 吗？` 技能会说明时间盒和致命假设，然后一次问一个问题（最多 3 个），一旦致命假设被确认就提前停止。
2. **用你知道的来回答。** 点名遇到问题的具体人群以及他们今天使用什么。模糊回答只算假设，不算证据；如果只有这些，裁决最高只能是 `PIVOT` 或 `REJECTED`。
3. **阅读裁决。** `REJECTED` 表示立即改变想法；`PIVOT` 表示先做最小实验或缩小演示范围；`APPROVED` 需要具体 MVP 以及 `partial` 或 `validated` 证据。
4. **如果继续，只构建 MVP。** 遵守单演示 MVP、退出标准和 **不构建清单**。如果团队想留记录，可以要求保存到 `specs/idea-eval.md`。

完整示例：[`examples/003-hackathon/`](examples/003-hackathon/idea.md) 对面向餐车的离线优先二维码菜单（虚构）运行快速通道，并在第 2 个问题后以 `PIVOT` 停止。

这只是范围和继续 / 转向 / 不构建的建议，不是市场调研，也不保证演示会成功或获奖。

## 实际效果

| 示例 | 模式 | 裁决 | 证据 | 说明了什么 |
| --- | --- | --- | --- | --- |
| [`001-business`](examples/001-business/idea.md) | `business` | `PIVOT` | `assumptions` | 仅有假设的证据会把裁决限制为 `PIVOT` |
| [`002-repo`](examples/002-repo/idea.md) | `repo` | `APPROVED` | `partial` | 只读检查仓库并复用现有代码 |
| [`003-hackathon`](examples/003-hackathon/idea.md) | `business`、快速通道 | `PIVOT` | `assumptions` | 致命假设被确认后，在第 2 个问题提前结束 |

[`examples/001-business/`](examples/001-business/idea.md) 是对虚构商业想法 LatePay 的完整演练（名称和数字均为示例）。它的评估开头如下：

```yaml
---
phase: -1-idea-eval
mode: business
status: PIVOT
viability_score: 6
overengineering_risk: MEDIUM
mvp_ready: true
evidence_level: assumptions
---
```

证据只有假设，因此裁决规则把结果限制为 `PIVOT`；下一步是在写代码之前做最小实验。完整输出在 [`examples/001-business/idea-eval.md`](examples/001-business/idea-eval.md)。[`examples/002-repo/`](examples/002-repo/idea.md) 展示了 `repo` 模式：一个由文件和 issue 支撑的功能，被评为 `APPROVED`，证据为 `partial`。

## 工作原理

<p>
  <img src="readme/assets/workflow.svg" width="100%" alt="工作流：CRITIC（致命假设）、ARCHITECT（MVP 和非目标）、SCORECARD（YAML 裁决）以及产物 specs/idea-eval.md。如果 CRITIC 确认致命假设，会以 REJECTED 或 PIVOT 提前停止。">
</p>

主路径是 **CRITIC → ARCHITECT → SCORECARD → 产物**。CRITIC 陈述致命假设并一次问一个问题，最多 5 个（快速通道 3 个）；如果致命假设在第 1 或第 2 个问题中被确认，就提前停止并提议 `REJECTED` 或 `PIVOT`。提前结束仍会输出完整产物，未回答的问题记录为开放风险。ARCHITECT 随后定义最小 MVP、最小实验、新增活动部件最少的栈，以及强制的 **不构建清单**。SCORECARD 写入带 YAML frontmatter 的产物；裁决只来自 frontmatter，正文负责解释。

## 裁决与证据

| `status` | 含义 | 典型下一步 |
| --- | --- | --- |
| `APPROVED` | 问题可信、MVP 具体、没有更简单的替代方案；需要 `mvp_ready: true` 以及 `partial` 或 `validated` 证据 | 如果人类负责人决定继续，进入上下文和规范阶段 |
| `PIVOT` | 问题可能真实，但方法、范围或证据不足；当证据只有假设时这是最高裁决 | 运行最小实验，然后重新评估 |
| `REJECTED` | 致命假设被确认、没有令人信服的问题，或更简单的替代方案已经解决 | 不要构建；只有新证据出现时才重新打开 |

`viability_score`（1–10）衡量假设成立时的潜力，不是置信度；`evidence_level` 记录评估背后的真实世界证据。完整规则见 [`SCORECARD.md`](SCORECARD.md)。

- `assumptions`：仅基于想法文本或信念；没有外部证据。
- `partial`：有一些真实信号（个人经验、仓库文件或 issue、少数用户、观察到的支出），但仍有关键缺口。
- `validated`：意见之外的真实世界证据（访谈、实测使用、仓库指标、付款或承诺）。

## 产物契约

每个产物都以且仅以这些 YAML 键开头：`phase`（`-1-idea-eval`）、`mode`（`business` | `repo`）、`status`（`APPROVED` | `PIVOT` | `REJECTED`）、`viability_score`（1–10 的整数）、`overengineering_risk`（`LOW` | `MEDIUM` | `HIGH`）、`mvp_ready`（`true` | `false`）和 `evidence_level`（`assumptions` | `partial` | `validated`）。推荐路径是 `specs/idea-eval.md`。

一致性规则：`evidence_level: assumptions` 只能得到 `PIVOT` 或 `REJECTED`；`APPROVED` 需要 `mvp_ready: true` 以及 `partial` 或 `validated` 证据；高 `viability_score` 永远不能压过低证据。

[`AGENTS.md`](AGENTS.md) 为下游代理定义了一份仅文档性的契约：只读取 frontmatter 获取裁决，将缺失文件视为“无评估”，将格式错误的 frontmatter 视为未批准，并且绝不编辑裁决。本仓库中没有任何东西强制执行该契约。

## 局限

- **不是市场调研。** 默认不浏览网页、不估算市场规模、不验证竞争对手。
- **证据是自我声明的。** `evidence_level` 记录技能或用户能展示的内容，不是密码学证明。
- **裁决只是建议。** 人类负责人（在技能文件中称为 Navigator）拥有决定权，可以用新证据推翻它。
- **没有自动关卡。** 下游代理必须主动选择接入；这里没有任何东西强制 `APPROVED`、`PIVOT` 或 `REJECTED`。
- **示例仅供参考。** 示例中的名称、仓库、issue 和数字均为虚构。
- **Alpha。** 版本 `0.1.0` 是首个发布；可能会有小幅调整。

## 先前工作

| 项目 | 重点 | Idea Gatekeeper 的不同之处 |
| --- | --- | --- |
| [`idea-validator-claude-skill`](https://github.com/ananyam11/idea-validator-claude-skill) | 生成 7 标签页商业想法分析产物的 Claude 技能 | 增加 `repo` 模式，以及带 YAML 裁决的简短 Markdown 产物，而不是多标签页产物 |
| [`jtbd-idea-validator-agent`](https://github.com/jmanhype/jtbd-idea-validator-agent) / [`AI-Startup-Idea-Validator`](https://github.com/Nikki03-tech/Ai-startup-idea-validator) | 带 Python 运行时的验证代理（例如 Jobs-to-be-Done 流程或多代理调研与 MVP 建议） | 纯 Markdown；没有运行时、依赖或基础设施 |
| [`idea-scout`](https://github.com/Mathews-Tom/idea-scout) | 带并行市场调研、竞争分析和评分 GO/CAUTION/NO-GO 报告的验证流程 | 一个轻量技能，3–5 个有针对性的问题，没有自动调研 |
| 规范驱动开发工具，例如 [`mcp-server-spec-driven-development`](https://github.com/formulahendry/mcp-server-spec-driven-development) 和 [Keel Nav](https://github.com/MrErov/keel-nav) | 在编码前组织规范和实现流程 | 在任何规范存在之前或 Phase 0 之前运行：决定想法是否值得一个规范；互补而非替代 |

如果你需要市场规模测算或多代理调研，请使用调研工具。Idea Gatekeeper 用于快速的继续 / 转向 / 不构建决策。

## 与 Keel Nav 和 Poseidon Agent 的关系

Idea Gatekeeper 是可选的预检伙伴，不是 [Keel Nav](https://github.com/MrErov/keel-nav) 五阶段流程中的一个阶段，也不会修改 Keel Nav 或 [Poseidon Agent](https://github.com/MrErov/poseidon-agent)。

- Keel Nav 的 Goldfish Audit（Phase 1）针对仓库审查**规范**；Idea Gatekeeper 在任何规范存在之前审查**想法**。
- Poseidon Agent 目前不读取 `specs/idea-eval.md`。[`AGENTS.md`](AGENTS.md) 契约为任何未来选择接入的代理或工作流提供。

## 状态与贡献

Alpha `0.1.0`。变更记录在 [`CHANGELOG.md`](CHANGELOG.md)；贡献规则在 [`CONTRIBUTING.md`](CONTRIBUTING.md)。

## 许可证

MIT。见 [`LICENSE`](LICENSE)。
