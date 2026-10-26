# Sources and entitlements

> A configured catalog state is not proof of a user's effective Teams entitlement.

## Findings

The audited loader requests catalog configuration for predefined audience groups from `config.edge.skype.com`, then configured definition and entitlement feeds. It uses GET with `credentials: omit`; no bearer token is sent. Preconfigured records joined to catalog IDs do not prove an individual's access or installation.

The latest brief still requires catalog configuration, public manifests, and account-specific MT captures to remain distinct. A dashboard login or opening this app from another site does not establish credential transfer or MT access.

## Data labels

Keep catalog configuration, public manifests, configured entitlement records, and future account-specific MT captures separate. Preserve audience, source, timestamp, and acquisition method. Current maps store one definition per app ID/audience; later sources can overwrite earlier definitions. See [Catalog loading and data boundaries](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-10-catalog-loading).

## Evidence boundary

Feed results are historical observations, not guarantees about current feeds or a user's browser session. Service authorization and endpoint discovery remain unproven.

## Related

- [Architecture and invariants](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-decisions-architecture)
- [Catalog loading and data boundaries](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-10-catalog-loading)
- [Coverage and variants](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-research-coverage-and-variants)
- [Risks and open questions](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-research-open-questions)
