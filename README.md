# NOX OS – Official Package Repository

**The official software distribution and update repository for NOX OS.**

[![Repository](https://img.shields.io/badge/Repository-Official-7c5cff)](https://github.com/thenewpagandawn/nox-os-updates)
[![Stable](https://img.shields.io/badge/Channel-Stable-success)](https://thenewpagandawn.github.io/nox-os-updates/dists/stable/)
[![Development](https://img.shields.io/badge/Channel-Development-orange)](https://thenewpagandawn.github.io/nox-os-updates/dists/development/)

## Overview

This repository hosts the official APT package distribution infrastructure for **NOX OS**, the operating system developed and maintained by **THE NEW PAGAN DAWN**.

It provides the software packages, distribution metadata, cryptographic signatures, checksums and release documentation required by NOX OS to receive and install system updates.

The repository is published through GitHub Pages and is designed to work with APT-compatible package management systems.

## Official Repository

**APT Repository URL**

https://thenewpagandawn.github.io/nox-os-updates/

**GitHub Repository**

https://github.com/thenewpagandawn/nox-os-updates

**Published branch:** `gh-pages`

## Distribution Channels

Two package distribution channels are maintained:

| Channel | Purpose |
|---|---|
| `stable` | Stable NOX OS packages and approved updates |
| `development` | Development packages and updates |

### Repository Configuration

| Property | Value |
|---|---|
| Origin | NOX OS |
| Label | NOX OS Stable / NOX OS Development |
| Components | `main` |
| Architectures | `amd64`, `all` |
| Package format | Debian `.deb` |
| Package manager | APT |
| Repository metadata | Debian APT |
| Publication | GitHub Pages |

## Repository Structure

```text
nox-os-updates/
│
├── assets/
│
├── changelogs/
│   ├── stable/
│   └── development/
│
├── dists/
│   ├── stable/
│   │   ├── InRelease
│   │   ├── Release
│   │   └── main/
│   │
│   └── development/
│       ├── InRelease
│       ├── Release
│       └── main/
│
├── licenses/
│
├── pool/
│   ├── stable/
│   └── development/
│
├── .nojekyll
├── SHA256SUMS
├── index.html
├── patch-notes.html
└── nox-archive-keyring.gpg
```

The repository contains the package archive, APT distribution metadata, release information, changelogs and public signing key.

## Package Ecosystem

The repository distributes NOX OS components, including:

- `nox-os-release` – NOX OS release information.
- `nox-update-client` – update management.
- `nox-archive-keyring` – repository signing keyring.
- `nox-installer` – installation components.
- `nox-security-ui` – security interface.
- `nox-home-encryption` – home encryption components.
- `nox-nix-ai-client` – Nix AI client.
- `nox-app-center` – application center.
- `nox-antivirus` – antivirus components.
- `nox-support` – support components.
- `nox-admin-tools` – administration tools.

Additional packages provide desktop integration, themes, media utilities, development tools and edition-specific functionality.

## Security and Package Verification

Repository integrity and authenticity are supported through cryptographic verification mechanisms.

### APT Repository Signatures

The repository publishes signed `InRelease` metadata.

APT clients can verify the metadata signatures using the trusted NOX OS archive signing key.

### Archive Signing Key

Public keyring:

https://thenewpagandawn.github.io/nox-os-updates/nox-archive-keyring.gpg

Fingerprint:

```text
5802 AD20 A8DC 8882 24E2 E611
A45B 6982 3305 BDF6
```

### Integrity Checksums

The repository provides a `SHA256SUMS` manifest for package integrity verification.

APT Release metadata also includes SHA-256 and SHA-512 checksums for repository index files.

**Security recommendation:** Always verify the repository signing key fingerprint through an independently trusted NOX OS communication channel before importing the key. Never bypass APT signature verification.

## Release Management

The repository maintains separate stable and development distribution channels.

Release information and update documentation are available at:

- [Stable distribution](https://thenewpagandawn.github.io/nox-os-updates/dists/stable/)
- [Development distribution](https://thenewpagandawn.github.io/nox-os-updates/dists/development/)
- [Release notes and changelog](https://thenewpagandawn.github.io/nox-os-updates/patch-notes.html)
- [SHA256SUMS](https://thenewpagandawn.github.io/nox-os-updates/SHA256SUMS)

Package updates are distributed through the NOX OS update infrastructure and the integrated application management interface.

## NOX OS

NOX OS is an independently developed Linux-based desktop operating system maintained by THE NEW PAGAN DAWN.

The project focuses on:

- System security and encrypted storage.
- User privacy and local data processing.
- Centralized system configuration.
- Signed software distribution.
- Integrated system administration.
- Local AI assistance through Nix AI.

The operating system is based on Ubuntu, with additional NOX-specific components and customizations.

## Official Project Information

**Project:** NOX OS  
**Organization:** THE NEW PAGAN DAWN  
**Technical Department:** NOX OS Technical Department

- Official organization: https://thenewpagandawn.eu/
- Project announcement: https://thenewpagandawn.eu/stiri/lansare-nox-os-1-0-sistemul-de-operare-tnpd
- Package repository: https://github.com/thenewpagandawn/nox-os-updates
- Repository website: https://thenewpagandawn.github.io/nox-os-updates/
- Technical support: tehnic@thenewpagandawn.eu

## Licensing

NOX OS includes independently developed components and third-party software.

Individual packages and their respective dependencies are distributed under their applicable licenses.

See the `licenses/` directory for available licensing information.

Ubuntu, Linux, GNOME and other third-party trademarks and software remain the property of their respective owners.

## Maintenance

This repository is maintained by THE NEW PAGAN DAWN's technical team.

For technical issues, repository-related questions or package distribution concerns, contact:

**tehnic@thenewpagandawn.eu**

---

**NOX OS**  
*Security. Privacy. Sovereignty.*

Developed and maintained by **THE NEW PAGAN DAWN**.
