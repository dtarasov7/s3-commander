# S3 Commander

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![Version](https://img.shields.io/badge/Version-1.11.0-orange)](CHANGELOG.md)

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
- `ca_bundle`: path to CA bundle for TLS verification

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

## Security Notes

- Do not commit plaintext credentials to Git.
- Prefer encrypted config or Vault in shared environments.
- Passing secrets via CLI arguments (for example `--vault-pass`) may expose them in shell history/process list.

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
