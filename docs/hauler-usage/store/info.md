---
title: Hauler Store Info
description: Hauler Store Info Usage Documentation
sidebar_label: Info
---

### Overview

`hauler store info` prints out information about the contents of the store, including each artifact's reference, type, platform, layer count, and size. It is the primary way to inspect what a store contains before copying, saving, or removing content.

**An example with available flags...**

```bash
hauler store info --output <format> --type <content-type>
```

### Command Overview

```yaml
Usage:
  hauler store info [flags]

Aliases:
  info, i, list, ls

Flags:
      --check                     (Optional) Check the integrity of each artifact by hashing every blob (slow on large stores)
      --digests                   (Optional) Show digests of each artifact in the output table
  -h, --help                      help for info
      --list-repos                (Optional) List all repository names
  -o, --output string             (Optional) Specify the output format (table | json) (default "table")
      --type string               (Optional) Filter on content type (image | chart | file | directory | git | sigs | atts | sbom | referrer) (default "all")

Global Flags:
      --audit-level string           Set the audit logging level (none, standard, verbose) (defaults standard)
      --blob-concurrency int         (Optional) Override the maximum number of concurrent blob writes (0 auto-derives from --concurrency where set, otherwise defaults to 16)
  -d, --haulerdir string             Set the location of the hauler directory (default $HOME/.hauler)
      --ignore-errors                Warn and continue instead of failing on errors, including storing images that failed verification (defaults false)
  -l, --log-level string             Set the logging level (i.e. info, debug, warn) (defaults info)
  -r, --retries int                  Set the number of retries for operations (0 uses HAULER_RETRIES, otherwise defaults to 3)
  -s, --store string                 Set the directory to use for the content store
  -t, --tempdir string               (Optional) Override the default temporary directory determined by the OS
  -w, --work-dir string              (Optional) Set the directory for output that commands would otherwise write to the current directory (default: current directory)
```

### Example Commands for Info

```bash
# print all store content as a table (default)
hauler store info

# use the 'list' or 'ls' alias
hauler store ls

# filter on a specific content type
hauler store info --type image
hauler store info --type chart
hauler store info --type file
hauler store info --type directory
hauler store info --type git

# check the integrity of every artifact by hashing every blob (slow on large stores)
hauler store info --check

# show artifact digests in the table
hauler store info --digests

# output as JSON (useful for scripting)
hauler store info --output json

# list only the unique repository names in the store
hauler store info --list-repos
```

### Content Types

The `--type` flag filters the output to a single content type. Valid values are:

| Type | Description |
|------|-------------|
| `all` | All content (default) |
| `image` | Container images (listed per-platform for multi-arch images) |
| `chart` | Helm charts |
| `file` | Files |
| `directory` | Directories |
| `git` | Git repositories |
| `sigs` | Cosign signatures |
| `atts` | Cosign attestations |
| `sbom` | SBOMs |
| `referrer` | OCI referrers |

### Example Table Output

```bash
hauler store info
```

```text
┌────────────────────────────────────────────────┬───────┬─────────────┬───────────┬─────────┐
│ REFERENCE                                      │ TYPE  │ PLATFORM    │ #  LAYERS │ SIZE    │
├────────────────────────────────────────────────┼───────┼─────────────┼───────────┼─────────┤
│ docker.io/library/busybox:stable               │ image │ linux/amd64 │ 1         │ 2.2 MB  │
│ hauler/rancher:2.10.1                          │ chart │ -           │ 1         │ 15.1 kB │
│ hauler/rke2-install.sh:latest                  │ file  │ -           │ 1         │ 27.7 kB │
├────────────────────────────────────────────────┼───────┼─────────────┼───────────┼─────────┤
│ store-path: /home/user/store                   │       │             │     Total │  2.2 MB │
│ store-id: 3f1c2a9e-5b7d-4e8a-9c61-2d4b8e0f7a13 │       │             │           │         │
└────────────────────────────────────────────────┴───────┴─────────────┴───────────┴─────────┘
```

### Example JSON Output

```bash
hauler store info --output json
```

```json
{
  "store-path": "/home/user/store",
  "store-id": "3f1c2a9e-5b7d-4e8a-9c61-2d4b8e0f7a13",
  "artifacts": [
    {
      "reference": "docker.io/library/busybox:stable",
      "type": "image",
      "platform": "linux/amd64",
      "digest": "sha256:b7f3d86d6e84fc17718c48bcde1450807faa2d56704205c697b4bd5df7b9e29f",
      "layers": 1,
      "size": 2206402
    },
    {
      "reference": "hauler/rancher:2.10.1",
      "type": "chart",
      "platform": "-",
      "digest": "sha256:fd217be11b910a865e1aa79ce8b4a2fed503f001ba7b5808a1374bef37e33dd6",
      "layers": 1,
      "size": 15085
    },
    {
      "reference": "hauler/rke2-install.sh:latest",
      "type": "file",
      "platform": "-",
      "digest": "sha256:d1fe413e92049839b75a8affa7dd0376c0d33abe67e69499db92fbb71b1f7853",
      "layers": 1,
      "size": 27698
    }
  ]
}
```
