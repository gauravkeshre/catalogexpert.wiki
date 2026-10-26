# Risks and open questions

> Do not ship credential-dependent collection until access and data boundaries are proven.

## Unresolved

- Is an MT collector still required? What supported authorization and endpoint-discovery flow applies?
- Which definition fields are server-enriched, client-derived, or fallback data?
- Which fields reliably classify SharePoint, agent, and template behavior?
- Should bounded deterministic prompt-to-query conversion be approved? See [Prompt-to-query proposal](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-09-prompt-search).
- Which same-audience definition variants must be retained, and what content identity distinguishes them?
- Should datasets be multiple local libraries, and what import/export format preserves provenance?

## Guardrails

Microsoft login is not MT authorization. Keep credentials out of browser storage, exports, logs, and imported URLs. Raw captures may be confidential. Avoid unsupported coverage and classification claims.

## Historical status

MTJM's local token service and NJM's BFF remain proposals. Newer docs still describe framework, hosting, storage, and auth choices as open; React/Vite is the current reported implementation, not a product constraint.

## Related

- [Roadmap](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-product-roadmap)
- [Architecture and invariants](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-decisions-architecture)
- [Product specification](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-product-specification)
- [Acceptance coverage](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-product-acceptance)
- [Sources and entitlements](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-research-sources-and-entitlements)
