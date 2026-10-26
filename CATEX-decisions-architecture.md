# Architecture and invariants

> The fork is the current product base; product requirements do not make future architecture decisions.

## Status

The audited checkout is React/Vite with IndexedDB catalog snapshots and localStorage preferences/queries. This describes current implementation, not a requirement to keep these technologies. The product brief leaves framework, database, hosting, and service choices open; changing them requires a deliberate decision.

## Flow

```mermaid
flowchart LR
    A[Anonymous catalog config] --> B[Configured definitions and entitlement states]
    B --> C[Local IndexedDB snapshot]
    C --> D[Search and local saved queries]
    D --> E[Details and JSON export]
    F[Future authorized account capture] -. must remain isolated .-> G[Future dataset boundary]
```
<span style="color: gray"><em>Figure SAA001 - Catalogue Explorer data flow and optional isolated MT collection.</em></span>

## Invariants

Configured catalog states are not effective user entitlements. Current app stores one definition per app/audience and may overwrite same-audience source variants; retaining every variant is a product requirement, not current behavior. Preserve provenance. Keep MT authorization distinct and optional. NJM's BFF and MTJM's SQLite service remain proposals, not adopted requirements. See [Catalog loading and data boundaries](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-10-catalog-loading).

## Related

- [Capability baseline](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-capabilities)
- [Current implementation audit](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-status)
- [Sources and entitlements](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-research-sources-and-entitlements)
- [Coverage and variants](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-research-coverage-and-variants)
- [Risks and open questions](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-research-open-questions)
