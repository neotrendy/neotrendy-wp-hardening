# Changelog

All notable changes to this project are documented in this file. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Planned (TODO, not implemented yet):

- Generic messages on the lost password and registration forms, so they do not reveal whether
  an account exists.
- Optionally hide the `author` field and author links in REST post responses for anonymous
  visitors, and filter `author_link`.
- Optionally stop `xmlrpc.php` requests completely in PHP (403), including the built-in
  `system.*` methods.
- Site Health tests for security headers (via a loopback request) and for HTTP access to
  `debug.log`.
- WP-CLI command `wp neotrendy-hardening status`.
- `tests/smoke.sh`: report `SKIP` instead of `FAIL` for the `X-Pingback` check when WordPress
  would not send the header (pings closed by another plugin, header removed by the server).
- Testing and tooling:
  - multisite tests;
  - PHPUnit unit/integration tests (WordPress test suite, e.g. `wp scaffold plugin-tests` or
    wp-env);
  - more Playwright tests in the repository (block editor as administrator and editor: author
    selection and saving; site editor; Site Health tests);
  - GitHub Actions with PHPCS (WordPress) and PHPCompatibility for PHP 8.1+;
  - Slovak translation (`.po`/`.mo`) loaded from the plugin's `languages/` folder.

## [0.4.1] - 2026-12-12

### Added

- Site Health test *Composer files*: reports `composer.json`, `composer.lock`, `auth.json` and
  `vendor/composer/installed.json` in the WordPress directory or the project root that the web
  server serves (HEAD request from the server to its own URL, only for files that exist), with the
  `.htaccess` rule that blocks them.
- README: `.htaccess` and nginx rules that block Composer files and `vendor/`, and a note in the
  Composer installation.

### Changed

- Hook callbacks declare parameter and return types (`bool`, `array`, `string`,
  `WP_REST_Request`, `mixed`). A value of another type passed to a filter by another plugin, for
  example `null` to `xmlrpc_enabled` or `wp_is_application_passwords_available`, now causes a
  `TypeError` instead of being accepted silently.
- The Site Health result helper accepts the fix instructions as an optional parameter, so a fix
  outside `wp-config.php` (such as `.htaccess`) can be described.

## [0.4.0] - 2026-12-11

### Added

