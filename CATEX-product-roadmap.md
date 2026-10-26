# Roadmap

> Current priorities for Catalogue Explorer.

## Direction

Use the CatalogExpert fork. Current checkout is React/Vite; product architecture remains flexible. Verify worktree features against [Current implementation audit](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-status).

## Kanban

```mermaid
flowchart LR
    subgraph todo["TO DO"]
        variants["Preserve same-audience variants"]
        transfer["Define dataset/query transfer"]
        auth["Prove collector authorization"]
        unknown["Decide tri-state query semantics"]
    end
    subgraph doing["IN PROGRESS"]
        none["No active work recorded"]
    end
    subgraph done["REPORTED DONE"]
        core["Browser, query, cache, UX"]
    end
```
<span style="color: gray"><em>Figure SAA002 - Catalogue Explorer roadmap kanban.</em></span>

## TODO

- Decide [Prompt-to-query proposal](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-09-prompt-search).
- Resolve variant preservation and dataset transfer.
- Decide query Unknown semantics.
- Decide MT collector need and authorization.
- Track remaining gaps in [Acceptance coverage](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-product-acceptance).

Do not implement MT collection before approved access and secret handling. See [Coverage and variants](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-research-coverage-and-variants) and [Risks and open questions](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-research-open-questions).

## Related

- [Architecture and invariants](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-decisions-architecture)
- [Capability baseline](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-capabilities)
- [Current implementation audit](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-status)
- [Design artifacts](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-design-artifacts)
- [Risks and open questions](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-research-open-questions)
