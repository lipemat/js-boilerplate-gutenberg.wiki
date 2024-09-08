# Migrating From Version 3 To Version 4

The primary focus of this major version was to move away from `@wordpress/api-fetch` in favor of entirely internal API handlers. 

## No Longer `wp-api-fetch` Script Dependency
If your project has declared `wp-api-fetch` as a dependency for working with this package, it should be removed as it will load several superfluous resources into the page.

## Nonce No Longer Auto Included
Since this package is not using apiFetch the nonce will not automatically be loaded for requests. Instead you must call `setInitialNonce` or `setNonce` before making authenticated requests.

### Pass the NONCE to JS using `wp_localize_script`.

```php
wp_localize_script( 'your-handle', 'CORE_CONFIG', [
'restNonce'   => wp_create_nonce( 'wp_rest' )
] );
```

### Pass the NONCE to this package

```js
import {setInitialNonce, wpapi} from '@lipemat/js-boilerplate-gutenberg';
setInitialNonce( CORE_CONFIG.restNonce );
```

* Authentication will work the same as it did with `apiFetch`.
* All the previously existing helper methods for working with nonces and root URL etc will continue to work as before.

### Specify the wp-json root URL.

This package will automatically detect the root JSON URL if one of the following is available.
1. `<link rel="https://api.w.org/" href="<root url>">` in the document. Typically on the front end of the site.
2. `window.wpApiSettings.root` available. Found in most areas of the WP Admin.
   1. Enqueued when any script on the page has 'wp-api-request' as a dependency. See `wp_default_scripts`
   2. Better to use `setInitalRootURL` then to enqueue 'wp-api-request` on a page which does not already have it.

If none of that is possible, use `setInitialRootURL` to pass the root or you will receive an error.

