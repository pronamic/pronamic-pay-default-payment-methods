# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.2.0] - 2026-12-23

### Changed

- Raised the minimum required PHP version to 8.3, which is required by `wp-pay/core` since version 4.36.
- Updated the PayPal and Triodos Bank logos to their new branding.
- The plugin package is considerably smaller, because the Triodos Bank card background no longer contains a 2.2 MB image.

### Composer

- Changed `php` from `>=8.0` to `>=8.3`.
- Changed `wp-pay/core` from `^4.0` to `^4.37`.
- Changed `pronamic/wp-pay-logos` from `v2.3.2` to `v2.3.4`.
	Release notes: https://github.com/pronamic/wp-pay-logos/releases/tag/v2.3.4

Full set of changes: [`1.1.0...1.2.0`][1.2.0]

## [1.1.0] - 2026-07-31

### Added

- Added online banking payment methods for Czechia (CZ) and Slovakia (SK).

## [1.0.1] - 2026-04-15

### Changed

- Updated iDEAL QR payment method name to "iDEAL | Wero QR".

## [1.0.0] - 2026-04-15

### Added

- Initial release with 54 default payment methods for Pronamic Pay.

[Unreleased]: https://github.com/pronamic/pronamic-pay-default-payment-methods/compare/v1.2.0...HEAD
[1.2.0]: https://github.com/pronamic/pronamic-pay-default-payment-methods/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/pronamic/pronamic-pay-default-payment-methods/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/pronamic/pronamic-pay-default-payment-methods/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/pronamic/pronamic-pay-default-payment-methods/releases/tag/v1.0.0
