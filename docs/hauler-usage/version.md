---
title: Hauler Version
description: Hauler Version Usage Documentation
sidebar_label: Hauler Version
---

### Overview

`hauler version` prints the current version of `hauler`.

### Command Overview

```yaml
Usage:
  hauler version [flags]

Aliases:
  version, v

Flags:
  -h, --help                help for version
      --json                Set the output format to JSON

Global Flags:
      --audit-level string           Set the audit logging level (none, standard, verbose) (defaults standard)
  -d, --haulerdir string             Set the location of the hauler directory (default $HOME/.hauler)
      --ignore-errors                Warn and continue instead of failing on errors, including storing images that failed verification (defaults false)
  -l, --log-level string             Set the logging level (i.e. info, debug, warn) (defaults info)
  -w, --work-dir string              (Optional) Set the directory for output that commands would otherwise write to the current directory (default: current directory)
```

### Example Outputs

```bash
 __    __       ___       __    __   __       _______ .______
|  |  |  |     /   \     |  |  |  | |  |     |   ____||   _  \
|  |__|  |    /  ^  \    |  |  |  | |  |     |  |__   |  |_)  |
|   __   |   /  /_\  \   |  |  |  | |  |     |   __|  |      /
|  |  |  |  /  _____  \  |  `--'  | |  `----.|  |____ |  |\  \----.
|__|  |__| /__/     \__\  \______/  |_______||_______|| _| `._____|
hauler: Airgap Swiss Army Knife

GitVersion:    2.2.0
GitCommit:     fa8ba05
GitTreeState:  clean
BuildDate:     2026-12-22T20:32:17Z
GoVersion:     go1.27.5-X:boringcrypto
Compiler:      gc
Platform:      darwin/arm64
```

```json
{
  "gitVersion": "2.2.0",
  "gitCommit": "fa8ba05",
  "gitTreeState": "clean",
  "buildDate": "2026-12-22T20:32:17Z",
  "goVersion": "go1.27.5-X:boringcrypto",
  "compiler": "gc",
  "platform": "darwin/arm64"
}
```
