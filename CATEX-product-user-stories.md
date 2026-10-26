# User stories

> These are product outcomes; their status reflects the audited checkout, not requirement priority.

| ID | User need | Current outcome |
|---|---|---|
| US01 | Browse without signing in | Implemented: anonymous catalog feed loading |
| US02 | Inspect authorized enriched definitions | Partial: configured catalog definitions, no account-specific collector |
| US03 | Combine property conditions | Partial: nested conditions exist; three-valued Unknown semantics do not |
| US04 | Reuse named searches | Partial: browser-local saved query definitions; no query import/export |
| US05 | Browse saved data offline | Partial: catalog snapshot is cached; app shell and images are not |
| US06 | Import shared snapshots | Not implemented |
| US07 | Export selected apps safely | Partial: app JSON export exists; dataset transfer is not implemented |
| US08 | Refresh selected apps | Not implemented; refresh is full-catalog |
| US09 | Compare app variants | Not implemented; versions can be inspected, not compared side by side |
| US10 | Understand classification evidence | Partial: capability presets exist; result-level evidence is limited |
| US11 | Distinguish inventory and preview counts | Implemented: counts and tile previews are separate |
| US12 | Recover from collection failures | Partial: warnings and cache preservation exist; no cancellation workflow |
| US13 | Use all tasks with keyboard | Partial: controls support keyboard patterns; full workflow audit remains |
| US14 | Check a manifest before collection | Not implemented |
| US15 | Keep accounts and datasets isolated | Not implemented: no account/dataset library model |

Detailed criteria are tracked in [Acceptance coverage](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-product-acceptance). Product scope is in [Product specification](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-product-specification); tested boundaries are summarized in [Capability baseline](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-capabilities).
