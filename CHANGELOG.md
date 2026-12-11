# Changelog

All notable changes to `laravel-zoho-oauth` will be documented in this file

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- The `zoho_oauth` migration creates its table only when it is missing, so running it twice, or on a database that already
  has the table, is safe. File name unchanged, so nothing runs again.
- Test credentials are generated at run time with `TestCredentials` instead of being written into
  the tests as literals, which secret scanners reported as leaks. A new guard test,
  `tests/Architecture/NoLiteralCredentialsTest.php`, fails the suite if a literal credential is
  added back, and a second test fails it if a credential's purpose is not a single plain
  lowercase word, since secret scanners read a compound purpose as the credential itself. The
  `laranail/package-tools` floor is now `^0.1.10`, the first release that ships both checks.

- `illuminate/database` is now declared in `require` at `^13.0`. `src/` imports it, and it was only arriving transitively.
- **The Artisan commands are `laranail::crm-tools-zoho-oauth.init`, `.refresh` and `.prune`**, were
  `zoauth:init`, `zoauth:refresh` and `zoauth:prune`. Command names share one flat registry with the
  application and every other package. The commands extend `laranail/package-tools`' base
  `Command` (constraint now `^0.1.3`), which accepts the `::` separator and warns on the old names.
- The "no refresh token" message names `laranail::crm-tools-zoho-oauth.init`.
- **Formatting is a CI gate.** A `Static analysis` workflow runs `vendor/bin/laranail-pint --test`
  against the shared laranail config on every pull request; nothing checked it before.

- The README follows the org documentation standard. Its content moved into `docs/` (installation,
  getting started, configuration, architecture, release, command and model reference, two recipes),
  with stale Laravel 9 scheduling and the unused `ZOHO_SCOPE` setting corrected.

### Fixed

- **The migration is publishable.** The provider called `hasMigrations()` with no file names, so
  the `zoho_oauth` table's migration was neither loaded nor published. It is now registered and
  publishes under `laranail::crm-tools-zoho-oauth-migrations`.
- **Messages print.** The services and the prune command asked for `zoho-oauth::zoauth.*` while the
  translations are registered under `laranail/crm-tools-zoho-oauth`, so every command printed its
  raw key. They use the registered namespace; a test resolves every key the source uses.
- **`ZohoOauth::factory()` works.** The model names its factory, whose class name Laravel's
  convention could not guess.
- **`zoauth:init` and `zoauth:refresh` run.** The provider bound `ZohoOAuthInit` and
  `ZohoOAuthRefresh` under `Simtabi\Laranail\CrmTools\ZohoOAuth\`, where no such classes exist,
  while the commands resolve the real ones under `...\ZohoOAuth\Services\`. Those were never
  bound, so the container tried to autowire four `string` parameters and both commands threw a
  `BindingResolutionException`. The bindings now name the real classes.

### Removed

- **`docs/_config.yml`**, the GitHub Pages (Jekyll) theme config. Pages is not enabled for this repository, so nothing read it; the docs are served by the documentation site. `docs/images/` stays: the credentials recipe uses it.

- **The legacy `docs/index.md` and `docs/instructions.md` pages.** Their content had already
  moved: prerequisites, install, environment and config to `installation.md`; init, refresh,
  scheduling and token use to `getting-started.md` and `recipes/schedule-token-maintenance.md`;
  credential setup (with all eight `images/Step-0N.png`) to
  `recipes/create-zoho-oauth-credentials.md`. They were also wrong where they differed: they showed
  a `revoke()` method that does not exist, spelled the table `zoho_outh`, and linked a pre-rename
  Jekyll path. `docs/images/` stays, since the recipe uses it.

### Deprecated

- `zoauth:init`, `zoauth:refresh` and `zoauth:prune`. Each still runs, including from a schedule,
  after printing one `Deprecated:` line naming its replacement, until the next minor after 0.1.
  Update `Schedule::command()` calls to the scoped names.

## 1.0.0 - 2023-30-03

- initial release

[Unreleased]: https://github.com/laranail/crm-tools-zoho-oauth/compare/v0.1.0...HEAD
