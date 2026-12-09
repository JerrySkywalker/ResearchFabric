<p align="center">
  <img src="docs/assets/brand/research-fabric-logo.svg" width="460" alt="ResearchFabric" />
</p>

<p align="center"><strong>面向持久人机协作科研的 Git 原生研究织体。</strong></p>

<p align="center"><a href="README.md">English</a> | 简体中文</p>

<p align="center">
  <a href="https://github.com/JerrySkywalker/ResearchFabric/actions/workflows/docs.yml"><img src="https://github.com/JerrySkywalker/ResearchFabric/actions/workflows/docs.yml/badge.svg" alt="文档检查" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-405f75.svg" alt="MIT 许可证" /></a>
  <a href="components/manifest.yaml"><img src="https://img.shields.io/badge/core%20templates-2-2d8075.svg" alt="两项核心模板" /></a>
</p>

<p align="center"><a href="MANIFESTO.zh-CN.md">宣言</a> · <a href="docs/architecture/overview.zh-CN.md">架构</a> · <a href="#仓库设计">仓库设计</a> · <a href="docs/philosophy/README.zh-CN.md">理念</a> · <a href="CONTRIBUTING.zh-CN.md">贡献</a></p>

![ResearchFabric 在保持不同权威边界的同时，将知识与证据编织为持久研究连续性。](docs/assets/brand/research-fabric-banner.zh-CN.svg)

> 研究状态应当跨越聊天、智能体、供应商、工作站以及单次会话的假设而持续存在。

## 仓库设计

