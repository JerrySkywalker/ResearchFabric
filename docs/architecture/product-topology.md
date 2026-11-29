# Product Topology

The two core templates support optional formal mathematics. A project can enable Lean/Mathlib within its Lab. Exact formal references can appear in its Vault. The project chooses and pins its toolchain.

ResearchFabric documents two core templates and one optional publication template.

```text
ResearchFabric (public portal; non-component)
├── Core Pair v1.1.0
│   ├── RVT: Research Vault Template
│   └── RDLT: Research Design Lab Template
└── Optional, independently released
    └── RPT: Research Publication Template v0.1.0
```

RVT owns cross-project semantic knowledge, literature understanding, reusable methods, terminology, maps, and project portals. RDLT owns a project's hypotheses, methods, experiments, run evidence, failures, verification, and explicitly adopted decisions.

A collection generated from RPT manages per-publication versions, manuscripts, evidence references, and authorized outputs. The RPT template has its own Git history and release cycle. Its current stable release is [v0.1.0](https://github.com/JerrySkywalker/research-publication-template-public/releases/tag/v0.1.0). The [component manifest](../../components/manifest.yaml) and [compatibility set](../../compatibility/release-set.example.yaml) describe the two core templates.

ResearchFabric owns public explanation and navigation. A separate private coordination repository may preserve development decisions and receipts. The portal, templates, and repositories generated from them each have their own source and lifecycle.

