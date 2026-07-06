Version 5 splits the WordPress-dependent code out of the main entry point using
**subpath exports**. The main entry is now framework-agnostic, so you can use the
package's REST/util API **without installing any `@wordpress/*` package**.

## TL;DR

| Export | v4 import | v5 import |
| ------ | --------- | --------- |
| `autoloadBlocks`, `autoloadPlugins`, `autoloadFormats`, `autoload`, `PluginModule` | `@lipemat/js-boilerplate-gutenberg` | `@lipemat/js-boilerplate-gutenberg/autoload` |
| `usePostMeta`, `useTerms` | `@lipemat/js-boilerplate-gutenberg` | `@lipemat/js-boilerplate-gutenberg/hooks` |
| `url` helpers (`getQueryArg`, `getQueryArgs`, `getQueryString`, `addQueryArgs`, `getFragment`, `buildQueryString`, `QueryArgs`) and `string` helpers (`addLeadingSlash`, `addTrailingSlash`, `removeLeadingSlash`, `removeTrailingSlash`) | `@lipemat/js-boilerplate-gutenberg` | `@lipemat/js-helpers` |
| Everything else (`wpapi`, `setRootURL`, `setNonce`, …) | `@lipemat/js-boilerplate-gutenberg` | `@lipemat/js-boilerplate-gutenberg` *(unchanged)* |

## Why

Importing anything from the package used to eagerly load `@wordpress/blocks`,
`@wordpress/plugins`, `@wordpress/data`, and `@wordpress/rich-text` — even if you
only used the REST helpers. That broke consumers (e.g. Jest test suites) that did
not, and should not have to, install those packages.

In v5:

- The main entry (`.`) references **no** `@wordpress/*` package.
- `@wordpress/blocks`, `@wordpress/plugins`, `@wordpress/data`, and
  `@wordpress/rich-text` are only loaded when you import the `/autoload` subpath.
- `@wordpress/data` is only loaded when you import the `/hooks` subpath.

## What you need to change

### 1. Autoload helpers

```diff
- import {autoloadBlocks, autoloadPlugins} from '@lipemat/js-boilerplate-gutenberg';
+ import {autoloadBlocks, autoloadPlugins} from '@lipemat/js-boilerplate-gutenberg/autoload';
```

### 2. Hooks

```diff
- import {usePostMeta, useTerms} from '@lipemat/js-boilerplate-gutenberg';
+ import {usePostMeta, useTerms} from '@lipemat/js-boilerplate-gutenberg/hooks';
```

### 3. URL & string helpers moved to `@lipemat/js-helpers`

The `url` and `string` helpers are no longer part of this package. They now live
in the framework-agnostic [`@lipemat/js-helpers`](https://www.npmjs.com/package/@lipemat/js-helpers)
package, which is where shared, WordPress-independent utilities are maintained.

```diff
- import {getQueryArg, addQueryArgs, addTrailingSlash} from '@lipemat/js-boilerplate-gutenberg';
+ import {getQueryArg, addQueryArgs, addTrailingSlash} from '@lipemat/js-helpers';
```

Install the package if you use any of these helpers:

```bash
yarn add @lipemat/js-helpers
```

Moved exports:

- `url`: `getQueryArg`, `getQueryArgs`, `getQueryString`, `addQueryArgs`, `getFragment`, `buildQueryString`, and the `QueryArgs` type.
- `string`: `addLeadingSlash`, `addTrailingSlash`, `removeLeadingSlash`, `removeTrailingSlash`.

The implementations are unchanged — only the import path moved.

### 4. Everything else

No change. `wpapi`, `setRootURL`, `restoreRootURL`, `setInitialRootURL`,
`fetchHandler`, `getAuthorizationUrl`, `maybeRefreshNonce`, the `authorize`
helpers, the `nonce` helpers, and `keysOf` / `entriesOf` all continue to import
from the package root.

#### No More Split CSS Module JSON Files

The `combinedJson` option has been removed and is no longer supported. If your project has `combinedJson: false` or omitted, you must migrate to `combinedJson: true` results in Version 4.

#### Removed `getDefaultBrowsersList` and `getBrowsersList`

Use `getBrowsersList` from the `@lipemat/js-boilerplate-shared/helpers/browserslist` package.



## Dependencies

`@wordpress/*` packages are only required by the subpaths that use them:

- `/autoload` → `@wordpress/blocks`, `@wordpress/plugins`, `@wordpress/data`, `@wordpress/rich-text`
- `/hooks` → `@wordpress/data`

If you do not import those subpaths, you no longer need those packages installed.

The `url` and `string` helpers now come from `@lipemat/js-helpers` — add it to
your dependencies if you import any of them (see section 3).

## Notes

- No runtime behavior changed — only import paths. The autoload helpers still
  register synchronously exactly as before.
- TypeScript types are published per subpath, so type-only imports follow the
  same paths as the runtime imports.