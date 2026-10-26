# Compact dashboard

> The Library dashboard has responsive query tiles and shared search results.

## Implemented

Six default square tiles: Custom Engine Agents, Declarative Agents, Bots, Tabs, Bot Only Apps, Message Extensions. Desktop previews up to five app names/icons per tile; mobile up to four icons. Counts are unique apps per preset, respect ring selection, and ignore Library text search. Apps may match multiple tiles.

Preview opens app details directly. View all opens the preset as editable conditions in Advanced. Grid/List results paginate at 25 apps. Search is independent from Advanced query state. Catalog summary shows matching apps, total apps, source (`Live catalog` or `Local cache`), sync time, and Refresh.

## Limits

No collection-job cards, import control, or live-MT collection action. Refresh loads the complete anonymous catalog, not selected apps.

## Historical measurements

The 23 October source notes report different tile-section measurements: 340 vs. 420 pixels in the compact-dashboard note, and 528 vs. 600 pixels in the customization note. They describe separate layouts/checkpoints and are not directly comparable; retain neither as a universal current measurement. A compact-statistics note reports under 48px on its tested desktop and wrapping under 100px at 360px viewport width.

## Evidence

`src/App.jsx`, `PresetQueries.jsx`; `tests/dashboard.spec.js`. See [Configurable query tiles](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-04-query-tiles) and [Acceptance coverage](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-product-acceptance).

## Related

- [Query editor](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-03-query-editor)
- [Experience and visual direction](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-design-experience)
- [Local catalog cache](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-05-local-catalog-cache)
