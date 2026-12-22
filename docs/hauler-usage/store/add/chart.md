---
title: Hauler Store Add Chart
description: Hauler Store Add Chart Usage Documentation
sidebar_label: Chart
---

### Overview

`hauler store add chart` fetches a Helm chart - from an HTTP(S) repository, an OCI registry, or a local path - and stores it as an OCI artifact in the content store.

Reach for this on the internet-connected side when you need a chart available offline. Charts on their own are rarely enough, though: the container images a chart deploys live in separate registries and are **not** pulled automatically. Add `--add-images` to also collect the images referenced by the chart's templates, annotations, and image lock files, and `--add-dependencies` to pull dependent (subchart) charts as well. For a repeatable set of charts, define them in a [Hauler manifest](#hauler-manifest-for-charts) and run [`hauler store sync`](../sync.md) instead of adding them one by one.

> **Note:** Image discovery renders the chart with `helm template`, so results depend on the values and Kubernetes version used. Review the collected images with [`hauler store info`](../info.md) before relying on them.

**An example with available flags...**

```bash
hauler store add chart <chart-name> --repo <chart-repository> --version <chart version>
```

### Command Overview

```yaml
Usage:
  hauler store add chart [flags]

Examples:
  # fetch local helm chart
  hauler store add chart path/to/chart/directory --repo .

  # fetch local compressed helm chart
  hauler store add chart path/to/chart.tar.gz --repo .

  # fetch remote oci helm chart
  hauler store add chart hauler-helm --repo oci://ghcr.io/hauler-dev

  # fetch remote oci helm chart with version
  hauler store add chart hauler-helm --repo oci://ghcr.io/hauler-dev --version 1.2.0

  # fetch remote helm chart
  hauler store add chart rancher --repo https://releases.rancher.com/server-charts/stable

  # fetch remote helm chart with specific version
  hauler store add chart rancher --repo https://releases.rancher.com/server-charts/latest --version 2.10.1

  # fetch remote helm chart and rewrite path
  hauler store add chart hauler-helm --repo oci://ghcr.io/hauler-dev --rewrite custom-path/hauler-chart:latest

Flags:
      --add-dependencies[=true|false]           (Optional) Fetch dependent helm charts
      --add-images[=true|false]                 (Optional) Fetch images referenced in helm charts
      --ca-file string                          (Optional) Location of CA Bundle to enable certification verification
      --cert-file string                        (Optional) Location of the TLS Certificate to use for client authentication
  -j, --concurrency int                         (Optional) Maximum number of charts and their discovered images to fetch and store concurrently (1 = serial; also via HAULER_CONCURRENCY, explicit flag wins) (default 5)
      --exclude-extras[=true|false]             (Optional) Exclude cosign signatures, attestations, SBOMs, and OCI referrers when pulling images discovered via --add-images
  -h, --help[=true|false]                       help for chart
      --insecure-skip-tls-verify[=true|false]   (Optional) Skip TLS certificate verification
      --key-file string                         (Optional) Location of the TLS Key to use for client authentication
      --keyring string                          (Optional) Location of public keyring used by --verify (default: $HOME/.gnupg/pubring.gpg)
      --kube-version string                     (Optional) Override the kubernetes version for helm template rendering (default "v1.34.1")
      --no-progress[=true|false]                (Optional) Disable the live progress display
      --password string                         (Optional) Password to use for authentication
  -p, --platform string                         (Optional) Specify the platform of the image, e.g. linux/amd64. Not allowed with a digest-pinned multi-platform image
  -g, --registry string                         (Optional) Specify the registry of the image for images that do not already define one
      --repo string                             Location of the chart (https:// | http:// | oci://)
      --rewrite string                          (Optional) Rewrite artifact path to specified string
      --username string                         (Optional) Username to use for authentication
      --values stringArray                      (Optional) Specify helm chart values when fetching images
      --verify[=true|false]                     (Optional) Verify the chart before fetching it
      --version string                          (Optional) Specify the version of the chart (v1.0.0 | 2.0.0 | ^2.0.0)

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

### Example Commands for Charts

```bash
# fetch local helm chart
hauler store add chart path/to/chart/directory --repo .

# fetch local compressed helm chart
hauler store add chart path/to/chart.tar.gz --repo .

# fetch remote oci helm chart
hauler store add chart hauler-helm --repo oci://ghcr.io/hauler-dev

# fetch remote oci helm chart with version
hauler store add chart hauler-helm --repo oci://ghcr.io/hauler-dev --version 1.1.1

# fetch remote helm chart
hauler store add chart rancher --repo https://releases.rancher.com/server-charts/stable

# fetch remote helm chart with specific version
hauler store add chart rancher --repo https://releases.rancher.com/server-charts/latest --version 2.10.1

# fetch remote helm chart and rewrite path
hauler store add chart hauler-helm --repo oci://ghcr.io/hauler-dev --rewrite custom-path/hauler-chart:latest

# fetch remote helm chart and associated images
hauler store add chart gitea --repo https://dl.gitea.com/charts --add-images

# fetch remote helm chart and dependent chart(s)
hauler store add chart gitea --repo https://dl.gitea.com/charts --add-dependencies

# fetch remote helm chart and associated images using custom helm values
hauler store add chart policy-reporter --repo https://kyverno.github.io/policy-reporter --add-images --values values.yaml

# fetch remote helm chart from a repository with a private ca
hauler store add chart internal-chart --repo https://charts.internal.example.com --ca-file /path/to/ca.pem

