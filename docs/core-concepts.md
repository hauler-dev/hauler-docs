---
title: Core Concepts
description: Core Concepts Documentation for Hauler
sidebar_label: Core Concepts
---

Hauler is built around a small set of concepts that follow your artifacts from where they are published to where they are needed in disconnected and airgapped environments. Understanding how they fit together makes the rest of these docs easier to follow:

- **Content** is the artifacts you want to move, such as images, charts, files, directories, and git repositories.
- **Stores** are where Hauler keeps that content locally as OCI artifacts.
- **Manifests** and **Collections** declare which content belongs in a store.
- **Hauls** are portable archives of a store that you carry into disconnected and airgapped environments.
- **Distribution** is how that content is served or copied once it arrives.
- **Verification** is how you confirm that content is exactly what was published.

![hauler-diagram](/img/hauler-diagram.png)

## Content

:::tip SUMMARY:

`Content` is the artifacts Hauler moves, such as images, charts, files, directories, and git repositories, along with their supporting artifacts.

:::

In Hauler's terminology, `content` refers to the artifacts you want to deliver: **container images, helm charts, files, directories, and git repositories**. Every piece of content is stored as an OCI (Open Container Initiative) artifact, which gives Hauler a single, standardized way to store, inspect, and move any type of artifact.

Images also bring their **supporting artifacts** with them, such as signatures, attestations, SBOMs, and OCI referrers. These travel with the image into disconnected and airgapped environments, so its supply chain information is never left behind.

See [Hauler Content](guides-references/hauler-content.md) for details on each content type.

## Store

:::tip SUMMARY:

The `Store` is the local OCI layout where Hauler keeps all of your content.

:::

Every `hauler store` command works against a store, which is a directory on disk (`store` by default) organized like an OCI layout - `hauler store save` adds the `oci-layout` marker so the haul is a complete OCI layout. Content is added to the store, inspected in the store, packaged from the store, and served from the store.

Layers already in the store are not downloaded again. `hauler store add` and `hauler store sync` log how many layers were fetched and how many were already cached, i.e. `✓ added ghcr.io/hauler-dev/library/busybox:stable (1 layer, 2.2 MB, 1.9s, 1 cached)`.

Each store has a unique store ID and keeps an audit log of the changes made to it, and `hauler store info --check` validates every artifact in the store to confirm nothing is missing or corrupted.

### Store IDs

Each store records its unique ID in `store.json`, and Hauler tracks where each store was last seen in `stores.json` under the hauler directory (`~/.hauler` by default). When `--store` isn't an existing directory, Hauler also accepts a store ID, or a unique prefix of one, so a store can be found by its ID from any directory. `hauler store info` prints the store path and store ID.

### Audit Logs

The `hauler store` commands that add, move, remove, or serve content write an audit entry to two logs. `hauler login` and `hauler logout` write only to the global log:

| Log | Location | Contents |
|:---:|:---:|:---:|
| global | `<hauler directory>/audit.log` | every entry, with the store path and the verbose details |
| store | `<store>/audit.log` | a portable copy of each entry that travels with the store |

Each entry records the `audit-id` (shared by every entry from one command), `store-id`, `timestamp`, `command`, `type`, `reference`, and `digest`, plus the `artifacts` for `save`, `copy`, `extract`, and `load`. Set the level with `--audit-level` or `HAULER_AUDIT_LEVEL`:

| Level | Records |
|:---:|:---:|
| `none` | nothing |
| `standard` | the entry above (default) |
| `verbose` | the entry above, plus the user, hostname, IP address, global flag values, `HAULER_*` variables, and command flags in the global log |

URLs are recorded without credentials or query strings, and `hauler login` and `hauler logout` record only the registry host. `hauler store save` packs the store's audit log into the haul, and `hauler store load` merges it into the receiving store and records the haul's ID, so the history follows the content across the airgap.

## Manifests and Collections

:::tip SUMMARY:

`Manifests` declare content in a file, and `Collections` group content that represents a desired end result.

:::

Content can be added one artifact at a time from the command line, but Hauler also supports a declarative approach with manifests. A manifest is a YAML file that lists the images (`kind: Images`), charts (`kind: Charts`), files (`kind: Files`), directories (`kind: Directories`), and git repositories (`kind: Git`) you want, so the same store can be rebuilt reliably for every release with `hauler store sync`. Manifests can be kept locally or fetched from a remote url.

A `collection` is a group of content that together represents a desired end result, such as every image, chart, and file needed to stand up an application. Operators can define their own collections with manifests, and RGS Supported Customers can sync collections for the Rancher products directly from the RGS Carbide Registry.

See [Hauler Manifests](guides-references/hauler-manifests.md) and [Hauler Collections](guides-references/hauler-collections.md) for more details.

## Haul

:::tip SUMMARY:

A `Haul` is a compressed archive of a store that you carry into disconnected and airgapped environments.

:::

`hauler store save` packages a store into a haul, a single compressed archive (`haul.tar.zst` by default). The haul is the unit you actually transfer, by whatever means your environment allows, such as physical media or a one-way transfer. On the other side, `hauler store load` unpacks one or more hauls back into a store.

Hauls can be split into chunks to fit your transfer media, limited to a specific platform, and saved in a format that containerd can import directly.

## Distribution

:::tip SUMMARY:

Hauler serves or copies content once it reaches disconnected and airgapped environments.

:::

Once a haul is loaded, Hauler can distribute its content in a few ways:

- `hauler store serve registry` serves images and charts through an embedded OCI registry.
- `hauler store serve fileserver` serves files through an embedded fileserver.
- `hauler store serve git` (EXPERIMENTAL) serves git repositories for cloning.
- `hauler store copy` seeds an existing registry or a directory with the content of the store.
- `hauler store extract` writes individual artifacts back out to disk.

## Verification

:::tip SUMMARY:

Hauler can verify image signatures with cosign before content is saved to the store.

:::

Hauler uses [cosign](https://github.com/sigstore/cosign) to verify image signatures as content is added to the store, whenever a public key (`--key`) or a keyless identity (the certificate identity and OIDC issuer flags) is provided. Each image is resolved to a digest once, and that exact digest is verified and stored, so what you verified is exactly what you stored.

Because signatures and attestations travel with the image, teams on the disconnected and airgapped side can verify the same artifacts again with cosign once they are served or copied into a registry.

See [Hauler Manifests](guides-references/hauler-manifests.md) for verification examples.
