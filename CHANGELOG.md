# Changelog

All notable changes to this project are documented in this file.

This is the first public changelog entry for the repository, so there are no earlier version records.

## [1.12.0] - 2026-04-08

### Added

- Endpoint-level TLS toggle in config: `verify_ssl` (`true` by default).
- Explicit support and validation for endpoint `ca_bundle` path.
- Detailed S3 connection error diagnostics dialog (stage, API metadata, DNS/TCP/TLS probes, certificate info).
- Save diagnostics report to `.txt` file directly from the connection error dialog (`S` / `Ы` hotkey).
- `F4:Info` updated for better MinIO/Ceph compatibility: backend hints, response metadata, and explicit optional-feature statuses (`None` / `Unavailable` / `Unsupported`).
- Added runtime logging to file: errors are always persisted; `--debug` enables extended operation traces.

## [1.11.0] - 2026-03-29

### Added

- Initial public release of S3 Commander.
- Dual-pane TUI workflow for local filesystem and S3-compatible storage endpoints.
- Multi-endpoint configuration loading from plaintext JSON, encrypted config, and HashiCorp Vault.
- Cross-mode file operations: FS -> FS, FS -> S3, S3 -> FS, S3 -> S3.
- S3 object version workflows, including version actions and old-version purge.
- Project documentation set: README (EN/RU), User Guides (EN/RU), and architecture PlantUML diagrams (EN/RU).

### Notes

- This is the first changelog entry; historical versions were not tracked in `CHANGELOG.md`.
