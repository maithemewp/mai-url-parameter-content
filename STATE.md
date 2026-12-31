# State
Updated: 2026-12-31 by Claude (Opus 5.6)

## Now

0.5.10 is released (tag only, no GitHub Release). It adds the PHP version guard (`php-guard.php`). 0.5.9 shipped the fleet "current and consistent" pass: the fleet exclusion list in `.distignore` and `.gitattributes`, PHPStan at level 5 with a day-one baseline (8 errors), `config.platform.php` pinned to `Requires PHP` 8.1, a prod-only `vendor/composer/installed.json`, and `mai-sites.json` gitignored.

## Next

Nothing planned.

## Blocked / waiting on

Nothing.

## Verify

- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.

## Gotchas

- `.distignore` and `.gitattributes` are copies of the fleet source in mai-accordion. Keep them byte-identical.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
- No test suite and no npm build.
