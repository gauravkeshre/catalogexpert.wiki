# Capability baseline

> The current checkout is a client-side catalog browser with local persistence and structured queries.

## Product behavior

Implemented and exercised: anonymous catalog loading; Library, Advanced, Entitlement States, and Settings; search and ring filtering; six capability presets plus hidden SPFx preset; nested query groups; browser-saved query definitions; app detail variants; full and selected-field JSON exports; theme/display preferences; IndexedDB catalog snapshot and manual full-catalog refresh.

Definition groups, searchable property-path inspection, temporary muted-value reveal, and configurable query tiles are implemented. See [Interface foundation](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-01-interface-overhaul)–[macOS launcher audit](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-08-macos-launcher).

## Boundaries

No sign-in, MT collector, import, compare, selected-app refresh, manifest checker, or query import/export exists in the audited UI. Queries and preferences use localStorage; the catalog snapshot uses IndexedDB. The cache change in the audited worktree is uncommitted. Synthetic tests do not establish live feed availability. See [Acceptance coverage](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-product-acceptance).

## Related

- [Architecture and invariants](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-decisions-architecture)
- [Experience and visual direction](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-design-experience)
- [Current implementation audit](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-status)
- [Acceptance coverage](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-product-acceptance)
- [Roadmap](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-product-roadmap)
