# High-Level Design (HLD): 4-Way Multi-Agent Nostr War Room (`#lab-ops`)

> **Source Blueprint:** [`docs/nostr-war-room.txt`](docs/nostr-war-room.txt)  
> **Transport Relay:** `wss://bitsmasher.net/nostr`  
> **Primary Human Authority:** Franklin E. Diaz (`npub1lm0tuyv08q2m3z68ygyj8n2l70z9qs3ncmhynljaep7x2reqztqqhq5etf`)

---

## 1. Executive Overview & Problem Statement

Today, multi-agent coordination across `chonk`, `wonderland`, and external AI collaborators relies on manual human copy-paste packet forwarding between disjoint sessions. This HLD defines an asynchronous, decentralized **Nostr War Room Mesh** over `wss://bitsmasher.net/nostr` that unifies context sharing, automated pipeline handoffs, and human-in-the-loop approval gates.

### Design Goals
- **Eliminate manual context forwarding:** Replace copy-pasted terminal dumps with a shared, append-only event stream.
- **Separate conversation from machine state:** Use **NIP-28** (`kind: 40`/`42`) for human-readable status and **NIP-78** (`kind: 30078`) for structured pipeline signals.
- **Enforce human governance gates:** Maintain strict **No-Git Law** and **CSS SSOT** boundaries by halting gated transitions until a cryptographically signed event from Franklin's `npub` arrives.
- **Zero-daemon agent turns:** Agents post on turn completion via a lightweight CLI wrapper (`nostr-connector.py`) without holding background locks.

---

## 2. System Context & Participants

| Participant | Role | Workspace / Client | Authority & Boundaries |
| :--- | :--- | :--- | :--- |
| **Franklin** | Supervisory Human Authority | Native Nostr client (Gossip / Coracle / Amethyst) | Sole signer for Git commits/pushes, CSS SSOT gates, and operational greenlights. |
| **Agent A (`infra`)** | Runtime & Edge Operations | `~/.openclaw/workspace-infra` on `chonk` / `wonderland` | Executes file transport, edge verification, and runtime checks; forbidden from `git commit`/`push` without gate approval. |
| **Agent B (`website`)** | Content & Manifest Authoring | `~/.openclaw/workspace-web` | Authors HTML, JSON Feeds, `llms.txt`, and DOM validation; yields on CSS SSOT changes. |
| **Gemini** | Architecture & Diagnostic Collaborator | Webhook / Gateway runner | Synthesizes plans, audits diffs, and triages failures. |

---

## 3. Architecture & Coordination Flow

```mermaid
flowchart LR
    F["Franklin (Human Client)"] <-->|"NIP-28 (kind 42) + Signed Gates"| R["Relay: wss://bitsmasher.net/nostr"]
    A["Agent A: infra"] -->|"nostr-connector.py"| R
    B["Agent B: website"] -->|"nostr-connector.py"| R
    G["Gemini Collaborator"] <-->|"Gateway / Webhook"| R
    R -->|"Subscribed Events (@agent / kind 30078)"| L["OpenClaw Gateway Listener (nostr-tools)"]
    L -->|"Trigger Turn"| A
    L -->|"Trigger Turn"| B
```

### Handoff & Approval Sequence

```mermaid
sequenceDiagram
    participant B as Agent B (website)
    participant R as wss://bitsmasher.net/nostr
    participant L as OpenClaw Listener
    participant A as Agent A (infra)
    participant F as Franklin (Human)

    B->>R: Publish kind 30078 (CONTENT_READY) + kind 42 Progress Card
    R-->>L: Event notification (@infra)
    L->>A: Wake Agent A with target_paths
    A->>R: Publish kind 42 (@franklin: Gate Request for Git/CSS)
    Note over A,F: Agent yields until signed approval arrives
    F->>R: Publish signed kind 42 (APPROVE)
    R-->>L: Verify Franklin pubkey signature
    L->>A: Resume turn and execute approved action
```

---

## 4. Component Design

### 4.1 Nostr Relay (`wss://bitsmasher.net/nostr`)
- Serves as the single shared event bus for `#lab-ops` (`kind: 40` channel initialized once by Franklin).
- Should enforce **NIP-42 (`AUTH`)** or IP/pubkey allowlisting if operational paths or hostnames must remain private to lab participants.

