# Product specification

> Explore Teams apps beyond public manifests, with evidence, durable local data, and reusable searches.

## Sources and collection

Target anonymous catalog browsing, JSON import, and synthetic demo. Optional authorized collection may cover user, team, chat, channel, explicit app IDs, and templates when supported. Distinguish catalog discovery from hydrated definitions. Report discoveries, variants, successful/failed/skipped requests, limits, and source coverage. Do not claim complete inventory.

## Library and queries

Keep datasets locally, available without re-fetch. Isolate imported/account datasets by default. Show source, scope, capture time, freshness, provenance, and collection issues. Imported claims remain unverified. Search names, app IDs, title IDs, developers, versions, and observed properties. Provide typed, nested AND/OR filters; classification must expose evidence, and bot presence alone must not imply agent type. See [Query language](https://github.com/gauravkeshre/catalogexpert/wiki/Query-language).

Save query definitions rather than result snapshots. Support query editing and, in the target product, query import/export. Match all conditions within a single variant and preserve unknown source fields.

## Inspect and transfer

Show summary, capabilities, classification evidence, entitlement observations, provenance, and complete JSON. Preserve different variants, including equal-version definitions. Compare explicitly selected variants and imported public manifests. Preview imports; validate format, counts, limits, and confidentiality. Export selected apps or datasets without session credentials. Raw payloads may still be confidential.

Refresh selected apps without recollecting the full catalog. Preserve previous captures and report missing results. Cancellation keeps successful results.

## Credentials and existing tools

Identity does not prove service authorization. Any MT/optional Skype tokens need approved flows and must not enter datasets, queries, logs, or exports. Optional local credential files need separate approval. A manifest checker must label its validation scope and keep remembered manifests local.

## Exclusions

No app installation, entitlement mutation, tenant administration, shared cloud database, or guaranteed tenant-wide coverage. Microsoft sign-in alone does not authorize MT collection.

## Related

- [Roadmap](https://github.com/gauravkeshre/catalogexpert/wiki/Roadmap)
- [Query language](https://github.com/gauravkeshre/catalogexpert/wiki/Query-language)
- [Data lifecycle](https://github.com/gauravkeshre/catalogexpert/wiki/Data-lifecycle)
- [User stories](https://github.com/gauravkeshre/catalogexpert/wiki/User-stories)
- [Acceptance coverage](https://github.com/gauravkeshre/catalogexpert/wiki/Acceptance-coverage)
- [Query editor](https://github.com/gauravkeshre/catalogexpert/wiki/Query-editor)
- [Prompt-to-query proposal](https://github.com/gauravkeshre/catalogexpert/wiki/Prompt-to-query-proposal)
- [Capability baseline](https://github.com/gauravkeshre/catalogexpert/wiki/Capability-baseline)
- [Sources and entitlements](https://github.com/gauravkeshre/catalogexpert/wiki/Sources-and-entitlements)
- [Risks and open questions](https://github.com/gauravkeshre/catalogexpert/wiki/Risks-and-open-questions)
