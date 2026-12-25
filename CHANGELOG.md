# Changelog

All notable changes to LedgerLet are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- A diagram in the README showing how LedgerLet fits together, with a line of code behind every arrow. Bezel Diagram draws it from `bezel-diagram.yml`, redraws it when that file changes, and leaves a comment on a pull request when it may be out of date.

### Changed

- Upgraded Playwright to 1.65.2 and let Dependabot keep it up to date.
- CI can now be started by hand from the Actions tab.
- Frontend dependency updates from Dependabot, including `cross-spawn` 7.1.2 and `@axe-core/playwright`.

## [0.1.0] - 2026-11-04

First tagged release: a working Making Tax Digital (MTD) sandbox build for UK landlords, live on HMRC's sandbox.

### Added

- **Properties:** add, edit and archive properties, with ownership percentage for jointly owned property.
- **Transactions:** record income and expenses, and import bank statements from CSV with duplicate detection.
- **Tax periods:** tax years, quarters, obligations and year-to-date summaries, with the period basis saved as a landlord setting.
- **Sign-in:** provider-agnostic OIDC sign-in, set up with Auth0; a landlord account is created on first sign-in.
- **HMRC connection:** OAuth connection with tokens encrypted at rest and refreshed automatically, plus fraud prevention headers validated against HMRC spec 3.3.
- **HMRC submissions:** NINO and business discovery, obligations, and cumulative quarterly updates with a full audit trail.
- **Frontend:** app shell, Overview, transactions, import, tax year and quarter pages, review and submit, HMRC connection, properties and settings screens.
- **Legal pages:** privacy notice and terms of use.
- **Deployment:** a single Docker image served from one address on Render.
- **CI:** backend tests, frontend type and fixture contract checks, and a phase gate on every push.
- README banner, live demo link, author and licence details.

### Changed

- LedgerLet is now presented as an in-year MTD product.
- Backend dependencies are pinned with lock files.
- Dependabot frontend updates are grouped and limited.

### Fixed

- Error layout on the money in/out question.
- Import now explains why it is blocked beside the button and jumps to the problem row.
- A brand-new account no longer shows false quarter states, and sign-in errors are clearer.
- HMRC's reason is now logged when it refuses an approval.
- Critical dependency alerts resolved.

[Unreleased]: https://github.com/Moghaddam-Labs/ledgerlet/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/Moghaddam-Labs/ledgerlet/releases/tag/v0.1.0
