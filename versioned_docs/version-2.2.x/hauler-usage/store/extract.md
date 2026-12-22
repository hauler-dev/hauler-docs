---
title: Hauler Store Extract
description: Hauler Store Extract Usage Documentation
sidebar_label: Extract
---

### Overview

`hauler store extract` writes artifacts from the content store back out to disk. Files, charts, directories, and git repositories are written as they were added, and container images are written as `docker load` compatible tar files. Writing container images as tar files is EXPERIMENTAL.

Use it when you need the raw artifact rather than a running service - for example, to pull an install script, binary, or chart `.tgz` out of the store and use it directly. It is the per-artifact counterpart to [`hauler store serve fileserver`](./serve/fileserver.md), which exposes the same files over HTTP instead. Pass `--output` to choose the destination directory (defaults to the current directory).

A reference matches the same way as [`hauler store remove`](./remove.md) - any artifact whose reference contains the text you pass, with or without the registry, so `busybox` matches every tag of every busybox image. A digest reference (i.e. `ghcr.io/hauler-dev/library/busybox@sha256:...`) also matches an image added by tag when the digests agree. Hauler lists what it found and prompts for confirmation before writing anything (use `--force` to skip the prompt, i.e. in scripts). Run [`hauler store info`](./info.md) first to see the exact references in the store.

> **Note:** Each container image is written to its own tar, named from the full image reference with `_` as the separator (i.e. `ghcr.io/hauler-dev/library/busybox:stable` becomes `ghcr_io_hauler_dev_library_busybox_stable.tar`), and can be loaded with `docker load --input <file>`. A multi-platform image is written for one platform, `linux/<host arch>` by default - use `--platform` (EXPERIMENTAL) to pick another. If any matched image can't be written, no tar is written. To move images into a registry instead, use [`hauler store copy`](./copy.md) or [`hauler store serve registry`](./serve/registry.md).

> **Note:** A directory artifact (added with [`hauler store add directory`](./add/directory.md)) is extracted as a directory and **replaces** any existing directory of the same name in the output directory. See [Extracting a Directory](./add/directory.md#extracting-a-directory). A git repository (added with [`hauler store add git`](./add/git.md)) is extracted the same way, as a bare repository.

**An example with available flags...**

```bash
hauler store extract <artifact-name> --output target-directory

hauler store extract <image-reference> --platform linux/amd64 --output target-directory
```

### Command Overview

```yaml
Usage:
  hauler store extract [flags]

Aliases:
  extract, x

Examples:
  # extract a file
  hauler store extract hauler/install.sh:latest

  # extract an image as a docker load compatible tar
  hauler store extract ghcr.io/hauler-dev/library/busybox:stable

  # extract an image for a specific platform to a directory
  hauler store extract ghcr.io/hauler-dev/library/busybox:stable --platform linux/arm64 --output images

Flags:
  -f, --force                (Optional) Extract artifact(s) without confirmation
  -h, --help                 help for extract
  -o, --output string        (Optional) Set the directory to output (defaults to current directory)
  -p, --platform string      (EXPERIMENTAL) (Optional) Specify the platform written to an image tar... i.e. linux/amd64 (defaults to linux/<host arch> for multi-platform images... one platform per tar)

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
