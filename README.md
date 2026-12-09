<p align="center">
  <img src="docs/assets/brand/research-fabric-logo.svg" width="460" alt="ResearchFabric" />
</p>

<p align="center"><strong>A Git-native research fabric for durable human-agent scientific work.</strong></p>

<p align="center">English | <a href="README.zh-CN.md">简体中文</a></p>

<p align="center">
  <a href="https://github.com/JerrySkywalker/ResearchFabric/actions/workflows/docs.yml"><img src="https://github.com/JerrySkywalker/ResearchFabric/actions/workflows/docs.yml/badge.svg" alt="Documentation checks" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-405f75.svg" alt="MIT License" /></a>
  <a href="components/manifest.yaml"><img src="https://img.shields.io/badge/core%20templates-2-2d8075.svg" alt="Two core templates" /></a>
</p>

<p align="center"><a href="MANIFESTO.md">Manifesto</a> · <a href="docs/architecture/overview.md">Architecture</a> · <a href="#repository-design">Repository design</a> · <a href="docs/philosophy/README.md">Philosophy</a> · <a href="CONTRIBUTING.md">Contributing</a></p>

![ResearchFabric weaves knowledge and evidence into durable research continuity while preserving distinct authorities.](docs/assets/brand/research-fabric-banner.svg)

> Research state should outlive a chat, an agent, a provider, a workstation, and the assumptions of a single session.

## Repository design

