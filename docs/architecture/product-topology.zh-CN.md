# 产品拓扑

两个核心模板都支持可选的形式化数学工作流。项目可以在自己的 Lab 启用 Lean/Mathlib，并在 Vault 中保存精确的形式化引用。工具链由项目自主选定并锁定。

ResearchFabric 说明两个核心模板和一个可选出版物模板。

```text
ResearchFabric（公共门户；非组件）
├── 核心模板（当前兼容版本）
│   ├── RVT v1.2.0：研究知识库模板
│   └── RDLT v1.3.0：研究设计实验室模板
└── 可选、独立发行
    └── RPT：研究出版物模板 v0.1.1
```

RVT 负责跨项目语义知识、文献理解、可复用方法、术语、知识地图和项目门户。RDLT 负责具体项目的假设、方法、实验、运行证据、失败、验证和显式采纳的决策。

基于 RPT 生成的合集管理各出版物的版本、文稿、证据引用及已授权工件。RPT 模板拥有独立的 Git 历史与发行周期。当前稳定版为 [v0.1.1](https://github.com/JerrySkywalker/research-publication-template-public/releases/tag/v0.1.1)。[组件清单](../../components/manifest.yaml)和[兼容版本集](../../compatibility/release-set.example.yaml)记录两个核心模板。

ResearchFabric 负责公共说明与导航。独立的私有协调仓库可以保存开发决策和回执。门户、模板和生成的实例各自拥有源码与生命周期。

## 仓库角色

![公开门户、核心模板、可选出版合集和工具的职责](../assets/architecture/repository-roles.svg)

[可编辑图件](../assets/architecture/repository-roles.drawio)
