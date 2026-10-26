# Definition groups

> The Definition tab groups selected-variant properties while retaining original fields and paths.

## Group order

Version Information; Core App Properties; Developer Information; Security & Permissions; App Capabilities; Display & UI; Tenant & Identity; Localization; Business & Marketplace; Configuration; Status & Metadata; Office Add-ins; App Enhancement Features; MetaOS Features; Copilot & AI Features; Security & Compliance; Other Properties.

Empty groups are hidden. Each present top-level key appears once; unrecognized keys go to Other Properties. Expandable objects/arrays retain their nested keys and values. Search checks key, value, and path; ancestors remain visible. Matching groups open while searching; clearing restores previous state. Expand/Collapse All applies to nested containers. Keyboard controls expose expanded state.

Ring visibility can hide audience data; display settings do not rewrite raw definitions.

## Evidence

`src/lib/definition-groups.js`, `DefinitionExplorer.jsx`; `tests/definition.spec.js` verifies order, membership, paths, search, keyboard, and narrow layout.

## Related

- [App detail controls](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-07-app-detail-controls)
- [Interface foundation](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-01-interface-overhaul)
- [Design artifacts](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-design-artifacts)
