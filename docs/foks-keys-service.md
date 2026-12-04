# FOKS (Federated Open Key Service) — `wonderland` Deployment & `stash-house` Integration

> **Upstream:** [https://foks.pub/](https://foks.pub/) · [github.com/foks-proj/go-foks](https://github.com/foks-proj/go-foks)  
> **Target Host:** `wonderland` (e.g., `foks.bitsmasher.net`)  
> **Related Projects:** [`stash-house`](../stash-house/README.md) · [`HLD.md`](HLD.md)

---

## 1. Context from `stash-house` & Why FOKS Fits

In [`stash-house/slides/stash.tex`](../stash-house/slides/stash.tex) (lines 281–297), Franklin noted two directions for extending local secret discovery and encryption:
- **Keyringer / encrypted secret storage** for local credentials that `stash-house` identifies as unencrypted.
- **Nostr** decentralized identity and messaging experiments.

**FOKS (Federated Open Key Service)** bridges both: it is an open-source, end-to-end encrypted key and identity service (a federated, post-quantum successor to Keybase) providing:
- **Encrypted Key-Value (KV) secret storage** and **encrypted Git repositories** (client-side encrypted; the server only ever stores ciphertext).
- **Multi-device & YubiKey provisioning** with **automatic team rekeying** when a device or member is revoked.
- **Linear signature chains + Merkle trees** to prevent server rollback, key forgery, or update suppression.
- **Post-quantum hybrid cryptography** layering Curve25519 with ML-KEM.

In our Nostr War Room architecture (`HLD.md`), FOKS on `wonderland` provides a clean, encrypted store for agent `nsec` keys (`.nostr_identity.json`) and lab secrets discovered by `stash-house`.

---

## 2. Server Architecture (`foks-proj/go-foks`)

A FOKS server runs as a suite of Go microservices backed by **PostgreSQL (15+)**:

| Service | Purpose | Auth / Transport |
| :--- | :--- | :--- |
| **`reg`** | Public user registration and login flows | Public TLS (no mTLS) |
| **`user`** | Authenticated user, KV secret, Git, and team operations | Mutual TLS (mTLS) |
| **`probe`** | Discovery service returning hostchains and service endpoints | Public TLS |
| **`beacon`** | Maps raw host IDs (hashes) to routing paths | Public TLS |

---

## 3. Standing Up FOKS on `wonderland`

### Prerequisites
- Linux host (`wonderland`) with **PostgreSQL 15+**, **Go 1.24+**, and a C compiler (for SQLite client/tooling dependencies).
- Dedicated base hostname (e.g., `foks.bitsmasher.net`) with DNS and TLS certificates configured.

### Option A: Quick Server Bootstrap
```bash
/usr/bin/env bash <(curl -fsSL https://pkgs.foks.pub/server-install.sh)
```

### Option B: Source Build & `systemd` Configuration (`go-foks`)
1. Clone `github.com/foks-proj/go-foks` and prepare an isolated work directory for server keys, configs, and generated unit files.
2. Generate production `systemd` configuration:
   ```bash
   /path/to/go-foks/scripts/srv/config.bash \
     --network-mode prod \
     --run-mode systemd \
     --server-mode standalone \
     --base-hostname foks.bitsmasher.net
   ```
3. Step through asset compilation and database initialization:
   ```bash
   ./scripts/build.bash next
   ```

---

## 4. Next Steps for Lab Integration
1. Provision DNS (`foks.bitsmasher.net`) and PostgreSQL 15+ on `wonderland`.
2. Deploy FOKS using `systemd` standalone mode and verify `probe` / `reg` endpoints.
3. Enroll `chonk` and YubiKey devices, then migrate unencrypted credentials flagged by `stash-house` (and agent `.nostr_identity.json` backups) into FOKS encrypted KV storage.
