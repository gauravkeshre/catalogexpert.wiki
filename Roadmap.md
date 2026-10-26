# Roadmap

> Current priorities for Catalogue Explorer.

## Direction

Use the CatalogExpert fork. Current checkout is React/Vite; product architecture remains flexible. Verify worktree features against [Current implementation audit](https://github.com/gauravkeshre/catalogexpert/wiki/Current-implementation-audit).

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

- Decide [Prompt-to-query proposal](https://github.com/gauravkeshre/catalogexpert/wiki/Prompt-to-query-proposal).
- Resolve variant preservation and dataset transfer.
- Decide query Unknown semantics.
- Decide MT collector need and authorization.
- Track remaining gaps in [Acceptance coverage](https://github.com/gauravkeshre/catalogexpert/wiki/Acceptance-coverage).

Do not implement MT collection before approved access and secret handling. See [Coverage and variants](https://github.com/gauravkeshre/catalogexpert/wiki/Coverage-and-variants) and [Risks and open questions](https://github.com/gauravkeshre/catalogexpert/wiki/Risks-and-open-questions).

## Related

- [Architecture and invariants](https://github.com/gauravkeshre/catalogexpert/wiki/Architecture-and-invariants)
- [Capability baseline](https://github.com/gauravkeshre/catalogexpert/wiki/Capability-baseline)
- [Current implementation audit](https://github.com/gauravkeshre/catalogexpert/wiki/Current-implementation-audit)
- [Design artifacts](https://github.com/gauravkeshre/catalogexpert/wiki/Design-artifacts)
- [Risks and open questions](https://github.com/gauravkeshre/catalogexpert/wiki/Risks-and-open-questions)
