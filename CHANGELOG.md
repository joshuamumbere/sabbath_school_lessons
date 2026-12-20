# Changelog

All notable changes to this project will be documented in this file.

## 0.2.4

- Cumulative update on dart formatting for the clients and parsers files

## 0.2.3

- Statements in an if should be enclosed in a block.

## 0.2.2

- lib/sabbath_school_lessons.dart doesn't match the Dart formatter.
- lib/src/cache.dart doesn't match the Dart formatter.

## 0.2.1

- Comprehensive README: installation, usage guide, configuration, API
  summary, and scale architecture documentation.
- Added pub.dev `topics` for better discoverability.

## 0.2.0

- Committed index architecture: `index/languages.json` and `index/<lang>.json`
  serve all metadata with zero GitHub API requests.
- Local caching with configurable TTLs (`indexTtl`, `contentTtl`) and ETag
  revalidation; stale content is served on transient errors.
- Pluggable `CacheStore` for persisting the cache across app launches.
- `tool/generate_index.dart` to regenerate the index after syncing the fork.
- Falls back to the GitHub Contents API (with optional `githubToken`) when
  index files are absent.

## 0.1.0

- Initial release.
- `SabbathSchoolClient` with configurable owner/repo/branch and optional
  GitHub token.
- Languages and quarters listing, quarter/lesson metadata, daily readings,
  extra feature markdown files, and audio/PDF/video manifests.
