# Acceptance coverage

> Status is against the audited local checkout, not the product target.

| ID | Acceptance condition | Status | Evidence or gap |
|---|---|---|---|
| A01 | Anonymous catalog browsing without account collection | Implemented | Public/configured feeds load without credentials |
| A02 | Datasets, queries, preferences survive reload | Partial | Catalog snapshot and local queries/preferences persist; no dataset library |
| A03 | Offline browsing needs no fresh collection | Partial | Cached catalog is available; app shell and images may need network |
| A04 | Failure or cancellation retains successful captures | Partial | Failed/empty refresh preserves cache; no cancellation flow |
| A05 | Manifests, catalog definitions, account observations stay distinct | Partial | Configured catalog sources are distinct; manifest import and account captures absent |
| A06 | Variant-local filters distinguish missing, null, false, and empty | Partial | Variant-local query evaluation exists; product's full value semantics are not implemented |
| A07 | Query groups preserve True/False/Unknown | Not implemented | Evaluator is two-valued |
| A08 | Saved queries preserve conditions through edit, reload, transfer | Partial | Local query persistence/editing exists; import/export absent |
| A09 | Distinct same-version definitions remain inspectable | Not implemented | One definition per app/audience may overwrite another |
| A10 | Classification displays evidence; bot presence is not agent proof | Partial | Preset categories exist; evidence explanation is limited |
| A11 | Imported provenance remains unverified | Not applicable | Import is not implemented |
| A12 | Selected-app refresh preserves history and reports missing apps | Not implemented | Refresh applies to the catalog, not selected apps |
| A13 | Export preserves unknown fields and excludes credentials | Partial | JSON export exists; no credential feature; dataset export scope is limited |
| A14 | Expired/rejected credentials show explicit errors | Not applicable | No credential-based collection |
| A15 | Imported URLs cannot redirect credentials | Not applicable | No import or credential destination flow |
| A16 | Storage failures never appear as successful saves | Implemented | Transactional cache write, abort/error handling, and rollback tests |
| A17 | Preview counts cannot masquerade as inventory totals | Implemented | Tile previews have separate full counts and view-all behavior |
| A18 | Cached, stale, refreshed, failed, unsupported sources differ | Partial | Cache and source-failure warnings exist; freshness/unsupported states are incomplete |
| A19 | Keyboard users can filter, inspect, compare, use dialogs | Partial | Keyboard patterns exist; end-to-end accessibility audit remains; compare absent |
| A20 | Manifest checker states its validation scope | Not implemented | No checker |
| A21 | Dataset/account boundaries prevent silent mixing | Not implemented | Single browser catalog snapshot; no account or dataset model |

### Verification basis

Audit notes describe the corresponding implementation in [Interface foundation](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-01-interface-overhaul) through [Catalog loading and data boundaries](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-10-catalog-loading). The recorded checks are `npm run lint`, `npm test` (142 passing), and `npm run build`; tests use synthetic fixtures and do not prove live-feed availability. See [Current implementation audit](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-status).

## Related

- [User stories](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-product-user-stories)
- [Product specification](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-product-specification)
- [Roadmap](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-product-roadmap)
- [Capability baseline](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-capabilities)
- [Risks and open questions](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-research-open-questions)
