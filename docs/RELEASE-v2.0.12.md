# PRISM Studio 2.0.12

PRISM Studio 2.0.12 ships runtime safety and release-evidence fixes after the 2.0.11 release.

## Changes

- Keeps browser approvals on one workflow authority. The MCP adapter rejects unsupported direct approval writes.
- Records file mutations before callback work and allows failed operations to retry.
- Removes newly staged artifact blobs when metadata persistence fails.
- Restores themes without deleting the working target on rename or sync failure.
- Serializes theme registry registration and restore operations.
- Bounds dashboard artwork and reference scans and retained artwork history.
- Drains dashboard mutations and watcher work before cleanup, with a bounded retry-safe shutdown.
- Adds focused regression coverage for these failure, race, and retention paths.

## Verification

- Python suite: 400 tests and 230 subtests.
- Browser suite: 15 tests.
- Node extension suite: 53 tests.
- Rebuild-pack suite: 19 tests and 40 subtests.
- Source manifest: 203 files verified.
- M8 release gate: passed with reproducible ZIP, sdist, and wheel artifacts.

Native Windows and macOS behavior, physical LAN clients, recipient applications, and human participant research remain outside this package validation scope.
