# Interface foundation

> Audited implementation of the app shell and visual system.

## Implemented

React 19, Vite, Tailwind CSS, and generated shadcn components. README and tests specify preset `b3Sm9Q7NQ` (Sera style, Noto Sans, square corners, lime accents with dark foregrounds). `b2DLVuktc` was an earlier alternative and is not the current choice.

Header title: App Definitions Explorer; subtitle: More than just manifest. Sidebar: Advanced, Library, Entitlement States. Settings and Light/Dark/System controls sit at the bottom. Library is the initial page. Narrow layouts use a navigation drawer.

## Not implemented

No sign-in, account identity menu, Collections, Compare, Manifest Checker, or dedicated Sources/Activity page. Source URLs are available through Settings when catalog statistics are enabled.

## Evidence

`src/App.jsx`; preset/theme and navigation tests in `tests/dashboard.spec.js`, `tests/advanced.spec.js`. See [Experience and visual direction](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-design-experience).

## Related

- [Compact dashboard](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-02-compact-dashboard)
- [Capability baseline](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-capabilities)
- [Current implementation audit](https://github.com/gauravkeshre/catalogexpert/wiki/CATEX-development-status)
