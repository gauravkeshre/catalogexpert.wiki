# Local catalog cache

> Current working-tree cache writes app records separately in one IndexedDB transaction.

## Storage format

Database `catalog-explorer`, object store `snapshots`, schema version 1. Snapshot format v2 stores metadata at key `latest`, plus per-app definition and entitlement records. Metadata tracks record counts, sources, capture date, and warnings. Reader validates Maps/Sets, counts, dates, and shape. It accepts legacy v1 single-record snapshots; successful refresh writes v2.

Writes clear and rewrite all records transactionally. Serialization failures or transaction aborts leave the previous persisted snapshot intact. Per-app records avoid the per-record size limit exercised in tests.

## Runtime

Startup reads local cache before requesting remote feeds. Manual Refresh bypasses cache. Empty/failed refresh preserves old data; partial-source warnings are cached. There is no expiration. Browser profile, origin, and port scope storage. This does not cache the app shell; images may still require network.

## Audit status

The cache change is uncommitted in the audited `develop` checkout. `tests/dashboard.spec.js` covers v1 migration, size constraints, failures, reloads, and rollback. Full suite: 142 passed. See [Current implementation audit](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-status).

## Related

- [Catalog loading and data boundaries](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-10-catalog-loading)
- [Acceptance coverage](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-product-acceptance)
- [Code locations](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-code)