| 公开仓库 | 角色 | 管理什么 | 稳定版本与入口 |
| --- | --- | --- | --- |
| [ResearchFabric](https://github.com/JerrySkywalker/ResearchFabric) | 项目门户 | 公开架构、文档和兼容性指引 | [兼容版本集](compatibility/release-set.example.yaml) |
| [research-vault-template](https://github.com/JerrySkywalker/research-vault-template) | 核心 · RVT | 为跨项目文献、术语与方法提供结构和审查流程 | [v1.2.0](https://github.com/JerrySkywalker/research-vault-template/releases/tag/v1.2.0) |
| [research-design-lab-template](https://github.com/JerrySkywalker/research-design-lab-template) | 核心 · RDLT | 为项目假设、实验、证据和 Owner 决策提供结构和工作流 | [v1.3.0](https://github.com/JerrySkywalker/research-design-lab-template/releases/tag/v1.3.0) |
| [research-publication-template-public](https://github.com/JerrySkywalker/research-publication-template-public) | 可选 · RPT | 为按篇管理稿件版本和证据引用提供模板 | [v0.1.1](https://github.com/JerrySkywalker/research-publication-template-public/releases/tag/v0.1.1) |

**模板与实例。** 从模板建立的 Vault、Design Lab 和出版物合集各自管理 Git 历史、访问权限和升级决策。Lab 保存项目证据与决策。跨项目可复用的成果经审查后进入 Vault，独立的出版物合集使用经审查的证据引用。开发协调另行记录路线图和发行决定。[仓库模型](docs/architecture/repository-model.zh-CN.md) · [选择并采用模板](#从仓库开始)。

## 为什么需要 ResearchFabric？

AI 辅助科研需要一个持久承载问题、证据、知识、术语和显式决策的地方。对话可以帮助生成这些状态，但对话本身不是规范研究状态。ResearchFabric 是一种有明确立场、保持最小基础设施的 AI4S／智能体原生科研方法：使用 Markdown 与结构化元数据、Git 审查、直接调用原生工具，并明确区分证据与权威。

AI 智能体被视为可替换的研究协助与执行载体。它们可以检索、综合、执行已准入实验并提出解释，但不能把模型输出变成证据，也不能暗中作出科学决策。

## 架构

```mermaid
flowchart LR
  S[来源与参考文献] --> V[研究知识库实例<br/>跨项目语义知识]
  V --> P[项目门户与可复用方法]
  Q[问题与假设] --> L[研究设计实验室实例<br/>可执行项目研究状态]
  L --> E[实验、证据与决策]
  E -->|经审查的可复用知识| V
  V -->|上下文与方法| L
  H[人的科学权威] --> L
  E -->|经审查的证据引用| R[可选出版物合集<br/>独立稿件仓库]
  H -->|署名、权利与披露决策| R
  A[可替换智能体与工具] --> V
  A --> L
```

知识与证据彼此关联，但不可互换。Vault 保存能够跨项目传播的经审查含义；Design Lab 保持项目假设、方法、运行、证据、失败和已采纳决策的可执行性与可追溯性。Zotero 和大型资产系统继续对其管理的数据负责。

## 模板对

[组件清单](components/manifest.yaml)将 RVT 和 RDLT 列为两个核心组件。两者可独立采用和发行。[当前兼容组合](compatibility/release-set.example.yaml)包括 RVT v1.2.0 与 RDLT v1.3.0。[v1.2.0 模板对](compatibility/release-set.v1.2.0.yaml)保留为历史基线。可选出版物模板单独发行。

## 可选多级科研知识

RDLT v1.3.0 提供可选的多级科研知识（Hierarchical Research Knowledge，HRK）。它把项目知识按科研作用域组织，并保留各类证据及批准的原始权威。

| 能力 | 作用 |
| --- | --- |
| 多级科研记忆 | 支持 Lab 根作用域和按需配置的科研对象作用域 |
| 科研基线 | 用稳定标识、适用边界和固定来源给出可复核的研究设定 |
| 科研谱系 | 保留研究事件、对象身份及其关系，追踪变更和未成功的方向 |
| 知识加载 | 按权限和精确批准进行冷启动、日常与专题读取 |
| 分支独立科研恢复 | 从批准视图和索引恢复科研叙事，按固定来源或经核验的持久归档取回证据 |

现有单层 rf.memory/1 流程仍兼容。没有 Memory 的 Lab 也可沿用原有流程。各 Lab 通过自身的审查决定是否采用 HRK。RVT 继续使用兼容版本 v1.2.0。[RDLT v1.3.0 正式发行](https://github.com/JerrySkywalker/research-design-lab-template/releases/tag/v1.3.0) · [固定提交上的 HRK 合同](https://github.com/JerrySkywalker/research-design-lab-template/blob/bcbc55b1e8e7c5f76f021b8b9d92d4a2c2e49d0b/docs/RESEARCH_MEMORY.md#optional-hierarchical-research-knowledge)。

## 可选出版物模板

研究出版物模板（RPT）提供独立仓库，用于管理多篇论文和学位论文。每件出版物有独立版本、主张和依赖。稳定版支持数学 LaTeX 与受限 AMS 文章配置、可选的固定 Lean/Mathlib 及受限计算，以及面向自编合成示例的选择性本地归档。Vault 继续管理共享知识，Design Lab 继续管理项目科研与证据。

RPT 独立发行。真实科研内容、署名、权利、披露和投稿各需人工审查和授权。[RPT v0.1.1 发行](https://github.com/JerrySkywalker/research-publication-template-public/releases/tag/v0.1.1) · [中英采用指南](https://github.com/JerrySkywalker/research-publication-template-public/blob/v0.1.1/docs/ADOPTION-QUICKSTART.md)。

## 从仓库开始

| 你需要做什么 | 从这里开始 |
| --- | --- |
| 跨项目复用经审查的术语、来源和方法 | [从模板创建 Research Vault](https://github.com/JerrySkywalker/research-vault-template/generate)。确定仓库身份和可见性，再按 [Vault 实例化指南](https://github.com/JerrySkywalker/research-vault-template/blob/v1.2.0/docs/SPECIALIZATION.md) 操作。 |
| 维护一个项目的问题、运行、证据和决策 | [从模板创建 Research Design Lab](https://github.com/JerrySkywalker/research-design-lab-template/generate)。按 [Lab 实例化指南](https://github.com/JerrySkywalker/research-design-lab-template/blob/v1.3.0/docs/SPECIALIZATION.md) 记录确切的生成版本。 |
| 建立独立的论文与学位论文合集 | 获取 [RPT v0.1.1 源码 ZIP](https://github.com/JerrySkywalker/research-publication-template-public/releases/download/v0.1.1/research-publication-template-v0.1.1.zip) 和 [SHA-256 校验和](https://github.com/JerrySkywalker/research-publication-template-public/releases/download/v0.1.1/SHA256SUMS)。按[中英采用指南](https://github.com/JerrySkywalker/research-publication-template-public/blob/v0.1.1/docs/ADOPTION-QUICKSTART.md)核对 ZIP 与来源提交，初始化干净的 Git 仓库并记录生成来源。 |
| 审查既有实例的模板更新 | 从已记录的协调点出发，对比原模板发布版、目标发布版和当前实例。保留项目状态并记录每项审查处置，之后再推进协调点。[Vault 升级](https://github.com/JerrySkywalker/research-vault-template/blob/v1.2.0/docs/UPGRADE.md) · [Lab 升级](https://github.com/JerrySkywalker/research-design-lab-template/blob/v1.3.0/docs/UPGRADE.md)。 |

## 研究如何在 Lab 中推进

```mermaid
flowchart LR
  Q["问题和候选假设"] --> P["已准入的方法和输入"]
  P --> R["运行并记录输出或失败"]
  R --> H{"人工审查证据"}
  H -->|证据已准入| I["附带适用限制的解释"]
  H -->|需要修订| P
  I --> D["Owner 明确决策"]
  I --> V["单独审查可复用的 Vault 知识"]
```

运行记录包含确切输入、方法、工具版本和结果的适用范围。Git 保存变更和审查历史。Obsidian 可用于导航 Vault 笔记，Zotero 可管理参考文献和附件，大型工件可保存在外部存储，并使用稳定引用和校验值。这些都是可选工具，分别管理各自的数据。

## 可选科研工具与技能

参阅[可选科研工具](docs/optional-research-tools.zh-CN.md)，了解上下文恢复、原生计算、资产校验及科研图件所使用的可移植记录。

## 可选形式化数学

当命题适合机器检查时，可使用 [Design Lab 形式化数学指南](https://github.com/JerrySkywalker/research-design-lab-template/blob/v1.2.0/docs/FORMAL_MATHEMATICS.md)。数学蓝图记录研究问题、定义、假设和证明目标。可选的 Lean/Mathlib 示例固定工具链和依赖，按经审查的规范核对定理与依赖定义，并审计传递公理。检查的范围是在已记录假设下的形式化陈述。陈述的含义和证据准入由人工审查，项目采用什么由 Owner 决定。

可先阅读公开的[奇数求和蓝图](https://github.com/JerrySkywalker/research-design-lab-template/blob/v1.2.0/examples/formal-mathematics/BLUEPRINT.md)和[验证方法](https://github.com/JerrySkywalker/research-design-lab-template/blob/v1.2.0/examples/formal-mathematics/METHOD.md)。[Vault 数学笔记](https://github.com/JerrySkywalker/research-vault-template/blob/v1.2.0/docs/MATHEMATICS.md)可将可复用的含义关联到精确的仓库、提交、路径和声明。Vault 和 Lab 的日常使用无需安装 Lean。


## 原则

- 研究状态不是聊天历史。
- 知识不是证据。
- 助手建议不是 Owner 或科学决策。
- Git 使状态持久且可审查，但 Git 不是证明。
- 研究身份应跨越供应商、智能体、机器、会话和时间。
- 使用外部参考文献与持久资产权威，不要求把一切复制进 Git。
- 在没有明确需求时，优先采用最小且可检查的基础设施，而非中间件。

## 成熟度

当前稳定兼容组合为 RVT v1.2.0 与 RDLT v1.3.0。Vault 保留跨项目知识的精确引用与审查晋升；Lab 在可选项目记忆、问题记录、证据核验、图件和形式化数学之外加入可选 HRK。两套模板的普通工作流继续采用 Git 与 Markdown，证据准入及科学决策仍由人负责。[Vault v1.2.0](https://github.com/JerrySkywalker/research-vault-template/releases/tag/v1.2.0) · [RDLT v1.3.0](https://github.com/JerrySkywalker/research-design-lab-template/releases/tag/v1.3.0) · [独立发行的研究出版物模板 v0.1.1](https://github.com/JerrySkywalker/research-publication-template-public/releases/tag/v0.1.1)。

维护按已发现的缺陷、兼容性要求和有记录的用户需求开展。已验收快照以各版本发行链接为准。

## 文档

- [文档地图](docs/README.zh-CN.md)
- [架构概览](docs/architecture/overview.zh-CN.md)
- [产品拓扑](docs/architecture/product-topology.zh-CN.md)
- [仓库模型](docs/architecture/repository-model.zh-CN.md)
- [理念](docs/philosophy/README.zh-CN.md)
- [当前稳定兼容版本集](compatibility/release-set.example.yaml)
- [v1.2.0 模板对历史版本集](compatibility/release-set.v1.2.0.yaml)
- [v1.1.0 兼容版本集](compatibility/release-set.v1.1.0.yaml)
- [v1.0.0 兼容版本集](compatibility/release-set.v1.0.0.yaml)

## 贡献与许可证

提交修改前请阅读 [CONTRIBUTING.zh-CN.md](CONTRIBUTING.zh-CN.md)。ResearchFabric 采用 [MIT 许可证](LICENSE)；[简体中文译文](LICENSE.zh-CN.md) 仅供参考，英文原文具有控制效力。
