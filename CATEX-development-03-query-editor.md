# Query editor

> Structured, schema-aware filters are implemented; prompt conversion remains a placeholder.

## Editor

Simple mode combines conditions with AND. Advanced mode supports All/Any/None groups and nested groups. Switching to Simple is disabled if it would lose OR or nesting. Presets load editable conditions. Run applies the draft; previous results remain until re-run. Empty root means all apps; empty nested groups and blank required values are rejected.

## Fields and evaluation

Known optional fields combine with observed fields/types. Selectors traverse objects and arrays. Operators vary by type; strings are case-insensitive/literal, numbers compare numerically, arrays support counts and Any/All item rules, and nested item rules constrain the same item. Boolean No means explicit false. Matching is per variant and ring.

Bot-only excludes all other detected supported capabilities. SPFx matches `{teamSiteDomain}` / `{mySiteDomain}` in selected tab and extension URLs. It is a heuristic, hidden from default tiles.

## Gaps

Evaluator is two-valued, not proposed True/False/Unknown. Negative text operators and `empty` can match missing/null fields. Saved queries persist in localStorage; no query import/export. Prompt tab is a tested TODO. See [Prompt-to-query proposal](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-09-prompt-search).

## Evidence

`src/lib/app-query.js`, `app-definition-schema.js`; `tests/app-query.spec.js`, `tests/advanced.spec.js`.

## Related

- [Product specification](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-product-specification)
- [Acceptance coverage](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-product-acceptance)
- [Configurable query tiles](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-04-query-tiles)
