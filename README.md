<img src="docs/assets/hero.svg" width="100%" alt="Zyvor Kubeza: Kubernetes for the edge, made calm.">

# Zyvor Kubeza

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

## This repository

It holds the public site (GitHub Pages, branch `main`, path `/`, no build step) and the binary releases. Run `sh scripts/check.sh` to verify links, metadata, external URLs and the sitemap. For early access or questions, write to sales@zyvor.dev. Zyvor Kubeza is built on K3s; K3s is a trademark of SUSE and Zyvor Kubeza is not affiliated with SUSE or Rancher.

## License

**Free, with no order** ([Kubeza Site Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. This applies where other text here says a paid order is needed.

Zyvor Kubeza is under the Zyvor Production Licence v2.0. Under the [Free Use Addendum](FREE-USE-ADDENDUM.md), evaluation is free for 60 days on any number of nodes (no production use), and use on up to 3 nodes for your own internal operations, production included, is free; beyond that a paid Order is needed. See [LICENSE](LICENSE) and [NOTICE](NOTICE). Pricing: https://zyvor.dev/pricing · Sales: sales@zyvor.dev · https://zyvor.dev/buy

The source repository is private; to request access, write to sales@zyvor.dev.
