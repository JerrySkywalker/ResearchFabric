# 架构概览

v1.2.0 的形式化数学工作流为可选。Lab 管理可执行证明及其运行证据。Vault 可以保存已审查的语义笔记并精确引用证明来源。

ResearchFabric 将持久研究职责分开，使每类状态都有明确权威。

```text
参考文献权威（例如 Zotero）                  持久大型资产权威
                    \                         /
                         引用与稳定标识
                              |
研究知识库模板 <--- 经审查的晋升与引用 ---> 研究设计实验室模板
跨项目知识                                  项目执行与证据
                              |
                      人授权；智能体协助
                              |
                        经授权的出版交接
                              |
                       可选的研究出版物合集
```

门户提供公共文档与导航。Vault 与 Design Lab 拥有独立仓库，可协同或独立发行。项目可使用 Vault 中经审查的知识和方法，经审查的项目洞见可通过显式引用晋升回 Vault。

Lab 可采用[多级科研知识](../../README.zh-CN.md#可选多级科研知识)维护作用域化的记忆、基线与谱系。批准来源和持久归档支撑脱离短期分支的恢复，Lab 继续管理项目的原始证据。

可选的研究出版物模板独立发行，提供管理论文及学位论文的独立合集。合集可以按确切版本引用 Lab 中经审查的证据，并说明访问和复现限制。进入合集的材料以及后续披露或投稿均由人授权。[RPT v0.1.1 采用指南](https://github.com/JerrySkywalker/research-publication-template-public/blob/v0.1.1/docs/ADOPTION-QUICKSTART.md)

该架构使用 Git 保存紧凑、可审查的状态。大型输出、参考文献数据库、托管附件和原生工具存储留在外部，通过稳定标识和来源信息引用。

## 科研工作流

![从来源、原生执行到证据核验与人工审查](../assets/architecture/research-modules.svg)

[可编辑图件](../assets/architecture/research-modules.drawio)
