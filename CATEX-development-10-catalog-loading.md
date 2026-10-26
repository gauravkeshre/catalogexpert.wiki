# Catalog loading and data boundaries

> The current app retrieves public/configured catalog feeds anonymously, not user-effective entitlements.

## Flow

On startup, app restores the IndexedDB snapshot if available. Otherwise `DataLoader` requests configuration for predefined audience groups, then definition feeds, then preconfigured-entitlement feeds. It deduplicates repeated URLs per page load. Fetch uses `credentials: omit`; no Microsoft sign-in or token acquisition is present.

Definitions are keyed by app ID and audience group. Each group map has one value per app/audience key; later loaded definitions can overwrite earlier entries. This does not preserve every same-audience source variant. Entitlement records are joined to catalog IDs and represent configured states, not proof of current installation or user access.

Successful URLs and audience associations are retained. Failed sources generate an incomplete-results warning; zero definitions produce an error. Source links are inspectable when statistics are enabled.

## Evidence

`js/data-loader.js`, `src/lib/catalog.js`; mocked failure and source tests in `tests/dashboard.spec.js`.

## Related

- [Sources and entitlements](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-research-sources-and-entitlements)
- [Coverage and variants](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-research-coverage-and-variants)
- [Local catalog cache](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-05-local-catalog-cache)
- [Risks and open questions](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-research-open-questions)
