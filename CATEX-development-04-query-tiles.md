# Configurable query tiles

> Desktop and mobile tile layouts are independently saved in browser preferences.

## Rules

Desktop has six fixed slots; mobile up to four. Selection order sets tile order. Users remove a selected tile before adding its replacement. Saved queries appear in the picker and can be pinned; their tile counts reflect current saved conditions and ring.

The six default desktop tiles are Custom Engine Agents, Declarative Agents, Bots, Tabs, Bot Only Apps, and Message Extensions. SPFx Apps is available but not pinned by default. Classification uses recognized definition fields; Bot Only excludes all other supported detected capability groups. Missing/malformed evidence does not count.

Deleted saved-query tiles recover an unused default. Legacy short desktop selections are filled; intentionally empty mobile selection stays empty. Invalid/deleted keys are removed. Storage errors are shown.

## Evidence

`src/lib/query-tiles.js`, `PresetQueries.jsx`; `tests/query-tiles.spec.js`, `tests/advanced.spec.js`. See [Compact dashboard](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-02-compact-dashboard).

## Related

- [Query editor](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-03-query-editor)
- [Experience and visual direction](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-design-experience)
- [Current implementation audit](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-status)
