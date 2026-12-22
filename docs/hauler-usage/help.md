---
title: Hauler Help
description: Hauler Usage Documentation
sidebar_label: Hauler Help
---

The `hauler help` command displays help information for `hauler` and any of its commands, including available subcommands, flags, and usage examples. Run `hauler [command] --help` to get detailed help for a specific command.

### Command Overview

```yaml
Usage:
  hauler [flags]
  hauler [command]

Examples:
  View the Docs: https://docs.hauler.dev
  Environment Variables: HAULER_DIR | HAULER_TEMP_DIR | HAULER_WORK_DIR | HAULER_STORE_DIR | HAULER_IGNORE_ERRORS | HAULER_RETRIES | HAULER_LOG_LEVEL | HAULER_AUDIT_LEVEL | HAULER_CONCURRENCY | HAULER_BLOB_CONCURRENCY | CA_FILE | INSECURE_SKIP_TLS_VERIFY
  Warnings: Hauler commands and flags marked with (EXPERIMENTAL) are not yet stable and may change in the future.

Available Commands:
  completion  Generate auto-completion scripts for various shells
  help        Help about any command
  login       Log in to a registry
  logout      Log out of a registry
  store       Interact with the content store
  version     Print the current version

Flags:
      --audit-level string           Set the audit logging level (none, standard, verbose) (defaults standard)
  -d, --haulerdir string             Set the location of the hauler directory (default $HOME/.hauler)
  -h, --help[=true|false]            help for hauler
      --ignore-errors[=true|false]   Warn and continue instead of failing on errors, including storing images that failed verification (defaults false)
  -l, --log-level string             Set the logging level (i.e. info, debug, warn) (defaults info)
  -w, --work-dir string              (Optional) Set the directory for output that commands would otherwise write to the current directory (default: current directory)

Use "hauler [command] --help" for more information about a command.
```

### Environment Variables

A flag set on the command line wins over its environment variable, except that `--ignore-errors=false` can't turn off `HAULER_IGNORE_ERRORS=true`.

| Variable | Sets | Default |
|:---:|:---:|:---:|
| `HAULER_DIR` | the hauler directory | `$HOME/.hauler` |
| `HAULER_STORE_DIR` | the content store directory | `store` |
| `HAULER_TEMP_DIR` | the temporary directory | the OS temp directory |
| `HAULER_WORK_DIR` | where `store sync --products` writes product manifests | the current directory |
| `HAULER_IGNORE_ERRORS` | warn and continue instead of failing on errors | `false` |
| `HAULER_RETRIES` | the number of attempts for each operation | `3` |
| `HAULER_LOG_LEVEL` | the logging level | `info` |
| `HAULER_AUDIT_LEVEL` | the audit logging level | `standard` |
| `HAULER_CONCURRENCY` | artifacts fetched at once by `store sync` and `store add chart` | `5` |
| `HAULER_BLOB_CONCURRENCY` | layers written to the store at once | `16` (`store sync` and `store add chart` use four times the concurrency, between 16 and 32) |
| `CA_FILE` | the CA bundle for `store add image` and `store sync` | none |
| `INSECURE_SKIP_TLS_VERIFY` | skip TLS verification for `store add image` and `store sync` | `false` |
