<img src="docs/assets/hero.svg" width="100%" alt="Zyvor Kubeza: Kubernetes for the edge, made calm.">

# Zyvor Kubeza

<p align="center"><b>A small Kubernetes for small places.</b></p>

Kubernetes for the edge, made calm: a K3s-based distribution for people who run small clusters on Linux hosts. [Website](https://zyvorai.github.io/zyvor-kubeza-site/) &nbsp;·&nbsp; [Releases](https://github.com/zyvorai/zyvor-kubeza-site/releases)

**Status: early preview.** It is a prototype that has run on test virtual machines, not on physical hardware. Every release is marked as a pre-release.

## Quickstart

On a disposable Linux VM (amd64 or arm64) with `curl` and `sudo`:

```bash
base=https://github.com/zyvorai/zyvor-kubeza-site/releases/download/v1.2.3
curl -fsSLO $base/install.sh
ZKUBE_BASE_URL=$base sh install.sh      # download, check SHA-256, then `sudo zkube up`
```

Set `ZKUBE_BASE_URL` as shown: without it the script looks in the private source repository and the download fails. Add `--download-only` to fetch and check without installing. The script checks SHA-256 only; to check signatures, follow the cosign command in the [release notes](https://github.com/zyvorai/zyvor-kubeza-site/releases). Offline bundles are on the same release.

## Install path

```mermaid
flowchart LR
  A[install.sh] --> B[Download the release] --> C{SHA-256 matches?}
  C -- yes --> D["sudo zkube up"] --> E[K3s-based cluster]
  C -- no --> F[Stop]
```

## This repository

It holds the public site (GitHub Pages, branch `main`, path `/`, no build step) and the binary releases. Run `sh scripts/check.sh` to verify links, metadata, external URLs and the sitemap. For early access or questions, write to sales@zyvor.dev. Zyvor Kubeza is built on K3s; K3s is a trademark of SUSE and Zyvor Kubeza is not affiliated with SUSE or Rancher.

## Licence

**Free** on up to 3 nodes for your own use, production included.\
**Free to evaluate** for 60 days on any number of nodes (not for production).\
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Covered by the [Zyvor Production Licence v2.0](LICENSE) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.

The source repository is private; to request access, write to sales@zyvor.dev.
