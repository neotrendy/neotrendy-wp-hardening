# Neotrendy WP Hardening

Small, readable, secure defaults for WordPress in a single PHP file. Built primarily as a
must-use plugin, works as a regular plugin too. No settings screen, no JavaScript, no CSS,
no database writes, no external requests, no cron jobs.

- Requires WordPress 6.5+ and PHP 8.1+ (all hooks used exist since WordPress 5.8 or earlier;
  6.5 is the supported and tested baseline).
- License: GPL-2.0-or-later.
- Author: [Neotrendy s. r. o.](https://www.neotrendy.com/)

## What it does

Every feature is **enabled by default** and can be disabled with a constant in `wp-config.php`
or with a filter of the same name. **The constant takes precedence over the filter.**

1. **Blocks user enumeration**
   - REST API `/wp/v2/users` and `/wp/v2/users/<id>` respond with `401` to anonymous visitors
     (`403` to logged-in users without permission). Allowed for users who can `list_users`, and
     for users who can `edit_posts`, because the block editor's author selector and post author
     blocks use these endpoints. WordPress core still applies its own, stricter checks for them
     (for example only authors are returned to editors). `/wp/v2/users/me` is not affected.
   - `?author=N` and author archives (`/author/<slug>/`, including author feeds) return `404`
     to anonymous visitors, instead of the core redirect that reveals the user's slug.
   - oEmbed responses no longer contain `author_name` and `author_url`.
   - Failed logins show one message whether the username/email exists or the password is wrong.
2. **Disables XML-RPC** – `xmlrpc_enabled` is `false`, all `xmlrpc_methods` are removed
   (including pingbacks), the `X-Pingback` header and the RSD `<link>` are removed.
   `xmlrpc.php` still answers the three introspection methods built into the XML-RPC server
   library (`system.listMethods`, `system.getCapabilities`, `system.multicall`), but there are
   no WordPress methods to call. Block `xmlrpc.php` on the web server to stop the requests
   completely (see below).
3. **Disables application passwords** – `wp_is_application_passwords_available` is `false`.
4. **Hides users from the core sitemap** – the `users` sitemap provider is removed. Taxonomies
   can be removed with the `neotrendy_hardening_sitemap_excluded_taxonomies` filter (empty by
   default; it works independently of the constant).
5. **WebP for uploaded images** – new JPEG and PNG uploads are saved as WebP, but only if the
   server's image editor (Imagick or GD) supports WebP:
   - **the uploaded file stays on disk unchanged** and WordPress records it as the original
     image (`original_image` in the attachment metadata, `wp_get_original_image_path()`);
   - **the full size is WebP too**, because WordPress converts it whenever the output format
     differs (`photo.jpg` → `photo.webp`; above the "big image" threshold of 2560 px the
     scaled copy `photo-scaled.webp`). Posts and the media library use this WebP file;
   - all sub-sizes (thumbnail, medium, large, …) are WebP;
   - the attachment's MIME type (`post_mime_type`) stays `image/jpeg` or `image/png`; this is
     how WordPress core records converted images, plugins that filter attachments by MIME type
     still see the original type.

   Uploads processed in the browser by the block editor (WordPress 7.1+, client-side media
   processing on HTTPS and `localhost`) use the same setting: WordPress tells the editor the
   output format through the REST field `image_output_format`. Images edited in the media
   library (crop, rotate) are also saved as WebP. Images uploaded before activation are not
   converted. A mapping to another format set by another plugin (for example AVIF) is kept;
   an identity mapping (`image/jpeg => image/jpeg`) is treated as "not set", so use
   `NEOTRENDY_HARDENING_WEBP_UPLOADS` or the `neotrendy_hardening_webp_uploads` filter to turn the
   conversion off.
6. **Removes image metadata** – photos often contain the GPS position where they were taken, the
   camera and other personal data. New JPEG, PNG and WebP uploads are re-saved with GD right after
   upload, before sub-sizes are created: the EXIF orientation is applied, then EXIF (including
   GPS), XMP and IPTC are dropped. Limitations: the image is re-encoded once (JPEG/WebP quality
   90), the ICC color profile is dropped, animated PNG becomes static, other types (HEIC, AVIF,
   GIF, SVG) and existing media are not changed. Without GD, or if GD cannot read the file, the
   upload is kept unchanged and one line is written to the PHP error log. To keep every copy on
   the server, the feature also turns off WordPress 7.1 client-side image processing in the block
   editor, which otherwise uploads a rotated copy with metadata. Change the types with the
   `neotrendy_hardening_strip_image_metadata_types` filter.
7. **Site Health checks** – informational only, they change nothing. Under
   *Tools → Site Health* (category *Security*):
   - `DISALLOW_FILE_EDIT` is enabled;
   - errors are not displayed (`WP_DEBUG_DISPLAY`) outside `local` and `development`;
   - `WP_DEBUG_LOG` does not write into the web root (the default `wp-content/debug.log`
     is reported);
   - `FORCE_SSL_ADMIN` is enabled (not required in `local` and `development`);
   - `WP_ENVIRONMENT_TYPE` is set explicitly;
   - `composer.json`, `composer.lock`, `auth.json` and `vendor/composer/installed.json` in the
     WordPress directory or the project root (where `wp-content/` is) cannot be downloaded. Only
     files that exist on disk are requested, with a HEAD request from the server to its own URL;
     the fix is the `.htaccess` rule below, adjusted for WordPress in a subdirectory;
   - status of features 1–5 and 7 of this plugin.

   Each check explains what it checks, why it matters and how to fix it, with a code snippet.

## What it does not do

- It is **not a firewall**. It does not block attacks, rate-limit logins, scan files or
  detect malware. Use a web application firewall (WAF) at the server, hosting or CDN level and
  keep WordPress, plugins and themes updated.
- It does not change server configuration (`.htaccess`, `wp-config.php`, HTTP headers). The
  recommended configuration is documented below.
- It does not hide that the site runs WordPress, and it does not hide author names that your
  theme prints on pages.

## Installation

Built as a must-use plugin (recommended): it is always active and cannot be deactivated in the
admin, so the protection cannot be turned off by mistake. WordPress does not update must-use
plugins; update it with Composer or by downloading a newer version.

### With Composer

In the project root (where `wp-content/` is):

1. Set up Composer and install [Neotrendy WP MU Loader](https://github.com/neotrendy/neotrendy-wp-mu-loader)
   as described in its README. It loads must-use plugins installed by Composer into subfolders.

2. Install the plugin:

   ```bash
   composer require neotrendy/neotrendy-wp-hardening
   ```

3. `composer.json`, `composer.lock`, `auth.json` and `vendor/` are now in the web root. Block
   them on the web server (see [.htaccess](#htaccess-apache-24) below), the Site Health test
   *Composer files* checks it. `composer.lock` and `vendor/composer/installed.json` list the
   exact version of every package, `auth.json` contains credentials. Better still, keep them
   outside the web root if your hosting allows it.

#### Update:

```bash
composer update neotrendy/neotrendy-wp-hardening
```

Commit `composer.lock` and deploy. A version with breaking changes (a new major version, or a new
minor version before 1.0) is installed by running `composer require neotrendy/neotrendy-wp-hardening`
again, after reading the [changelog](CHANGELOG.md).

### Without Composer

Download the plugin file of the latest release tag into `wp-content/mu-plugins/` (requires `git`
and `curl`):

```bash
TAG=$(git ls-remote --tags --refs --sort=-v:refname https://github.com/neotrendy/neotrendy-wp-hardening.git 'v*' | head -n 1 | sed 's#.*/##')
curl -fsSL --create-dirs -o wp-content/mu-plugins/neotrendy-wp-hardening.php "https://raw.githubusercontent.com/neotrendy/neotrendy-wp-hardening/$TAG/neotrendy-wp-hardening.php"
```

#### Update:

Run the same commands again. Check the installed version with
`wp eval 'echo NEOTRENDY_HARDENING_VERSION;'`.

### As a regular plugin

Copy the repository folder into `wp-content/plugins/neotrendy-wp-hardening/` and activate it
under *Plugins*, or:

```bash
wp plugin activate neotrendy-wp-hardening
```

If installed both as a must-use plugin and as a regular plugin, it is loaded only once.

### Translations

The text domain is `neotrendy-wp-hardening`; the template is
`languages/neotrendy-wp-hardening.pot`. Put compiled translations into
`wp-content/languages/plugins/` (for example `neotrendy-wp-hardening-sk_SK.mo`). As a
must-use plugin, translations are also looked up in `wp-content/mu-plugins/`
(`load_muplugin_textdomain()`).

## Constants and filters

Set a constant to `false` in `wp-config.php` to disable a feature, for example
`define( 'NEOTRENDY_HARDENING_DISABLE_XMLRPC', false );`. A filter returning `false` does the
same when the constant is not defined, for example
`add_filter( 'neotrendy_hardening_disable_xmlrpc', '__return_false' );` (in another must-use
plugin or in the theme's `functions.php`).

| Constant | Filter | Default | Feature | Known conflicts |
| --- | --- | --- | --- | --- |
| `NEOTRENDY_HARDENING_BLOCK_USER_ENUMERATION` | `neotrendy_hardening_block_user_enumeration` | `true` | User enumeration protection | Headless front ends or integrations that read `/wp/v2/users` anonymously; themes linking to author archives (links return 404 to visitors). |
| `NEOTRENDY_HARDENING_DISABLE_XMLRPC` | `neotrendy_hardening_disable_xmlrpc` | `true` | XML-RPC off | **Jetpack** (connection and several modules use XML-RPC), the **WordPress mobile app** on sites without application passwords, old desktop blogging clients, incoming pingbacks/trackbacks via XML-RPC, some remote management services. |
| `NEOTRENDY_HARDENING_DISABLE_APPLICATION_PASSWORDS` | `neotrendy_hardening_disable_application_passwords` | `true` | Application passwords off | The **WordPress mobile app** (logs in with application passwords), **REST API integrations** that authenticate with application passwords (automation services, CI, headless sites, some backup and management tools). |
| `NEOTRENDY_HARDENING_SITEMAP_HIDE_USERS` | `neotrendy_hardening_sitemap_hide_users` | `true` | No users in `/wp-sitemap.xml` | None known; SEO plugins with their own sitemap are not affected. |
| `NEOTRENDY_HARDENING_WEBP_UPLOADS` | `neotrendy_hardening_webp_uploads` | `true` | WebP for new uploads (full size and sub-sizes) | Image or CDN plugins that do their own conversion (they may override or duplicate it); workflows that require JPEG files. |
| `NEOTRENDY_HARDENING_SITE_HEALTH_CHECKS` | `neotrendy_hardening_site_health_checks` | `true` | Site Health checks | None known. |
| `NEOTRENDY_HARDENING_STRIP_IMAGE_METADATA` | `neotrendy_hardening_strip_image_metadata` | `true` | Remove image metadata | Photography sites that need EXIF or color profiles; animated PNG; block editor image processing in the browser (WordPress 7.1+) is turned off. |
| – | `neotrendy_hardening_sitemap_excluded_taxonomies` | `array()` | Taxonomy names to remove from the core sitemap | – |
| – | `neotrendy_hardening_strip_image_metadata_types` | `array( 'image/jpeg', 'image/png', 'image/webp' )` | MIME types whose metadata is removed | – |

Example:

```php
// Keep core sitemaps for categories only.
add_filter( 'neotrendy_hardening_sitemap_excluded_taxonomies', fn() => array( 'post_tag', 'post_format' ) );
```

Filters must be added before the hook they affect runs; adding them in a must-use plugin or in
the theme's `functions.php` is early enough.

## Compatibility

- **Block editor and site editor**: work for logged-in users (see the REST rule above). Tested
  as administrator and as editor, including selecting the post author and saving.
- **REST API for logged-in users**: not affected except `/wp/v2/users` for users who can
  neither `list_users` nor `edit_posts` (for example subscribers; `/wp/v2/users/me` still works).
- **WP-CLI**: not affected (`wp media import` uploads are processed like other uploads).
- **Media uploads**: with `NEOTRENDY_HARDENING_STRIP_IMAGE_METADATA` the block editor uploads
  images to the server for processing, as in WordPress before 7.1.
- **Site Health**: only adds tests.
- **Multisite**: not specifically tested; the features apply per site.
- The login message is replaced for the `invalid_username`, `invalid_email` and
  `incorrect_password` errors; plugins that rely on these error codes in the `wp_login_failed`
  action receive `neotrendy_hardening_invalid_credentials` instead.

## Recommended server configuration

This section is documentation only. The plugin does not apply any of it.

### wp-config.php

```php
// Disable the theme and plugin file editor: a stolen admin account cannot run PHP code from the dashboard.
define( 'DISALLOW_FILE_EDIT', true );

// Always use HTTPS for login and administration, so passwords and cookies are never sent in clear text.
define( 'FORCE_SSL_ADMIN', true );

// Tell WordPress and plugins which environment this is: 'production', 'staging', 'development' or 'local'.
define( 'WP_ENVIRONMENT_TYPE', 'production' );

// Log errors to a file outside the web root, where it cannot be downloaded.
define( 'WP_DEBUG', false );          // true only while investigating a problem.
define( 'WP_DEBUG_LOG', '/var/log/wordpress/example-debug.log' ); // Writable by PHP, not reachable over HTTP.

// Never show errors to visitors; they reveal paths and break output.
define( 'WP_DEBUG_DISPLAY', false );
@ini_set( 'display_errors', '0' );

// Install minor (security and maintenance) core releases automatically; major releases manually after testing.
define( 'WP_AUTO_UPDATE_CORE', 'minor' );
```

### .htaccess (Apache 2.4)

Put these rules **above** the `# BEGIN WordPress` block. Test on staging first.

```apache
# Redirect all HTTP requests to HTTPS.
<IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteCond %{HTTPS} !=on
    # Behind a proxy or load balancer that terminates TLS, use instead:
    # RewriteCond %{HTTP:X-Forwarded-Proto} !=https
    RewriteRule ^ https://%{HTTP_HOST}%{REQUEST_URI} [R=301,L]
</IfModule>

<IfModule mod_headers.c>
    # HSTS: enable only when the site AND every subdomain work over HTTPS (includeSubDomains).
    # Start with a short max-age (e.g. 300) and increase it. Do not add "preload" unless you
    # understand that removal from browser preload lists takes months.
    Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains" "expr=%{HTTPS} == 'on'"

    # Do not let browsers guess content types.
    Header always set X-Content-Type-Options "nosniff"

    # Send only the origin to other sites.
    Header always set Referrer-Policy "strict-origin-when-cross-origin"

    # Prevent clickjacking. X-Frame-Options for older browsers, frame-ancestors for current ones.
    # Use 'self' (not DENY): the site editor and the customizer preview the site in an iframe.
    Header always set X-Frame-Options "SAMEORIGIN"
    Header always set Content-Security-Policy "frame-ancestors 'self'"

    # Disable browser features the site does not use. Adjust if you embed maps, video calls, payments, …
    Header always set Permissions-Policy "camera=(), microphone=(), geolocation=(), payment=(), usb=()"
</IfModule>

# Block XML-RPC completely (remove if you need Jetpack or other XML-RPC clients).
<Files "xmlrpc.php">
    Require all denied
</Files>

# Block the debug log, wp-config.php and .htaccess/.htpasswd files.
<FilesMatch "^(debug\.log|wp-config\.php|\.ht.*)$">
    Require all denied
</FilesMatch>

# BEGIN Composer
# Composer files and libraries are not public.
RedirectMatch 404 ^/(composer\.(json|lock)|auth\.json|vendor)(/.*)?$
# END Composer
```

The Composer rule answers `404`, as if the files did not exist. It matches paths from the site
root: for WordPress in a subdirectory, add the subdirectory, for example `^/blog/(composer…`. It also blocks
a page with the slug `vendor`. Composer files of plugins and themes (for example
`wp-content/mu-plugins/neotrendy-wp-hardening/composer.json`) are not blocked; they are public
in their repositories anyway. On nginx, use in the `server` block:

```nginx
location ~ ^/(composer\.(json|lock)|auth\.json|vendor)(/|$) {
    return 404;
}
```

If a `Content-Security-Policy` header is already sent (by a plugin or the server), add
`frame-ancestors 'self'` to it instead of sending a second header.

### Staging behind HTTP Basic Auth

Protect staging sites with a password, but let the server reach itself. WP-Cron, Site Health
loopback tests, the REST API availability test and some plugins make HTTP requests from the
server to its own URL; without the `Require ip` rule they fail with `401`.

```apache
AuthType Basic
AuthName "Staging"
# Keep the password file OUTSIDE the web root.
AuthUserFile /etc/apache2/htpasswd/example-staging
<RequireAny>
    Require valid-user
    # The server's own public and loopback addresses (replace 203.0.113.10 with the server IP).
    Require ip 127.0.0.1 ::1 203.0.113.10
</RequireAny>
```

Create the password file with `htpasswd -c /etc/apache2/htpasswd/example-staging username`.
Never store it in the web root, and do not commit it (`.htpasswd` is in `.gitignore`).

## Testing

```bash
php -l neotrendy-wp-hardening.php
```

`tests/smoke.sh` runs end-to-end checks against a local installation with `curl` and WP-CLI.
The plugin must be loaded (must-use or active). The script backs up `wp-config.php`, sets the
`NEOTRENDY_HARDENING_*` and other constants temporarily with `wp config set`, and restores the
file on exit. It creates and deletes two temporary users (editor, subscriber), a post and test
attachments.

```bash
SITE_URL=http://wordpress.localhost WP_PATH=/srv/wordpress.localhost tests/smoke.sh
```

It checks every feature both enabled and disabled, and that a second copy of the plugin file is
skipped (no "Cannot redeclare"). It prints `PASS`/`FAIL`/`SKIP` per check;
the exit code is `0` when all checks pass, `1` otherwise. Use it on local or disposable
installations only.

`tests/editor-upload.sh` uploads an image through the block editor with Playwright (Node.js with
the `playwright` package and Chromium) and checks every file of the attachment on disk, with
metadata removal enabled and disabled. Image fixtures with EXIF/GPS, XMP and IPTC are in
`tests/fixtures/` and are generated by `php tests/fixtures/generate.php` (PHP only);
`php tests/metadata.php <file>…` lists the metadata found in JPEG, PNG and WebP files.

```bash
tests/editor-upload.sh
```

Manual checks in a browser: open the block editor as an administrator and as an editor,
change the post author and save; open *Tools → Site Health* and check the *Security* tests.

The translation template is generated with:

```bash
wp i18n make-pot . languages/neotrendy-wp-hardening.pot --exclude=tests --slug=neotrendy-wp-hardening \
    --headers='{"Report-Msgid-Bugs-To":"https://github.com/neotrendy/neotrendy-wp-hardening/issues"}'
```

## License

GPL-2.0-or-later. See [LICENSE](LICENSE).
