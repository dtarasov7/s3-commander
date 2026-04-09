# S3 Commander - User Guide

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

## 1. Purpose

S3 Commander is a dual-pane TUI file manager for working with local filesystems and S3-compatible storage (Ceph, MinIO, AWS S3, etc.) in a single interface.

This guide covers day-to-day workflows: startup, navigation, copy/move, delete, object versioning, filtering, and bookmarks.

## 2. System Requirements

- Python 3.9+
- Packages: `urwid`, `boto3`, `botocore`, `requests`
- `cryptography` is required only for encrypted-config mode

Install dependencies:

```bash
pip install urwid boto3 botocore requests cryptography
```

## 3. Configuration Setup

By default, the app uses `s3_config.json`.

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

- `buckets`: strict static bucket list (skip list-buckets API)
- `extra_buckets`: additional buckets merged with API-discovered buckets
- `verify_ssl`: enable/disable TLS certificate verification (`true` by default)
- `ca_bundle`: path to CA bundle for TLS verification

TLS notes:
- set `verify_ssl` to `false` only in non-production/test environments.
- use `ca_bundle` when endpoint certificate chain is signed by a private/custom CA.

## 4. Running the Application

Mode 1 (plaintext, default):

```bash
python s3-commander.py -c s3_config.json
```

Mode 2 (encrypted config):

```bash
python config_encryptor.py s3_config.json s3_config.json.enc
python s3-commander.py -e s3_config.json.enc
```

Mode 3 (HashiCorp Vault):

```bash
python s3-commander.py \
  --vault-url http://127.0.0.1:8200 \
  --vault-path secret/data/s3commander \
  --vault-user <username>
```

Notes:

- If `--vault-pass` is not provided, Vault password is requested interactively.
- Passwords passed via CLI are less secure (shell history/process list).
- Runtime errors are logged to `s3-commander.log` by default.

Logging options:

- `--debug`: enable extended debug logging.
- `--log-file <path>`: write logs to a custom file path.

## 5. Interface and Panel Modes

Each pane can be in one of these modes:

- `FS`: local filesystem
- `S3 Endpoints`: list of configured endpoints
- `S3 Buckets`: buckets of the selected endpoint
- `S3 Objects`: objects inside selected bucket and prefix

Use `Tab` to switch the active pane.

The status line at the bottom shows available actions and shortcuts.

## 6. Keyboard Shortcuts

Main:

- `Tab`: switch active pane
- `F2`: sort
- `F3`: view
- `F4`: object/bucket info
- `F5`: copy
- `F6`: move
- `F7`: create directory (FS)
- `F8`: delete
- `F9`: purge old versions (keep latest)
- `F10`: quit
- `F11`: toggle bucket versioning

Navigation and selection:

- `Enter`: open folder/bucket/endpoint or confirm in dialogs
- `Ins`: select/unselect current item
- `+`: select by pattern
- `-`: unselect by pattern
- `*`: invert selection

Additional:

- `/`: filter current list
- `Ctrl+V`: Quick View
- `Ctrl+B`: save current location as bookmark
- `Alt+B`: open bookmarks
- In S3 connection error dialog: `S` (or `Ы` in Russian layout) saves diagnostics report to file

## 7. Common Workflows

### 7.1 Navigate to S3 Objects

1. Open S3 mode (endpoint list).
2. Select an endpoint.
3. Select a bucket.
4. Open a prefix or file.

### 7.2 Copy/Move

1. Select items in the source pane.
2. Open destination folder/bucket/prefix in the target pane.
3. Press `F5` (copy) or `F6` (move).
4. Confirm in the dialog.

Supported directions:

- FS -> FS
- FS -> S3
- S3 -> FS
- S3 -> S3

### 7.3 Delete

1. Select files/directories/objects/buckets.
2. Press `F8`.
3. Confirm deletion.

Progress and transfer speed are shown for bulk operations.

## 8. Working with S3 Versioning

### 8.1 Bucket Versioning Control

- Open a bucket.
- Press `F11` to enable/suspend versioning.

### 8.2 Object Versions

When an object has multiple versions, you can:

- view a selected version
- copy a selected version
- move a selected version
- delete a selected version

### 8.3 Purge Old Versions

- Select versioned objects.
- Press `F9`.
- Confirm purge (keeps the latest version).

## 9. Filtering, Sorting, and Viewing

Filtering:

- Press `/` to enter filter input mode.
- Type filter pattern.
- Press `/` again or `Esc` to exit filter mode.

Sorting:

- `F2` switches sort mode.

Viewing:

- `F3` opens file viewer.
- `Ctrl+V` enables quick preview.
- `F4` shows detailed info (metadata, ACL/owner, URI, response headers/IDs, backend hints for S3).
- For optional S3 APIs, `F4` now shows explicit status (`None`, `Unavailable (...)`, `Unsupported (...)`) instead of hiding fields.

## 10. Bookmarks

Save:

- Go to a target FS directory or S3 location.
- Press `Ctrl+B` and enter a name.

Open:

- Press `Alt+B`.
- Select bookmark and press `Enter`.

Delete bookmark:

- In bookmark dialog, press `Delete` on selected entry.

## 11. Security

- Do not store production credentials in Git in plaintext.
- For shared environments, prefer Vault or encrypted config.
- CLI password arguments are less secure than interactive input.

## 12. Troubleshooting

- `ModuleNotFoundError` on startup: install dependencies with `pip`.
- Endpoint is unreachable: verify URL, DNS/network, port, and TLS settings (`verify_ssl`, `ca_bundle`).
- S3 connection diagnostic dialog now includes endpoint stage, API metadata, DNS/TCP/TLS probes, and certificate details.
- In the connection error dialog, use `Save to file (S/Ы)` to persist the full report to a text file.
- In `F4` info, `Unavailable (...)` usually means permission issue; `Unsupported (...)` usually means backend/API limitation.
- Check runtime log (`s3-commander.log` by default) for stack traces and operation-level errors.
- Vault error: check `--vault-url`, `--vault-path`, permissions, and auth method.
- Encrypted config decryption error: verify password and `.enc` file integrity.

## Architecture Diagrams

PlantUML source files are available in `diagramms/`:

- `diagramms/architecture-context.puml`
- `diagramms/architecture-context-ru.puml`
- `diagramms/architecture-components.puml`
- `diagramms/architecture-components-ru.puml`
- `diagramms/architecture-config-loading.puml`
- `diagramms/architecture-config-loading-ru.puml`
- `diagramms/architecture-operation-flow.puml`
- `diagramms/architecture-operation-flow-ru.puml`

## 13. Useful Project Files

- `s3-commander.py`: main application
- `config_encryptor.py`: JSON config encryption helper
- `s3_config.json`: sample plaintext config
- `s3_config.json.enc`: sample encrypted config
- `diagramms/`: architecture diagrams in PlantUML format

## License

MIT License. See `LICENSE`.

## Author

**Tarasov Dmitry**
- Email: dtarasov7@gmail.com

## Attribution

Parts of this code were generated with AI assistance.
