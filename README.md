# Nostr Research & Notes

> *Decentralized identity, relay experimentation, and self-hosted communication notes.*

[![ORCID](https://img.shields.io/badge/ORCID-0000--0003--4586--8500-brightgreen)](https://orcid.org/0000-0003-4586-8500)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)

---

## Overview

This repository collects Nostr identity metadata, client/app bookmarks, and notes on decentralized alternatives to centralized chat platforms.

## Public Identity

| Format | Value |
| :--- | :--- |
| **Public Key (`npub`)** | `npub1lm0tuyv08q2m3z68ygyj8n2l70z9qs3ncmhynljaep7x2reqztqqhq5etf` |
| **Public Key (`hex`)** | `fedebe118f3815b88b47220923cd5ff3c4504233c6ee49fe5dc87c650f2012c0` |

## Repository Contents

- **[HLD.md](HLD.md):** High-Level Design for the 4-way Multi-Agent Nostr War Room (`#lab-ops` over `wss://bitsmasher.net/nostr`).
- **[docs/nostr-war-room.txt](docs/nostr-war-room.txt):** Operational blueprint for NIP-28 / NIP-78 multi-agent coordination.
- **[docs/foks-keys-service.md](docs/foks-keys-service.md):** FOKS (`foks.pub`) architecture, `wonderland` deployment guide, and `stash-house` integration notes.
- **[docs/notes1.txt](docs/notes1.txt):** Additional working notes.
- **[skills/nostr1.md](skills/nostr1.md)** & **[skills/nostr2.md](skills/nostr2.md):** Agent skill specifications for Nostr.
- **[bookmarks/README.md](bookmarks/README.md):** Curated Nostr apps and tools (including [Lantern](https://nostrapps.com/lantern)).

## Discord Replacement & Self-Hosted Federation

### FOKS (Federated Open Key Service)

- [Stand up a FOKS server](https://github.com/foks-proj/go-foks?tab=readme-ov-file#running-your-own-foks-server):

```bash
/usr/bin/env bash <(curl -fsSL https://pkgs.foks.pub/server-install.sh)
```

## License

CC0 1.0 Universal — see [LICENSE](LICENSE) for details.
