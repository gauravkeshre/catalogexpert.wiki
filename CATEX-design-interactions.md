# Interaction requirements

> These target flows are not all implemented; current UI is documented in [Experience and visual direction](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-design-experience).

## Navigation and library

Target sidebar: Library, Saved queries, Collections, Compare, Manifest checker, Sources/activity; Configuration and Light/Dark/System at the bottom. Library actions include search, import, export, collection, dataset selection, collapsible filters, active conditions, and Save query. Default table columns: name, app ID, version, capability evidence, source, capture time, variant count. Row selection enables export, refresh, compare.

Keep total apps, matching apps, matching variants, entitlement subsets, and visible rows separate. Label previews and provide View all. Details preserve filters and scroll position; identify the active variant. Target tabs: Summary, Capabilities, Entitlements, JSON, Provenance. Compare requires two explicit selections; equal version strings do not merge definitions.

## Dialogs and states

Configuration proposes service destination, MT credentials, optional Skype credentials, masked values, Save credentials, Forget credentials, and Close. Saving credentials is not successful authorization. A local config source requires approval; unavailable fields remain empty.

Distinguish empty data, no matches, offline, collection, expired credentials, partial results, import/storage errors. Preserve saved data on failures. Confirm destructive actions with a clear target.

## Accessibility

All actions support keyboard and visible focus. Dialogs manage and restore focus. State must not rely on color alone. Narrow windows retain actions. See [Acceptance coverage](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-product-acceptance).

## Related

- [Experience and visual direction](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-design-experience)
- [Product specification](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-product-specification)
- [User stories](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-product-user-stories)
- [Data lifecycle](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-product-data-lifecycle)
