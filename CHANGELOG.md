# Changelog

All notable changes to MusicCurator will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.6.10] - Unreleased

### Security

- Update the shared runtime and development dependency `semver` to 7.8.6 to address CVE-2026-137201 (GHSA-rfgr-cjwv-66j6).

## [1.6.9] - Unreleased

### Changed

- Update isolated PHP development tools and frontend build dependencies (Dependabot #99 and #100).
- Align the array key annotations in metadata provider input helpers with the values they accept.

## [1.6.8] - Unreleased

### Changed

- Update frontend dependencies, isolated PHP development tools and GitHub Actions (Dependabot #91–#97).
- Pass the Psalm thread count only once in the static analysis workflow.
- Declare the existing mbstring runtime requirement, resolve redundant metadata checks, and remove obsolete static-analysis baseline entries.
- Include direct npm advisory details in security audit logs without relaxing the dependency policy.
- Update minimatch to 11.0.10, cross-spawn to 7.1.2 and fast-xml-parser to 5.12.1; resolve the related transitive dependencies without adding audit exceptions.

## [1.6.7] - Unreleased

- Remove dismissed developer notices from the page and prevent duplicate notices behind the Nextcloud header.

## [1.6.6] - Unreleased

- Fix mobile developer support notice layout and dismissal.

## [1.6.5] - Unreleased

- Automate building, signing and publishing release archives to GitHub and the Nextcloud App Store.

## [1.6.4] - Unreleased

- Freiwilliger Unterstützungshinweis in der App und Spendenlinks im App Store.

## [1.6.2] - Unreleased

### Fixed

- Update the runtime dependency `fast-xml-parser` to 5.12.0 and its required dependencies to resolve GHSA-474x-hrwr-fgx4 and restore the release security audit.
- Remove legacy controller route attributes that shadow the persistent scan and current settings, folder, metadata and change-history endpoints. Scans now reach the index-writing controller, so a page reload can restore the same tracks instead of an older partial index.
- Add route-registration checks across both attributes and routes.php, plus scan-to-cache regression tests for initially empty and partially populated indexes.

## [1.6.1] - Unreleased

### Added

- Add per-track pending/done review status, filters and persistent review history for explicit review actions, tag writes, undo and file moves.
- Add Nextcloud diagnostics for cache restoration, empty/invalid index rows, scan limits and index/history persistence failures.
- Add isolated PHP/SQLite regression coverage and CI, including cache restoration above 5,000 indexed tracks. Scan resumption remains separate work.

### Changed

- Prepare version 1.6.1 with a versioned app upgrade so Nextcloud applies the review-status and history migration.
- Replace the misleading development-build scan-limit warning.

### Fixed

- Update Psalm's isolated `symfony/filesystem` dependency from 8.1.9 to 8.1.11 to fix GHSA-6prc-h956-hxjq (path traversal through malformed URI-style prefixes). Keep all Composer security audit checks enabled.

## [1.6.0] - Unreleased

### Added

- Localize the interface, confirmations, provider status and application errors in German and English using each Nextcloud user's language; dates use the Nextcloud locale.
- Ship gettext sources and Nextcloud translation catalogs, with validation for coverage, placeholders and plurals.
- Prepare community translation contributions and Nextcloud Transifex onboarding.

## [1.5.2] - Unreleased

### Added

- Allow users to delete saved Last.fm, Discogs, AcoustID, OpenAI and Mistral credentials individually, including legacy stored copies, without changing other settings.

### Changed

- Upgrade Vite from 7.3.7 to 8.3.5 and update the build dependency lockfile.
- Run the complete frontend test suite in the Node CI workflow.
- Upgrade @nextcloud/vue from 9.13.0 to 9.14.0, including its updated Vue runtime and UI fixes (#49).
- Upgrade the isolated Rector development tool from 2.6.7 to 2.8.1 and its PHPStan dependency from 2.2.14 to 2.3.4 (#48).

### Fixed

- Pin minimatch to patched version 11.0.1 across the dependency tree and verify WebDAV glob-filter compatibility.

## [1.5.1] - Unreleased

### Added

- Add an App Store screenshot with labelled sample data and a permanent image URL.
- Add voluntary support links and the GitHub funding button.
- Audit the application and all isolated PHP development-tool lockfiles in CI.

### Fixed

- Resolve npm dependency security advisories and remove the unused Node crypto polyfill dependency tree and previous advisory exceptions.
- Fix PHP security checks by aligning Composer, app requirements and CI with PHP 8.4; keep syntax checks for PHP 8.4 and 8.5.

### Changed

- Upgrade static analysis to Psalm 6.20.3 and migrate the existing Nextcloud 34/35 baselines; existing baseline findings remain documented technical debt.
- Prepare version 1.5.1 for the Nextcloud App Store.

## [1.5.0] - Unreleased

### Added

- Publish MusicCurator-managed M3U8 playlists to Nextcloud Music for use through its Subsonic interface.
- Update the linked server playlist on subsequent publication and report missing or unindexed tracks without replacing an existing playlist with incomplete contents.

### Fixed

- Show failed and unconfigured metadata providers in batch results instead of reporting them as successful searches without matches.
- Reject invalid metadata responses and preserve successful provider results when optional scan-index persistence fails.
- Refresh playlist lists after creation and refresh persisted album metadata after tag writes and undo.
- Restore the complete Vue source and keep Music playlist mapping keys within Nextcloud's 64-character setting limit.

### Changed

- Require PHP 8.2 or newer, consistent with the minimum supported Nextcloud version.
- Keep PHP 8.4 app syntax checks; run the existing Psalm 5 analyzer on PHP 8.3 to avoid its PHP 8.4 crash.
- Update DOMPurify, pbkdf2 and source-map-js to their patched versions; evaluate full and runtime audits with narrowly scoped, expiring exceptions for three reviewed development-tool advisories.
- Explain empty album views and the MP3/FLAC tag-reading scope.

### Known limitations

- Metadata-provider availability and credentials must still be checked on the hosting server.
- Existing source-analysis and formatting findings remain open before release validation is complete.
- Playlist publication requires the optional Nextcloud Music app and its index to include every referenced track.

## [1.0.0] - 2026-09-20

### Changed

- Prepare the 1.0.0 release from the validated main branch.
- Update Vue, ESLint, Stylelint and the OpenAPI extractor together with their configuration.
- Restore automated checks and add an npm security audit gate.
- Document existing PHP analysis findings with version-specific regression baselines.
- Provide a local signing and packaging command; signing keys remain on the release server.

### Known limitations

- MP3 tag writing remains experimental; use backed-up music when testing write operations.
- Existing PHP analysis findings remain documented in docs/ci.md and are not resolved by this release.

## [0.2.15] - 2026-08-29

### First public beta

MusicCurator 0.2.15 is the first public beta release. It is intended for testing on real Nextcloud music libraries and is not yet a final/stable release.

### Added

- Native Nextcloud 34+ interface with responsive mobile navigation and Nextcloud theming.
- Per-user music-library folder selection and recursive library scanning.
- Persistent per-user scan index so an existing library can be restored from the database without rescanning every file on each app open.
- MP3 ID3 and FLAC Vorbis-comment metadata reading.
- Metadata lookup through MusicBrainz, Last.fm, optional Discogs and optional AcoustID/Chromaprint.
- Cross-provider genre enrichment with MusicBrainz first, Last.fm track/artist tags as fallback and Discogs as optional enrichment.
- MusicBrainz release-group genre lookup and release/cover-art metadata.
- Cover artwork in metadata results, albums and playlist views where provider data is available.
- Batch metadata preview with high-confidence auto-selection and manual review for uncertain matches.
- Experimental MP3 metadata writing through ffmpeg stream copy without audio re-encoding.
- Rollback records for changed MP3 metadata fields.
- Track number, year and normalized genre writing for supported MP3 matches.
- Nextcloud Files API move/rename preview and execution with collision and library-boundary checks.
- Change history for file operations.
- Managed `.m3u8` playlist creation from folders.
- MusicCurator-managed playlist marker so user-created playlists are never silently overwritten.
- Extended M3U playlist labels with visible sequence numbers.
- Album-like folders sorted by embedded track number; mixed playlist folders preserve natural filename order.
- MusicBrainz track-position extraction so album track numbers can be written to metadata.
- Optional AI Advisor with OpenAI, Mistral and local Ollama support. AI remains advisory and does not automatically write tags or move files.

### Safety notes

- MP3 tag writing is still marked experimental and should be tested on backed-up music first.
- MusicCurator does not overwrite non-managed `.m3u8` playlists.
- File moves stay inside the configured Nextcloud music library and do not overwrite existing targets.
- Cloud AI providers receive filenames/tags/folder statistics for advisory classification, not the audio files themselves.

### Known limitations

- Embedded tag writing currently supports MP3 only.
- Metadata completeness depends on the configured provider data; ambiguous or missing matches still require manual review.
- Playlist order can only be reconstructed when the source folder already contains usable order information such as track tags or numbered filenames.
- This GitHub beta is not yet a Nextcloud App Store release.

## [Unreleased]

### Planned

- Broader tag-writing support beyond MP3.
- Further playlist maintenance and automatic refresh after file operations.
- Additional metadata confidence and provider-consensus improvements.
- More release packaging and App Store hardening.
