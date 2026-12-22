---
title: Hauler Store Sync
description: Hauler Store Sync Usage Documentation
sidebar_label: Sync
---

### Overview

`hauler store sync` syncs content to the content store. Content can be sourced from one or more Hauler manifests (`--filename`), plain-text image lists (`--image-txt`), or RGS product collections (`--products`). All sources may be combined in a single invocation and are processed into the same store, unless a manifest document sets the `hauler.dev/store` annotation and `--store` is not passed.

**An example with available flags...**

```bash
hauler store sync --filename <file-name> --platform <platform> --key <cosign-public-key> --registry <registry-url>
```

### Command Overview

```yaml
Usage:
  hauler store sync [flags]

Flags:
      --ca-file string                                  (Optional) Location of CA Bundle to enable certification verification
      --certificate-github-workflow-repository string   (Optional) Cosign certificate-github-workflow-repository option
      --certificate-identity string                     (Optional) Cosign certificate-identity (either --certificate-identity or --certificate-identity-regexp required for keyless verification)
      --certificate-identity-regexp string              (Optional) Cosign certificate-identity-regexp (either --certificate-identity or --certificate-identity-regexp required for keyless verification)
      --certificate-oidc-issuer string                  (Optional) Cosign option to validate oidc issuer
      --certificate-oidc-issuer-regexp string           (Optional) Cosign option to validate oidc issuer with regex
  -j, --concurrency int                                 (Optional) Maximum number of artifacts to fetch and store concurrently (1 = serial; also via HAULER_CONCURRENCY, explicit flag wins) (default 5)
      --dry-run[=true|false]                            (Optional) Output product manifest content to stdout instead of processing it (requires --products)
      --exclude-extras[=true|false]                     (Optional) Exclude cosign signatures, attestations, SBOMs, and OCI referrers when pulling images
  -f, --filename strings                                Specify the name of manifest(s) to sync
  -h, --help[=true|false]                               help for sync
  -i, --image-txt strings                               Specify local or remote image.txt file(s) to sync images
      --insecure-skip-tls-verify[=true|false]           (Optional) Skip TLS certificate verification
  -k, --key string                                      (Optional) Location of public key to use for signature verification
      --no-progress[=true|false]                        (Optional) Disable the live progress display
  -p, --platform string                                 (Optional) Specify the platform of the image... i.e linux/amd64 (defaults to all). Not allowed with a digest-pinned multi-platform image
  -c, --product-registry string                         (Optional) Specify the product registry. Defaults to RGS Carbide Registry (rgcrprod.azurecr.us)
      --products strings                                (Optional) Specify the product name to fetch collections from the product registry i.e. rancher=v2.10.1,rke2=v1.31.5+rke2r1
  -g, --registry string                                 (Optional) Specify the registry of the image for images that do not already define one
      --trust-remote-manifests[=true|false]             (Optional) Allow remote manifests to use local paths and credentials
      --use-tlog-verify[=true|false]                    (Optional) Allow transparency log verification (defaults to false)

Global Flags:
      --audit-level string           Set the audit logging level (none, standard, verbose) (defaults standard)
      --blob-concurrency int         (Optional) Override the maximum number of concurrent blob writes (0 auto-derives from --concurrency where set, otherwise defaults to 16)
  -d, --haulerdir string             Set the location of the hauler directory (default $HOME/.hauler)
      --ignore-errors[=true|false]   Warn and continue instead of failing on errors, including storing images that failed verification (defaults false)
  -l, --log-level string             Set the logging level (i.e. info, debug, warn) (defaults info)
  -r, --retries int                  Set the number of retries for operations (0 uses HAULER_RETRIES, otherwise defaults to 3)
  -s, --store string                 Set the directory to use for the content store
  -t, --tempdir string               (Optional) Override the default temporary directory determined by the OS
  -w, --work-dir string              (Optional) Set the directory for output that commands would otherwise write to the current directory (default: current directory)
```

### Syncing from a Hauler Manifest

The most common way to sync content is from one or more Hauler manifests. Each manifest is a YAML document (or multi-document file) describing `Images`, `Charts`, `Files`, `Directories`, or `Git` content. See the [Image](./add/image.md), [Chart](./add/chart.md), [File](./add/file.md), [Directory](./add/directory.md), and [Git](./add/git.md) pages for the manifest schema of each content kind.

