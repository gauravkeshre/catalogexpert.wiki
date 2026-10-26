# App detail controls

> Muting hides fields in the presentation; it does not redact the dataset or exports.

## Detail panel

Summary, Versions, Entitlements, Definition, Technical, JSON. A selector switches among available audience/ring variants. When ring names are hidden, labels become Variant 1, Variant 2, etc. Summary copies app ID; JSON copies the selected definition.

## Property visibility

Settings provides grouped/searchable top-level keys. Muting a key hides it and descendants across detail tabs, variant labels, and copied/displayed JSON. A temporary Show muted properties control reveals fields in details only; it does not alter stored preference or copied JSON. Restore all properties and Reset display settings remove selections. Preferences persist in localStorage.

Muting does not affect library results, search, query evaluation, or exports; it is not a security control.

## Evidence

`AppDetails.jsx`, `PropertyVisibilitySettings.jsx`, `DefinitionExplorer.jsx`, `preferences.js`; `tests/app-details.spec.js`, `tests/definition.spec.js`.

## Related

- [Definition groups](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-06-definition-groups)
- [Acceptance coverage](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-product-acceptance)
- [Interface foundation](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-01-interface-overhaul)