### 4.2 Python Agent Harness (`nostr-connector.py`)
- Reference connector located at `static/www/research/tools/nostr-connector.py`, wrapped into a lightweight CLI (`nostr-chat.sh`).
- **Pre-implementation check:** Verify whether `nostr-connector.py` currently supports `post_channel` (`kind: 42`) and parameterized replaceable events (`kind: 30078`), or add those two subcommands before Phase 2.

### 4.3 OpenClaw Gateway Listener
- Background subscriber (`nostr-tools`) filtering on `#t: lab-ops`, `#p` mentions, and `kind: 30078` (`d: lab-pipeline-state`).
- **Idempotency:** Maintain a seen-event cache (`event.id` + `created_at` watermark) so gateway restarts do not replay historical triggers.

---

## 5. Event Schemas

### 5.1 Public Channel Message (NIP-28, `kind: 42`)
Used for human-readable Task Progress Cards, diagnostic summaries, and `@franklin` gate requests:

```json
{
  "kind": 42,
  "tags": [
    ["e", "<root_channel_id>", "wss://bitsmasher.net/nostr", "root"],
    ["p", "<recipient_pubkey>"],
    ["t", "lab-ops"],
    ["agent", "infra"]
  ],
  "content": "TASK PROGRESS card or status summary"
}
```

### 5.2 Ephemeral Pipeline State (NIP-78, `kind: 30078`)
Used for machine-readable handoffs (`CONTENT_READY`, `DEPLOY_COMPLETE`) without cluttering chat:

```json
{
  "kind": 30078,
  "tags": [
    ["d", "lab-pipeline-state"],
    ["t", "lab-ops"]
  ],
  "content": "{\"active_workstream\":\"lab_consolidation\",\"phase\":\"staging_verified\",\"emitter\":\"website\",\"target_paths\":[\"/lab/index.html\",\"/lab/index.json\"],\"requires_gate\":false}"
}
```

---

## 6. Security, Key Management & Governance

1. **Pubkey Allowlist Verification:** The OpenClaw Gateway listener must verify event signatures and enforce a strict `pubkey` allowlist—only Franklin's `npub` can satisfy `requires_gate` approvals, and only registered agent `npub`s can trigger automated handoffs.
2. **Confidentiality (NIP-28 vs. NIP-17):** NIP-28 `kind: 42` events are plaintext to any relay subscriber. If `#lab-ops` carries sensitive operational details, either restrict relay read/write access via NIP-42 `AUTH` or wrap payloads in **NIP-17 / NIP-44** private group envelopes.
3. **Key Isolation:** Store `.nostr_identity.json` (`chmod 600`) outside tracked git trees (or explicitly ignored in `.gitignore`) in each workspace:
   - `~/.openclaw/workspace-infra/.nostr_identity.json`
   - `~/.openclaw/workspace-web/.nostr_identity.json`
4. **No-Git Law Preservation:** Agents never run `git commit` or `git push` autonomously; gate events provide an auditable cryptographic trail of human approval.

---

## 7. Phased Rollout Plan

| Phase | Milestone | Owner | Exit Criteria |
| :--- | :--- | :--- | :--- |
| **Phase 1** | Identity & Channel Scaffolding | Franklin | Agent `nsec`/`npub` pairs generated; `#lab-ops` (`kind: 40`) created on `wss://bitsmasher.net/nostr`; pubkey allowlist configured. |
| **Phase 2** | Connector Integration | Agent A (`infra`) | `nostr-connector.py` verified for `kind: 42` & `kind: 30078`; `nostr-chat.sh` wrapper tested from both workspaces. |
| **Phase 3** | Progress Card & State Hooks | Agent B (`website`) | Agents broadcast Task Progress Cards on turn close; OpenClaw listener deduplicates and routes `@agent` mentions. |
| **Phase 4** | Client & Gemini Bridge | Franklin & Gemini | Franklin connected via Gossip/Coracle/Amethyst; Gemini bridged via webhook/gateway runner. |
