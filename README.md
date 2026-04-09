# S3 Commander

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![Version](https://img.shields.io/badge/Version-1.12.0-orange)](CHANGELOG.md)

S3 Commander is a dual-pane terminal file manager for Amazon S3-compatible storage (Ceph, MinIO, AWS S3, and similar endpoints).

It combines local filesystem browsing and S3 operations in one TUI, with support for multiple endpoints, object versioning, bookmarks, and secure config loading.

## Features

- Dual-pane TUI workflow (local FS and S3 side by side)
- Multiple S3 endpoints in one config
- Copy/move/delete between:
- local -> local
- local -> S3
- S3 -> local
- S3 -> S3
- Bucket and object navigation with filtering and sorting
- Object version support:
- view versions
- copy/move specific version
- delete specific version
- purge old versions (keep latest)
- Bucket versioning toggle
- Bookmarks for FS and S3 locations
- Detailed S3 connection diagnostics dialog (DNS/TCP/TLS/API details)
- Save connection error report to file from the dialog
- Improved `F4:Info` for MinIO/Ceph/AWS: backend hint + explicit unsupported/access-denied statuses
- Runtime logging to file (errors always, extended trace in debug mode)
- Config loading modes:
- plaintext JSON file
- encrypted config file (password-based)
- HashiCorp Vault

## Requirements

- Python 3.9+ (recommended)
- Pip packages:
- `urwid`
- `boto3`
- `botocore`
- `requests`
- `cryptography` (required only for encrypted config mode)

Install dependencies:

```bash
pip install urwid boto3 botocore requests cryptography
```

## Quick Start

1. Create `s3_config.json` (example below).
2. Run the app:

```bash
python s3-commander.py
```

## Configuration

Default config file: `s3_config.json`

Minimal example:

```json
{
  "endpoints": [
    {
      "name": "Local Ceph",
      "url": "http://localhost:7480",
      "access_key": "your-access-key",
      "secret_key": "your-secret-key"
    }
  ]
}
```

Optional endpoint fields:

- `buckets`: static list of buckets (if set, used as strict list)
- `extra_buckets`: additional buckets merged with API-discovered list
- `verify_ssl`: TLS certificate verification toggle (`true` by default, set `false` to skip certificate validation)
- `ca_bundle`: path to CA bundle for TLS verification

TLS notes:
- `verify_ssl: false` disables TLS certificate checks (for test environments only).
- `ca_bundle` is used when `verify_ssl` is enabled and endpoint uses custom CA.

## Run Modes

### 1) Plaintext config (default)

```bash
python s3-commander.py -c s3_config.json
```

### 2) Encrypted config

Encrypt config first:

```bash
python config_encryptor.py s3_config.json s3_config.json.enc
```

Run with encrypted file:

```bash
python s3-commander.py -e s3_config.json.enc
```

You will be prompted for the decryption password.

### 3) HashiCorp Vault

```bash
python s3-commander.py \
  --vault-url http://127.0.0.1:8200 \
  --vault-path secret/data/s3commander \
  --vault-user <username>
```

Vault password is requested interactively (or can be passed via `--vault-pass`, less secure).

### 4) Debug and Logging

By default, the app writes `ERROR` level events to `s3-commander.log`.

Enable extended logging:

```bash
python s3-commander.py --debug
```

Custom log file path:

```bash
python s3-commander.py --log-file /path/to/s3-commander.log
```

## Keyboard Shortcuts (Main)

- `Tab`: switch active pane
- `F2`: sort
- `F3`: view
- `F4`: info
- `F5`: copy
- `F6`: move
- `F7`: create directory (FS)
- `F8`: delete
- `F9`: purge old versions (for selected versioned S3 objects)
- `F10`: quit
- `F11`: toggle bucket versioning
- `/`: filter current list
- `Ins`, `+`, `-`, `*`: selection controls
- `Ctrl+V`: quick view
- `Ctrl+B`: save bookmark
- `Alt+B`: open bookmarks

Connection error dialog:

- `S` (or `Ы` in Russian keyboard layout): save diagnostics report to file
- `Esc`: close dialog

## Security Notes

- Do not commit plaintext credentials to Git.
- Prefer encrypted config or Vault in shared environments.
- Passing secrets via CLI arguments (for example `--vault-pass`) may expose them in shell history/process list.

## Connection Diagnostics

When S3 connection fails, the app opens a detailed diagnostic dialog with:

- endpoint URL and stage (`ListBuckets`, `ListObjects`, etc.)
- TLS mode (`verify_ssl`) and CA bundle source
- S3 API metadata (status code, request IDs, retry attempts, selected headers)
- endpoint probes (DNS resolution, TCP probe, TLS probe and certificate details)
- actionable hint for the detected failure class

Use `Save to file (S/Ы)` in that dialog to write the full report to a `.txt` file.

For background troubleshooting, see runtime log file (`s3-commander.log` by default).

## F4 Info Across Backends

`F4:Info` now behaves consistently across S3-compatible backends (Ceph, MinIO, AWS S3):

- Shows backend hints from response headers (for example MinIO/Ceph indicators).
- Shows response metadata (HTTP status, request IDs, server header when available).
- For optional APIs that are unavailable, displays explicit status (`None`, `Unavailable (...)`, `Unsupported (...)`) instead of silently hiding fields.

## Architecture Diagrams

PlantUML source files are stored in `diagramms/`.

- `diagramms/architecture-context.puml`
- `diagramms/architecture-context-ru.puml`
- `diagramms/architecture-components.puml`
- `diagramms/architecture-components-ru.puml`
- `diagramms/architecture-config-loading.puml`
- `diagramms/architecture-config-loading-ru.puml`
- `diagramms/architecture-operation-flow.puml`
- `diagramms/architecture-operation-flow-ru.puml`

## Project Files

- `s3-commander.py`: main TUI application
- `config_encryptor.py`: helper for encrypting JSON config
- `s3_config.json`: sample plaintext config
- `s3_config.json.enc`: sample encrypted config
- `diagramms/`: architecture diagrams in PlantUML format

## License

MIT License. See `LICENSE`.

## Author

**Tarasov Dmitry**
- Email: dtarasov7@gmail.com

## Attribution
Parts of this code were generated with assistance
