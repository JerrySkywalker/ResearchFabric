# Architecture Overview

The v1.2.0 formal mathematics workflow is optional. A Lab keeps executable proofs and their run evidence. A Vault can store reviewed semantic notes that cite an exact proof source.

ResearchFabric separates durable research concerns so that each state has a clear authority.

```text
Bibliography authority (for example Zotero)     Durable large-asset authority
                    \                            /
                     references and identities
                              |
Research Vault Template <--- reviewed promotion ---> Research Design Lab Template
cross-project knowledge                              project execution and evidence
                              |
               humans authorize; agents assist
                              |
                   approved publication handoff
                              |
        optional Research Publication Template collection
```

The portal provides public documentation and navigation. Vault and Design Lab are independent repositories and can ship coordinated or independent releases. A project can use reviewed Vault knowledge and methods. A reviewed project insight can be promoted back through explicit references.

A Lab can adopt [hierarchical research knowledge](../../README.md#optional-hierarchical-research-knowledge) for scoped memory, baselines and lineage. Approved sources and durable archives support recovery without short-lived branches. The Lab retains authority for its original project evidence.

The optional Research Publication Template has an independent release cycle and provides a separate collection for papers and theses. A collection can cite reviewed Lab evidence at an exact version, with stated access and reproduction limits. People authorize the material transferred into the collection and any later disclosure or submission. [RPT v0.1.1 adoption guide](https://github.com/JerrySkywalker/research-publication-template-public/blob/v0.1.1/docs/ADOPTION-QUICKSTART.md)

The architecture uses Git for compact, reviewable state. Heavy outputs, bibliographic databases, managed attachments, and native tool stores remain external and are referenced through stable identities and provenance.

## Research workflow

![Scoped research workflow from source to evidence and human review](../assets/architecture/research-modules.svg)

[Editable diagram](../assets/architecture/research-modules.drawio)
