# Data lifecycle

> Keep original captures, variants, provenance, and failures understandable across imports and refreshes.

## Local datasets

Persist datasets, original captures, variants, provenance, collection reports, queries, and preferences. Keep confidential data local unless explicitly exported. Show storage scope, durability, and capacity limits. Separate cache deletion, dataset deletion, query deletion, and credential removal. Anonymous browsing remains usable without the optional collector; transfers between storage scopes require explicit action.

## Import and export

Preview import format, counts, limits, and confidentiality warning; reject invalid input with useful errors. Preserve imported provenance as unverified. Export selected apps or complete datasets, plus query import/export. Exclude tokens, cookies, passwords, and session credentials. Warn that payload contents may remain confidential. Imported URLs never decide where credentials are sent.

## Refresh and collection

Start with explicit refresh. Record source, audience, time, content identity, response status, and format version. Show successful, failed, cached, skipped, unsupported, and missing sources distinctly. Failed refresh retains old data and marks it stale; partial results remain usable. Selected-app refresh must not collect the full catalog. Cancellation retains successful captures. Deduplicate identical content without losing provenance; retain changed variants.

## Errors and evidence limits

Never turn network, quota, disk, parse, or transaction errors into empty success. Do not acknowledge a save before it commits. Explain browser eviction and offer export recovery. Request completion does not prove inventory completeness. Storage permissions do not imply encryption. See [Acceptance coverage](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-product-acceptance) and [Local catalog cache](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-05-local-catalog-cache).

## Related

- [Product specification](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-product-specification)
- [Sources and entitlements](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-research-sources-and-entitlements)
- [Coverage and variants](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-research-coverage-and-variants)
- [Risks and open questions](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-research-open-questions)