| Public repository | Role | What it maintains | Stable reference |
| --- | --- | --- | --- |
| [ResearchFabric](https://github.com/JerrySkywalker/ResearchFabric) | Project portal | Public architecture, documentation and compatibility guidance | [Compatibility set](compatibility/release-set.example.yaml) |
| [research-vault-template](https://github.com/JerrySkywalker/research-vault-template) | Core · RVT | Starter structure for reviewed literature, terminology and methods shared across projects | [v1.2.0](https://github.com/JerrySkywalker/research-vault-template/releases/tag/v1.2.0) |
| [research-design-lab-template](https://github.com/JerrySkywalker/research-design-lab-template) | Core · RDLT | Starter structure for project hypotheses, experiments, evidence and Owner decisions | [v1.3.0](https://github.com/JerrySkywalker/research-design-lab-template/releases/tag/v1.3.0) |
| [research-publication-template-public](https://github.com/JerrySkywalker/research-publication-template-public) | Optional · RPT | Starter structure for independently versioned manuscripts and their evidence references | [v0.1.1](https://github.com/JerrySkywalker/research-publication-template-public/releases/tag/v0.1.1) |

**Templates and instances.** Each Vault, Design Lab or publication collection created from a template has its own Git history, access policy and upgrade decisions. A Lab owns its project evidence and decisions. Reviewed reusable findings can enter a Vault. A separate publication collection can use reviewed evidence references. Development coordination records roadmap and release decisions separately. [Repository model](docs/architecture/repository-model.md) · [Choose and adopt a template](#start-with-a-repository).

## Why ResearchFabric?

AI-assisted science needs a durable place for questions, evidence, knowledge, terminology, and explicit decisions. Conversation can help produce that state, but conversation is not the state itself. ResearchFabric is an opinionated, minimal-infrastructure approach to AI4S and agent-native research: Markdown and structured metadata, Git review, direct native tools, explicit evidence, and visible authority boundaries.

It treats AI agents as replaceable research assistance and execution substrates. Agents may search, synthesize, implement admitted experiments, and propose interpretations. They do not turn model output into evidence or silently make scientific decisions.

## Architecture

```mermaid
flowchart LR
  S[Sources and bibliography] --> V[Research Vault instance<br/>cross-project semantic knowledge]
  V --> P[Project portals and reusable methods]
  Q[Questions and hypotheses] --> L[Research Design Lab instance<br/>executable project research state]
  L --> E[Experiments, evidence, decisions]
  E -->|reviewed reusable knowledge| V
  V -->|context and methods| L
  H[Human scientific authority] --> L
  E -->|reviewed evidence references| R[Optional publication collection<br/>independent manuscript repository]
  H -->|author, rights, disclosure decisions| R
  A[Replaceable agents and tools] --> V
  A --> L
```

Knowledge and evidence are connected, not interchangeable. The Vault captures reviewed meaning that can travel across projects. The Design Lab keeps a project's hypotheses, methods, runs, evidence, failures, and adopted decisions executable and traceable. Zotero and large-asset systems remain authoritative for the data they manage.

## The Template Pair

The [component manifest](components/manifest.yaml) defines RVT and RDLT as the two core components. Both can be adopted and released independently. The [current compatibility set](compatibility/release-set.example.yaml) includes RVT v1.2.0 and RDLT v1.3.0. The [v1.2.0 coordinated pair](compatibility/release-set.v1.2.0.yaml) remains a historical baseline. The optional publication template has its own release cycle.

## Optional hierarchical research knowledge

RDLT v1.3.0 adds optional Hierarchical Research Knowledge (HRK). It organizes project knowledge by research scope while preserving the authority of the underlying evidence and approvals.

| Capability | Purpose |
| --- | --- |
| Hierarchical Research Memory | Supports a Lab root and research-object scopes when needed |
| Research Baselines | Records research settings with stable IDs, boundaries and fixed sources |
| Research Lineage | Tracks research events, object identities, relationships, changes and unsuccessful directions |
| Knowledge Loading | Uses exact approvals and access scope for cold start, routine work and topic review |
| Branch-independent Research Recovery | Rebuilds the research narrative from approved views and indexes and retrieves evidence from fixed sources or verified durable archives |

Existing single-layer rf.memory/1 workflows remain compatible. Labs with no Memory can also keep their current workflow. Each Lab chooses whether to adopt HRK through its own review. RVT remains at the compatible v1.2.0 release. [RDLT v1.3.0 release](https://github.com/JerrySkywalker/research-design-lab-template/releases/tag/v1.3.0) · [HRK contract at the exact release commit](https://github.com/JerrySkywalker/research-design-lab-template/blob/bcbc55b1e8e7c5f76f021b8b9d92d4a2c2e49d0b/docs/RESEARCH_MEMORY.md#optional-hierarchical-research-knowledge).

## Optional publication template

The Research Publication Template (RPT) provides an independent repository for a collection of papers and a thesis. Publications have their own versions, claims, and dependencies. The stable template supports mathematical LaTeX including a bounded AMS article profile, optional pinned Lean/Mathlib and bounded computation, and selective local archives for authored synthetic examples. The Vault continues to own shared knowledge and the Design Lab continues to own project research and evidence.

RPT has its own release cycle. Real research content, authorship, rights, disclosure, and submission each require human review and authorization. [RPT v0.1.1 release](https://github.com/JerrySkywalker/research-publication-template-public/releases/tag/v0.1.1) · [Bilingual quickstart](https://github.com/JerrySkywalker/research-publication-template-public/blob/v0.1.1/docs/ADOPTION-QUICKSTART.md).

## Start with a repository

| If you need to | Start here |
| --- | --- |
| Keep reviewed terminology, sources, and methods reusable across projects | [Create a Research Vault from the template](https://github.com/JerrySkywalker/research-vault-template/generate). Set the repository identity and visibility, then follow the [Vault specialization guide](https://github.com/JerrySkywalker/research-vault-template/blob/v1.2.0/docs/SPECIALIZATION.md). |
| Maintain one project's questions, runs, evidence, and decisions | [Create a Research Design Lab from the template](https://github.com/JerrySkywalker/research-design-lab-template/generate). Follow the [Lab specialization guide](https://github.com/JerrySkywalker/research-design-lab-template/blob/v1.3.0/docs/SPECIALIZATION.md) and record the exact generation release. |
| Start an independent collection of papers and a thesis | Use the [RPT v0.1.1 source ZIP](https://github.com/JerrySkywalker/research-publication-template-public/releases/download/v0.1.1/research-publication-template-v0.1.1.zip) and [SHA-256 checksums](https://github.com/JerrySkywalker/research-publication-template-public/releases/download/v0.1.1/SHA256SUMS). Follow the [bilingual quickstart](https://github.com/JerrySkywalker/research-publication-template-public/blob/v0.1.1/docs/ADOPTION-QUICKSTART.md) to verify the ZIP and source commit, initialize a fresh Git repository, and record its origin. |
| Review a template update for an existing repository | Start from the recorded reconciliation point. Compare that exact template release, the target release, and the current instance. Preserve project state and record the reviewed dispositions before advancing reconciliation. [Vault upgrades](https://github.com/JerrySkywalker/research-vault-template/blob/v1.2.0/docs/UPGRADE.md) · [Lab upgrades](https://github.com/JerrySkywalker/research-design-lab-template/blob/v1.3.0/docs/UPGRADE.md). |

## How research moves through the Lab

```mermaid
flowchart LR
  Q["Question and candidate hypothesis"] --> P["Admitted method and inputs"]
  P --> R["Run and record outputs or failures"]
  R --> H{"Human evidence review"}
  H -->|Evidence admitted| I["Interpretation with limits"]
  H -->|Revision needed| P
  I --> D["Explicit Owner decision"]
  I --> V["Separate review for reusable Vault knowledge"]
```

A run records exact inputs, method, tool versions, and what the result can support. Git preserves changes and review history. Obsidian can help navigate Vault notes, Zotero can manage bibliography and attachments, and large artifacts can stay in external storage with stable references and checksums. These tools are optional and retain their own authority over the data they manage.

## Optional research tools and skills

See [optional research tools](docs/optional-research-tools.md) for portable records used in context recovery, native computation, asset checks and research figures.

## Optional formal mathematics

Use the [Design Lab formal mathematics guide](https://github.com/JerrySkywalker/research-design-lab-template/blob/v1.2.0/docs/FORMAL_MATHEMATICS.md) if a claim benefits from machine checking. A Mathematical Blueprint records the question, definitions, assumptions, and target. The optional Lean/Mathlib example pins its toolchain and dependencies, compares the theorem and dependent definitions to a reviewed lock, and audits transitive axioms. The check covers the formal statement under the recorded assumptions. Human review still governs its meaning and evidence admission, and the Owner decides what the project adopts.

Start with the public [odd-sum Blueprint](https://github.com/JerrySkywalker/research-design-lab-template/blob/v1.2.0/examples/formal-mathematics/BLUEPRINT.md) and [verification method](https://github.com/JerrySkywalker/research-design-lab-template/blob/v1.2.0/examples/formal-mathematics/METHOD.md). A [Vault mathematical note](https://github.com/JerrySkywalker/research-vault-template/blob/v1.2.0/docs/MATHEMATICS.md) can independently link reusable meaning to an exact repository, revision, path, and declaration. Ordinary Vault and Lab use requires no Lean installation.


## Principles

- Research state is not chat history.
- Knowledge is not evidence.
- Assistant recommendation is not an Owner or scientific decision.
- Git makes state durable and reviewable; Git is not proof.
- Research identity should survive providers, agents, machines, sessions, and time.
- Use external bibliography and durable-asset authorities without copying everything into Git.
- Prefer minimal, inspectable infrastructure over middleware without a demonstrated need.

## Maturity

The current stable combination is RVT v1.2.0 and RDLT v1.3.0. The Vault retains exact project references and reviewed knowledge promotion. The Lab adds optional HRK alongside optional project memory, scientific problem records, evidence checks, figures and formal mathematics. Ordinary Lab and Vault work still uses Git and Markdown. Human review governs evidence and scientific decisions. [Vault v1.2.0](https://github.com/JerrySkywalker/research-vault-template/releases/tag/v1.2.0) · [RDLT v1.3.0](https://github.com/JerrySkywalker/research-design-lab-template/releases/tag/v1.3.0) · [Independently versioned Research Publication Template v0.1.1](https://github.com/JerrySkywalker/research-publication-template-public/releases/tag/v0.1.1).

Maintenance is driven by observed defects, compatibility requirements, and documented user needs. Use the release links for the qualified snapshots.

## Documentation

- [Documentation map](docs/README.md)
- [Architecture overview](docs/architecture/overview.md)
- [Product topology](docs/architecture/product-topology.md)
- [Repository model](docs/architecture/repository-model.md)
- [Philosophy](docs/philosophy/README.md)
- [Stable compatibility set](compatibility/release-set.example.yaml)
- [Historical v1.2.0 coordinated pair](compatibility/release-set.v1.2.0.yaml)
- [v1.1.0 compatibility set](compatibility/release-set.v1.1.0.yaml)
- [v1.0.0 compatibility set](compatibility/release-set.v1.0.0.yaml)

## Contributing and license

Read [CONTRIBUTING.md](CONTRIBUTING.md) before proposing changes. ResearchFabric is licensed under the [MIT License](LICENSE); the [Simplified-Chinese translation](LICENSE.zh-CN.md) is unofficial and the English license controls.
