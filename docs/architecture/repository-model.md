# Repository Model

A Lab can keep accepted Lean modules and draft proofs within its own repository. The Vault stores reviewed explanations and links to the exact source, declaration and revision. Reusable standalone libraries can be referenced as ordinary pinned dependencies.

Each repository has one durable role.

| Repository class | Owns | Does not own |
| --- | --- | --- |
| ResearchFabric | public architecture, philosophy, manifests, navigation | template source or runtime state |
| Research Vault Template | generic cross-project knowledge structure and workflows | project experiments or adopted project design |
| Research Design Lab Template | generic executable project-research structure and workflows | cross-project canonical knowledge |
| Research Publication Template | generic collection structure and workflows for independently versioned papers and theses | scientific decisions or permission to publish |
| Specialized instances | their own knowledge, project or publication state | template roadmap completion |
| Private pair coordination | roadmap, pair state, decisions, compact receipts | component source, smoke, assets |

A publication collection can cite a specific source revision, evidence record or declaration with its access limits. The originating Lab retains its project evidence and scientific decisions. Keep private authoring and any authorized public snapshot in separate Git histories. People confirm authorship, rights and disclosure before sharing or submitting any material.

Template upgrades are deliberate instance decisions. Repositories exchange checked references and approved artifacts through explicit handoffs. Git records provenance and review history. Scientific validity depends on methods, evidence and human review.