> **Note:** Relative paths for `Directories`, `Git`, and chart `valuesFiles` are resolved against the manifest's own directory, while `Files` paths are resolved against the current directory. Remote manifests can't use local paths or credentials... see [Syncing from a Remote Manifest](#syncing-from-a-remote-manifest).

```bash
# sync a single manifest
hauler store sync --filename hauler-manifest.yaml

# sync multiple manifests
hauler store sync --filename images.yaml --filename charts.yaml

# sync a remote manifest
hauler store sync --filename https://example.com/hauler-manifest.yaml
```

A value beginning with `http://` or `https://` is downloaded before processing, so manifests can be referenced directly by URL.

### Syncing from a Remote Manifest

A manifest downloaded over `http://`/`https://` (or fetched with `--products`) can't read local files or use local credentials, since it could otherwise copy them into the store or send them to a server of its choosing:

- `Files` - every `path` must be an `http://`/`https://` URL
- `Charts` - every chart must come from a remote repository, with no `usernameEnv`, `passwordEnv`, `certFile`, `keyFile`, `caFile`, or `valuesFiles`
- `Git` - every `path` must be a remote URL, with no `usernameEnv`, `passwordEnv`, `sshKey`, `certFile`, `keyFile`, or `caFile`
- `Directories` - refused entirely

Pass `--trust-remote-manifests` to lift these restrictions for a manifest you trust. Hauler logs a warning for each remote manifest it trusts.

```bash
hauler store sync --filename https://example.com/hauler-manifest.yaml --trust-remote-manifests
```

### Syncing from an images.txt File

In addition to Hauler manifests, `hauler store sync` can populate the store directly from a plain-text list of image references using the `--image-txt` (`-i`) flag. This is useful when you already have a flat list of images - for example, the `*-images.txt` files published alongside many Rancher and Kubernetes distribution releases.

The file is a newline-delimited list of image references, one per line. Blank lines and lines beginning with `#` are ignored, and leading/trailing whitespace on each line is trimmed:

```bash
# sync a local images.txt file
hauler store sync --image-txt images.txt

# sync a remote images.txt file
hauler store sync --image-txt https://example.com/path/to/images.txt

# sync multiple images.txt files (local and/or remote)
hauler store sync --image-txt images.txt --image-txt extra-images.txt

# sync a specific platform from an images.txt file
hauler store sync --image-txt images.txt --platform linux/amd64
```

> **Note:** Entries in an `images.txt` file have no per-image fields, so rewrites are not available - use a Hauler manifest when you need them. The `--platform`, `--exclude-extras`, `--key`, keyless verification, `--ca-file`, and `--insecure-skip-tls-verify` flags apply to every entry, and `--registry` applies to entries that don't name a registry.

### Syncing Rancher Products

The `--products` flag fetches a curated collection manifest for a Rancher product directly from a product registry, then syncs all of its content. Products are specified as `name=version`, and multiple products may be comma-separated or passed via repeated flags.

```bash
# sync a single product
hauler store sync --products rancher=v2.10.1

# sync multiple products
hauler store sync --products rancher=v2.10.1,rke2=v1.31.5+rke2r1

# sync from a custom product registry
hauler store sync --products rke2=v1.31.5+rke2r1 --product-registry <registry-url>
```

When `--product-registry` is not set, products are fetched from the RGS Carbide Registry (`rgcrprod.azurecr.us`).

Each product manifest is also written to the current directory as `<product>-manifest.yaml`, or to `--work-dir` (`HAULER_WORK_DIR`) when set.

> **Note:** The default registry used by `--products` and `--product-registry` will be changing in a future release; Hauler emits a warning when these flags are used.

#### Previewing a Product Manifest with `--dry-run`

Use `--dry-run` (which requires `--products`) to fetch and print a product's collection manifest to stdout **without** writing anything to the store. Log output is suppressed so the YAML can be piped or redirected cleanly.

```bash
# print a product manifest to stdout
hauler store sync --products rke2=v1.31.5+rke2r1 --dry-run

# save the resolved manifest to a file for inspection or editing
hauler store sync --products rke2=v1.31.5+rke2r1 --dry-run > rke2-manifest.yaml
```

### Concurrency, Retries, and Progress

Use `--concurrency` (`-j`) to set how many artifacts are fetched at once (default 5), and `--blob-concurrency` to cap how many layers are written to the store at once. When `--blob-concurrency` isn't set, it's four times `--concurrency`, between 16 and 32. A failed fetch is tried up to `--retries` times in total (default 3). These can also be set with `HAULER_CONCURRENCY`, `HAULER_BLOB_CONCURRENCY`, and `HAULER_RETRIES`.

```bash
# fetch 10 artifacts at once and try each one up to 5 times
hauler store sync --filename hauler-manifest.yaml --concurrency 10 --retries 5

# turn off the live progress display
hauler store sync --filename hauler-manifest.yaml --no-progress
```

### Excluding Extras

By default, syncing an image also pulls its associated cosign signatures, attestations, SBOMs, and OCI referrers. Pass `--exclude-extras` to fetch only the image itself, reducing the size of the resulting store:

```bash
hauler store sync --filename hauler-manifest.yaml --exclude-extras
```

### Configuring TLS for Sync Sources

`--ca-file` and `--insecure-skip-tls-verify` control how `hauler store sync` connects to registries and remote hosts for `Images`, `Charts`, and `Files` content, as well as `--image-txt` sources. Both flags can also be set via the `CA_FILE` and `INSECURE_SKIP_TLS_VERIFY` environment variables, which apply whenever the corresponding flag isn't explicitly passed.

```bash
# via flag, applied to every source synced in this run
hauler store sync --filename hauler-manifest.yaml --ca-file /path/to/ca.pem

# via environment variable
CA_FILE=/path/to/ca.pem hauler store sync --filename hauler-manifest.yaml
```

For `Images`, `Charts`, and `Files` manifests, TLS settings can also be set per-entry or manifest-wide via annotations - see the [Image](./add/image.md#configuring-tls-for-registry-connections), [Chart](./add/chart.md#configuring-tls-for-chart-repositories), and [File](./add/file.md#configuring-tls-for-remote-files) pages. Precedence is CLI flag (or environment variable) &gt; per-entry field &gt; manifest annotation, and an explicit `--insecure-skip-tls-verify=false` on the CLI always wins over a per-entry or annotation value that tries to turn it on.

> **Note:** `ca-file` and `insecure-skip-tls-verify` are resolved separately for each entry, and if an entry ends up with both, `insecure-skip-tls-verify` takes precedence and the CA file is not read. Pass `--insecure-skip-tls-verify=false` to force certificate verification for every entry. When nothing is set, the system's default CA bundle is used. A CA file adds to the system's default CA bundle instead of replacing it (except for `https://` chart repositories, where Helm trusts only the CA file), and a CA file that can't be read or holds no certificates is an error.
