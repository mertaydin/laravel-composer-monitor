## [0.2.5] - 2026-12-22

### Maintenance
- Pin GitHub Actions to current immutable releases, including setup-php 2.41.0 and checkout v7.
- Keep automated dependency and security checks current.

## [0.2.4] - 2026-12-10

### Dependencies
- Extend PHPUnit compatibility through version 13.
- Require Laravel Pint 1.30 or newer while retaining PHP 8.2 compatibility.
- Resolve current compatible development dependencies in CI.

## v0.2.3 - 2026-11-22

- Add `barryvdh/laravel-ide-helper` as a development dependency, selecting a compatible release for the supported Laravel versions.
- Run Laravel Pint across the PHP codebase and add an automated formatting workflow.

## v0.2.2 - 2026-11-19

- Add the shared security CI baseline: Composer audit, PHPStan/Larastan, changed-file Pint checks, PHP syntax validation, and automated tests.
- Add weekly Dependabot updates and resilient Composer dependency resolution.

## v0.2.1 - 2026-11-19

- Add security CI with Composer vulnerability auditing, PHPStan/Larastan analysis, Pint checks, PHP syntax validation, and automated tests.
- Add weekly Dependabot updates for Composer dependencies and GitHub Actions.

# Changelog

## v0.1.30 - 2026-11-19

- Add automated browser capture of the live package dashboard and update the README screenshot.


## v0.1.29 - 2026-11-19

- Make the centered scan loading dialog reliably paint before submitting the dependency check.
- Bump dashboard asset versions to prevent stale published JavaScript from suppressing the loader.
- Update feature-test expectations for the published asset version.

## v0.1.28 - 2026-11-19

- Clarify that published dashboard assets must be force-refreshed after package updates to avoid stale JavaScript and CSS files.

## v0.1.27 - 2026-11-19

- Bump dashboard asset versions together so browsers cannot reuse a stale loading script or stylesheet.
- Wait for the centered loading dialog to paint before submitting the dependency-check request.


## v0.1.26 - 2026-11-19

- Keep the centered loading dialog visible for a browser paint before submitting the dependency check POST request.
- Retain the spinner, animated progress bar, duplicate-submit protection, and POST/redirect behavior.


## v0.1.25 - 2026-11-19

- Restore the centered loading dialog and animated progress bar while the dependency check runs.
- Keep the existing POST/redirect flow and prevent duplicate submissions.


## v0.1.24 - 2026-11-19

- Patch release; retain the refreshed dependency dashboard preview and current Composer actions.


## v0.1.23 - 2026-11-18

- Refresh the README dashboard preview with the latest dependency inventory, update status, security advisory, and package health layout.
- Publish the refreshed documentation preview.


## v0.1.22 - 2026-11-18

- Publish a patch release; no functional code changes.

## v0.1.21 - 2026-11-18

- Clarify the loading message to state that the Composer update command is running in all supported languages.
- Replace the full-screen dependency-check overlay with a slim animated progress bar fixed to the top of the dashboard while preserving the existing POST/redirect flow.

## v0.1.20 - 2026-11-17

- Added per-package Composer Show and Composer Why actions with modal output.
- Added Composer Audit and Composer Suggests actions with structured dashboard dialogs.
- Added translations and responsive modal styling for all supported dashboard languages.

## v0.1.19 - 2026-11-17

- Show a centered, full-screen loading indicator while the dependency check is running.
- Disable the check button during submission to prevent duplicate requests.
- Restore the dashboard controls when the page is shown again, including browser back-forward cache restores.
- Keep loading styles in the external stylesheet for CSP compatibility.