# fetch remote helm chart from a repository with a self-signed or otherwise unverifiable certificate
hauler store add chart internal-chart --repo https://charts.internal.example.com --insecure-skip-tls-verify
```

### Configuring TLS for Chart Repositories

Use `--ca-file` to trust a private or internal CA when fetching from an HTTP(S) or OCI chart repository that presents a certificate not signed by a public CA, or `--insecure-skip-tls-verify` to skip certificate verification entirely. Unlike `hauler store add image`, this command does **not** fall back to the `CA_FILE` / `INSECURE_SKIP_TLS_VERIFY` environment variables when run standalone - use the flags directly, or use [`hauler store sync`](../sync.md), which does support the environment variables for chart entries.

> **Note:** Avoid setting `--ca-file` and `--insecure-skip-tls-verify` together - if both are set, `--insecure-skip-tls-verify` takes precedence and the CA file is not read. When neither is set, the system's default CA bundle is used. For `oci://` chart repositories, `--ca-file` adds the CA file to the system's default CA bundle instead of replacing it. For `https://` chart repositories, Helm trusts only the CA file. A CA file that can't be read or holds no certificates fails the command.

### Hauler Manifest for Charts

Used with [`hauler store sync`](../sync.md). CLI flags override per-chart fields, which override manifest-level annotations.

```yaml title="hauler-chart-manifest.yaml"
apiVersion: content.hauler.cattle.io/v1
kind: Charts
metadata:
  name: hauler-content-charts-example
  annotations:
    # global TLS options for all charts in the manifest (avoid setting both... insecure-skip-tls-verify wins if both are set)
    hauler.dev/ca-file: <path-to-ca-bundle>
    hauler.dev/insecure-skip-tls-verify: "true"
    # platform, registry, and exclude-extras apply to images found with add-images
    hauler.dev/platform: <platform>
    hauler.dev/registry: <registry>
    hauler.dev/exclude-extras: "true"
spec:
  charts:
    # fetch helm chart
    - name: <chart-name>
      # https:// or http:// or oci://
      repoURL: <chart-repository>
      # semver complaint
      version: <chart-version>
      # TLS options for fetching this chart (avoid setting both... insecureSkipTLSVerify wins if both are set)
      caFile: <path-to-ca-bundle>
      insecureSkipTLSVerify: false
      # client certificate for mutual TLS
      certFile: <path-to-cert>
      keyFile: <path-to-key>
      # allow plain http for oci:// chart repositories
      plainHTTP: false
      # credentials for http(s) chart repositories, read from environment variables (use hauler login for oci://)
      usernameEnv: <username-env-var>
      passwordEnv: <password-env-var>
      # pass the credentials to every domain, including chart URLs on other hosts
      passCredentialsAll: false
      # verify the chart's provenance file with a GPG keyring
      verify: false
      keyring: <path-to-keyring>
      # skip signatures, attestations, sboms, and referrers for images found with add-images
      exclude-extras: false
```

> **Note:** `usernameEnv` and `passwordEnv` must both be set, and both environment variables must be set and not empty when the manifest is synced.

### Example Manifest for Charts

```yaml title="hauler-chart-manifest.yaml"
apiVersion: content.hauler.cattle.io/v1
kind: Charts
metadata:
  name: hauler-content-charts-example
spec:
  charts:
    # fetch helm chart
    - name: rancher
      repoURL: https://releases.rancher.com/server-charts/stable
    # fetch helm chart with specific version
    - name: rancher-cluster-templates
      repoURL: oci://ghcr.io/rancherfederal/charts
      version: 0.6.1
```

### Example Manifest with Rewrite

```yaml title="hauler-chart-manifest.yaml"
apiVersion: content.hauler.cattle.io/v1
kind: Charts
metadata:
  name: hauler-content-charts-example
spec:
  charts:
    # fetch helm chart
    - name: <chart-name>
      # https:// or http:// or oci://
      repoURL: <chart-repository>
      # semver complaint
      version: <chart-version>
      # rewrite in store
      rewrite: <desired-chart-reference>
```

### Example Manifest with Add Images

```yaml title="hauler-chart-manifest.yaml"
apiVersion: content.hauler.cattle.io/v1
kind: Charts
metadata:
  name: hauler-content-charts-example
spec:
  charts:
    # fetch helm chart
    - name: <chart-name>
      # https:// or http:// or oci://
      repoURL: <chart-repository>
      # semver complaint
      version: <chart-version>
      # add associated images
      add-images: true
```

### Example Manifest with Dependent Charts

```yaml title="hauler-chart-manifest.yaml"
apiVersion: content.hauler.cattle.io/v1
kind: Charts
metadata:
  name: hauler-content-charts-example
spec:
  charts:
    # fetch helm chart
    - name: <chart-name>
      # https:// or http:// or oci://
      repoURL: <chart-repository>
      # semver complaint
      version: <chart-version>
      # add dependent charts
      add-dependencies: true
```

### Example Manifest with Custom Helm Values

```yaml title="hauler-chart-manifest.yaml"
apiVersion: content.hauler.cattle.io/v1
kind: Charts
metadata:
  name: hauler-content-charts-example
spec:
  charts:
    # fetch helm chart
    - name: <chart-name>
      # https:// or http:// or oci://
      repoURL: <chart-repository>
      # semver complaint
      version: <chart-version>
      # add associated images
      add-images: true
      # values files used when extracting the container images
      valuesFiles:
        - "values.yaml"
```

### Example Manifest with Platform

```yaml title="hauler-chart-manifest.yaml"
apiVersion: content.hauler.cattle.io/v1
kind: Charts
metadata:
  name: hauler-content-charts-example
spec:
  charts:
    # fetch helm chart
    - name: <chart-name>
      # https:// or http:// or oci://
      repoURL: <chart-repository>
      # semver complaint
      version: <chart-version>
      # add associated images
      add-images: true
      # platform of the images
      platform: <platform>
```