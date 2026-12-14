# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-12-14

### Changed
- `hryvinskyi/magento2-client-address` `1.1.*`: it adds the visitor's address the store trusts
  (`Api\ClientAddressInterface` and **Stores > Configuration > General > Web > Visitor Address**), which
  `hryvinskyi/magento2-cookie-consent` 1.4 and later require, so both suites install together. The privacy consent
  modules stay at `1.0.*` and behave as before.

## [1.0.0] - 2026-11-30

### Added
- The pack installs `hryvinskyi/magento2-privacy-consent-api`, `hryvinskyi/magento2-privacy-consent`,
  `hryvinskyi/magento2-privacy-consent-admin-ui`, `hryvinskyi/magento2-privacy-consent-frontend` and the shared block
  `hryvinskyi/magento2-client-address`, `1.0.*` each.
- The pack suggests `hryvinskyi/magento2-privacy-consent-gdpr`, `hryvinskyi/magento2-privacy-consent-gdpr-frontend` and
  `hryvinskyi/magento2-privacy-consent-import-scommerce`.
