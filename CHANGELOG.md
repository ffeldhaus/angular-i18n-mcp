# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.3.0] - 2026-01-12

### Added
- Created `CHANGELOG.md` to track project history.
- Explicit documentation for Gemini CLI configuration in `README.md`.
- Added `Why use this MCP server?` section to `README.md`.

### Changed
- **Breaking Change**: Removed `update_translation` tool.
- **Breaking Change**: Renamed `bulk_update_translations` tool to `update_translations` (plural) to consolidate single and multi-unit updates.
- Refactored internal update logic to use batching by default, reducing token usage for LLMs.
- Updated `README.md` to reflect consolidated tools and better categorize features.

## [1.2.0] - 2026-01-12

### Added
- Support for **XLIFF 1.2** format in addition to 2.0.
- New `get_i18n_settings` tool to retrieve configuration from `angular.json`.
- Dynamic discovery of translation format from `angular.json`.
- Paginated listing with `list_all_translations` and `list_new_translations`.

### Fixed
- Improved escaping for single/double quotes and special characters in XLIFF files.
- Refined `list_new_translations` to correctly identify `state="initial"` across different XLIFF versions.

## [1.1.0] - 2026-01-12

### Changed
- Migrated from deprecated `Server` class to the newer `McpServer` SDK.
- Updated internal architecture for better maintainability.

### Added
- `extract_i18n` tool to automate string extraction using Angular CLI.
- Integration tests for core functionality.

## [1.0.0] - 2026-01-05

### Added
- Initial release with basic XLIFF 2.0 support.
- Tools for listing and updating translations.
