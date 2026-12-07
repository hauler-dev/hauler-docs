---
title: Hauler Manifests
description: Hauler Manifests Documentation
sidebar_label: Hauler Manifests
---

A Hauler manifest is a declarative YAML description of the [content](hauler-content.md) you want in your store. Instead of adding artifacts one at a time, you list them in a manifest and apply it with [`hauler store sync`](../hauler-usage/store/sync.md), keeping your hauls reproducible and version-controlled.

Each manifest describes a single content `kind` - `Images`, `Charts`, `Files`, `Directories`, or `Git` - and a single file may hold multiple documents separated by `---`. Manifest-level `annotations` set defaults for every entry in the manifest, while per-artifact fields override those defaults. The examples below show the schema for each kind.

## Example Manifest for Images

Please review the [Images](../hauler-usage/store/add/image.md) content page for more detailed information.

```yaml title="hauler-image-manifest.yaml"
apiVersion: content.hauler.cattle.io/v1
kind: Images
metadata:
  name: hauler-content-images-example
  annotations:
    # global flags for all images in the manifest
    # image flags override global flags
    # example: platform set globally, but not observed if set per image
    # example: registry set globally, but not observed if set per image
    hauler.dev/platform: <platform>
    hauler.dev/registry: <registry>
    # example: keyless signature validation set globally, but not observed if set per image
    hauler.dev/certificate-identity-regexp: <certificate-identity>
    hauler.dev/certificate-oidc-issuer: <certificate-issuer>
    # repository claim from GH identity token for GitHub workflows
    hauler.dev/certificate-github-workflow-repository: <GH-repo>
    # example: set transparency log verification to true (not compatible with airgap)
    hauler.dev/use-tlog-verify: true
spec:
  images:
    # fetch image
    - name: neuvector/scanner
    # fetch image with full image reference
    - name: docker.io/neuvector/updater:latest
    # fetch image with full image reference with digest
    - name: docker.io/neuvector/updater@sha256:0076b356368c9988eec5f3cead771d29a377074b982f22800f4d9c8c3b215a56
    # fetch image with full image reference, specific version, specific platform
    - name: docker.io/longhornio/longhorn-ui:v1.6.0
      platform: linux/amd64
    # fetch image with full image reference, specific version, specific platform, and signature verification
    - name: docker.io/longhornio/longhorn-manager:v1.6.0
      key: cosign-public-key.pub
      platform: linux/amd64
    # fetch image with full image reference, specific version, specific platform, signature verification, and rewrite
    - name: docker.io/longhornio/longhorn-manager:v1.6.0
      key: cosign-public-key.pub
      platform: linux/amd64
      rewrite: rancher.io/longhornio/longhorn-manager:v1.6.0
```

## Example Manifest for Charts

Please review the [Charts](../hauler-usage/store/add/chart.md) content page for more detailed information.

```yaml title="hauler-chart-manifest.yaml"
apiVersion: content.hauler.cattle.io/v1
kind: Charts
metadata:
  name: hauler-content-charts-example
  annotations:
    # example: platform and registry apply to images found with add-images
    hauler.dev/platform: <platform>
    hauler.dev/registry: <registry>
spec:
  charts:
    # fetch helm chart
    - name: rancher
      repoURL: https://releases.rancher.com/server-charts/stable
    # fetch helm chart with specific version
    - name: rancher-cluster-templates
      repoURL: oci://ghcr.io/rancherfederal/charts
      version: 0.6.1
    # fetch helm chart with specific version and dependent helm charts and images
    - name: rancher-cluster-templates
      repoURL: oci://ghcr.io/rancherfederal/charts
      version: 0.6.1
      add-images: true
      add-dependencies: true
    # fetch helm chart with specific version and images using custom values files, example use cases:
    # * fix templating issues due to required Helm Values
    # * enable a feature that requires additional images
    - name: rancher-cluster-templates
      repoURL: oci://ghcr.io/rancherfederal/charts
      version: 0.6.1
      add-images: true
      valuesFiles:
        - "values.yaml"
    # fetch helm chart with specific version and images and set the platform used for the images
    - name: kube-vip
      repoURL: https://kube-vip.github.io/helm-charts/
      version: 0.9.9
      add-images: true
      platform: linux/amd64
```

## Example Manifest for Files

Please review the [Files](../hauler-usage/store/add/file.md) content page for more detailed information.

```yaml title="hauler-file-manifest.yaml"
apiVersion: content.hauler.cattle.io/v1
kind: Files
metadata:
  name: hauler-content-files-example
spec:
  files:
    # fetch remote file
    - path: https://get.rke2.io
    # fetch remote file and assign new name
    - path: https://get.rke2.io
      name: install.sh
    # fetch local file
    - path: path/to/local/file.txt
    # fetch local file and assign new name
    - path: path/to/local/file.txt
      name: local-file.txt
```

## Example Manifest for Directories

Please review the [Directories](../hauler-usage/store/add/directory.md) content page for more detailed information.

```yaml title="hauler-directory-manifest.yaml"
apiVersion: content.hauler.cattle.io/v1
kind: Directories
metadata:
  name: hauler-content-directories-example
spec:
  directories:
    # add local directory (relative to this manifest)
    - path: path/to/local/configs
    # add local directory and assign new name
    - path: path/to/local/configs
      name: my-configs
```

## Example Manifest for Git

Please review the [Git](../hauler-usage/store/add/git.md) content page for more detailed information.

```yaml title="hauler-git-manifest.yaml"
apiVersion: content.hauler.cattle.io/v1
kind: Git
metadata:
  name: hauler-content-git-example
spec:
  git:
    # clone remote repository
    - path: https://github.com/hauler-dev/hauler-helm.git
    # clone remote repository and assign new name
    - path: https://github.com/hauler-dev/hauler-helm.git
      name: hauler-helm-chart
    # add local bare repository (relative to this manifest)
    - path: path/to/local/myrepo.git
    # clone private repository using credentials from environment variables
    - path: https://github.com/example/private-repo.git
      usernameEnv: GIT_USERNAME
      passwordEnv: GIT_TOKEN
```

## Store and Retries Annotations

Two annotations apply to a whole manifest document:

| Annotation | Effect |
|:---:|:---:|
| `hauler.dev/store` | syncs the document into a different store, unless `--store` is passed |
| `hauler.dev/retries` | sets the number of retries for the document, unless `--retries` is passed |

## Validating Manifests

Manifests are decoded leniently, so a misspelled key is silently ignored. Point your editor at the published schema by adding this line to the top of the file:

```yaml
# yaml-language-server: $schema=https://hauler.dev/schemas/v1/hauler-manifest.json
```

Or validate in CI:

```bash
check-jsonschema --schemafile https://hauler.dev/schemas/v1/hauler-manifest.json hauler-manifest.yaml
```