- `composer.json`: Composer package `neotrendy/neotrendy-wp-hardening` of type
  `wordpress-muplugin` (installed by `composer/installers`). Installed into
  `wp-content/mu-plugins/neotrendy-wp-hardening/`, it is loaded by
  [Neotrendy WP MU Loader](https://github.com/neotrendy/neotrendy-wp-mu-loader).
- README: installation with Composer, without Composer (download of the latest release tag) and
  as a regular plugin.
- Smoke test: a second copy of the plugin file is skipped without registering its hooks again.

### Fixed

- Installed both as a must-use plugin and as a regular plugin, the second copy caused the fatal
  error "Cannot redeclare function neotrendy_hardening_feature_keys()". The plugin's code is now
  inside the load-once check, so its functions are declared only by the first copy.
- `tests/smoke.sh`: the wp-login.php error check failed on WordPress 7.2, where the error element
  has the `class` attribute before `id`. The attribute order no longer matters.

## [0.3.0] - 2026-12-11

### Changed

- **Breaking:** constants renamed from `NWPH_*` to `NEOTRENDY_HARDENING_*`. Rename them in
  `wp-config.php` before updating, otherwise a feature disabled with a constant (for example
  XML-RPC for Jetpack) is enabled again:

  | 0.2.0 | 0.3.0 |
  | --- | --- |
  | `NWPH_BLOCK_USER_ENUMERATION` | `NEOTRENDY_HARDENING_BLOCK_USER_ENUMERATION` |
  | `NWPH_DISABLE_XMLRPC` | `NEOTRENDY_HARDENING_DISABLE_XMLRPC` |
  | `NWPH_DISABLE_APPLICATION_PASSWORDS` | `NEOTRENDY_HARDENING_DISABLE_APPLICATION_PASSWORDS` |
  | `NWPH_SITEMAP_HIDE_USERS` | `NEOTRENDY_HARDENING_SITEMAP_HIDE_USERS` |
  | `NWPH_WEBP_UPLOADS` | `NEOTRENDY_HARDENING_WEBP_UPLOADS` |
  | `NWPH_SITE_HEALTH_CHECKS` | `NEOTRENDY_HARDENING_SITE_HEALTH_CHECKS` |
  | `NWPH_STRIP_IMAGE_METADATA` | `NEOTRENDY_HARDENING_STRIP_IMAGE_METADATA` |
  | `NWPH_VERSION` | `NEOTRENDY_HARDENING_VERSION` |
  | `NWPH_IS_MU_PLUGIN` | `NEOTRENDY_HARDENING_IS_MU_PLUGIN` |

- **Breaking:** filters renamed from `nwph_*` to `neotrendy_hardening_*`, for example
  `nwph_disable_xmlrpc` to `neotrendy_hardening_disable_xmlrpc` and
  `nwph_sitemap_excluded_taxonomies` to `neotrendy_hardening_sitemap_excluded_taxonomies`. Code
  that uses the old filters (in another plugin or in the theme) does nothing until renamed.
- The generic login error code `nwph_invalid_credentials` is now
  `neotrendy_hardening_invalid_credentials` (seen by plugins that use the `wp_login_failed`
  action).
- Site Health test IDs renamed from `nwph_*` to `neotrendy_hardening_*`; the plugin features test
  `nwph_hardening_features` is now `neotrendy_hardening_features`.
- Functions renamed from `nwph_*` to `neotrendy_hardening_*`.
- Tests use the new names; the image fixtures were generated again with the new metadata text.

## [0.2.0] - 2026-11-09

### Added

- Metadata removal for uploaded JPEG, PNG and WebP images (EXIF including GPS, XMP, IPTC): the
  file is re-saved with GD after the EXIF orientation is applied (`NWPH_STRIP_IMAGE_METADATA`,
  `nwph_strip_image_metadata_types` filter). While enabled, WordPress 7.1 client-side image
  processing in the block editor is turned off, so every copy is processed on the server.
- Site Health: status of the new feature and a notice when GD is not available.
- Test fixtures with metadata (`tests/fixtures/`, generated by `generate.php`), metadata
  inspector `tests/metadata.php`, Playwright upload test `tests/editor-upload.sh`, and
  metadata checks in `tests/smoke.sh`.

## [0.1.1] - 2026-11-08

### Fixed

- WebP: images uploaded in the block editor kept JPEG/PNG sub-sizes when WordPress 7.1 processes
  them in the browser. The identity mapping that the REST API passes to
  `image_editor_output_format` is now treated as "not set", so the REST field
  `image_output_format` reports `image/webp`.
- README: the full size of a new upload is WebP as well (not only above the "big image"
  threshold); the uploaded file is kept as the original image and the attachment MIME type
  stays unchanged.
- `tests/smoke.sh`: XML-RPC is also verified in PHP; HTTP checks are skipped when the web server
  blocks `xmlrpc.php` (403/404), and an empty response no longer passes. New checks for the
  full-size WebP file and the REST `image_output_format` field.

## [0.1.0] - 2026-11-08

### Added

- User enumeration protection: REST `/wp/v2/users` restricted, anonymous author archives and
  `?author=N` return 404, no author data in oEmbed, one generic login error message
  (`NWPH_BLOCK_USER_ENUMERATION`).
- XML-RPC disabled, `X-Pingback` header and RSD link removed (`NWPH_DISABLE_XMLRPC`).
- Application passwords disabled (`NWPH_DISABLE_APPLICATION_PASSWORDS`).
- Users removed from the core sitemap; `nwph_sitemap_excluded_taxonomies` filter
  (`NWPH_SITEMAP_HIDE_USERS`).
- JPEG and PNG sub-sizes saved as WebP when supported (`NWPH_WEBP_UPLOADS`).
- Informational Site Health checks (`NWPH_SITE_HEALTH_CHECKS`).
- Smoke tests (`tests/smoke.sh`).

[Unreleased]: https://github.com/neotrendy/neotrendy-wp-hardening/compare/v0.4.1...HEAD
[0.4.1]: https://github.com/neotrendy/neotrendy-wp-hardening/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/neotrendy/neotrendy-wp-hardening/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/neotrendy/neotrendy-wp-hardening/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/neotrendy/neotrendy-wp-hardening/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/neotrendy/neotrendy-wp-hardening/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/neotrendy/neotrendy-wp-hardening/releases/tag/v0.1.0
