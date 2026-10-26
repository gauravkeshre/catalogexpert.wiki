# Coverage and variants

> Large catalog counts and successful requests do not prove complete inventory coverage.

## Historical measurements

MTJM measured 4,097 app IDs across CatalogExpert audiences, 204 matched to configured entitlements, and 1,092 unique apps/1,136 variants in a separate POC snapshot. These dated scopes differ and do not describe the current feed.

Older CatalogExpert entitlement cards previewed eight items; unfiltered search did not. The POC capped hydration at 1,000 IDs. Current UI previews up to five desktop/four mobile apps but shows full unique-app counts.

Current loader stores one definition per app/audience, so same-audience variants may overwrite. Query conditions apply within a variant, but evaluation is two-valued rather than True/False/Unknown. Report discoveries, matches, failures, and previews separately. See [Query editor](https://github.com/gauravkeshre/catalogexpert/wiki/Query-editor) and [Catalog loading and data boundaries](https://github.com/gauravkeshre/catalogexpert/wiki/Catalog-loading-and-data-boundaries).

## Related

- [Sources and entitlements](https://github.com/gauravkeshre/catalogexpert/wiki/Sources-and-entitlements)
- [Product specification](https://github.com/gauravkeshre/catalogexpert/wiki/Product-specification)
- [History and inspiration](https://github.com/gauravkeshre/catalogexpert/wiki/History-and-inspiration)
