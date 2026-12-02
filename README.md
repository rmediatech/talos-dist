# ⚡ Talos (`talos-dist`) — Official Distribution & Verification Hub

> **Headless Zero-Inbound Outpost Sentinel & Yamux-Multiplexed Remote Tunnel Bridge**  
> *Zero cloud dependencies • Pure safe Rust • Musl static standalone binary • 100% Adversarial TDD Tested*

[![Release](https://img.shields.io/badge/Release-v0.3.0-brightgreen.svg)](https://github.com/rmediatech/talos-dist/releases/tag/v0.3.0)
[![Sovereign Lineage: 4E428019A109578B](https://img.shields.io/badge/lineage-4E428019A109578B-00e5ff.svg)](https://rmediatech.com)
[![Standard: SOVEREIGN-SIBLING-01](https://img.shields.io/badge/standard-SOVEREIGN--SIBLING--01-green.svg)](https://rmediatech.com)
[![Downloads](https://img.shields.io/badge/Downloads-rmediatech.com%2Fdownloads-blue.svg)](https://rmediatech.com/downloads)
[![Reality Crucible](https://img.shields.io/badge/Reality%20Crucible-Empirically%20Verified-brightgreen.svg)](#)
[![Platform](https://img.shields.io/badge/Platform-Linux%20(Musl%20Static)-blue.svg)](#)
[![Arch](https://img.shields.io/badge/Arch-x86__64%20%7C%20aarch64-blueviolet.svg)](#)
[![Provenance](https://img.shields.io/badge/Provenance-GPG%20Signed%20(SOVEREIGN--SIGN--01)-blueviolet.svg)](SOVEREIGN_RELEASE_KEY.asc)
[![Security Standard](https://img.shields.io/badge/security-AGY--RULE--SOVEREIGN-green.svg)](https://rmediatech.com)
[![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%2FApache--2.0-blue.svg)](LICENSE)

<p align="center">
  <img src="assets/talos_emblem.svg" alt="Talos Sovereign Mathematical Emblem" width="180" />
</p>

---

## 🏛️ Overview

**Talos** is an enterprise-grade, zero-cloud outpost sentinel and Yamux-multiplexed remote tunnel bridge written in safe Rust. Named after the mythical bronze automaton that guarded the shores of Crete, Talos enforces an absolute zero-inbound port boundary: it dials outward over encrypted TLS 1.3 / WebSocket channels from behind any NAT, CGNAT, or firewall.

### Core Capabilities
* **Zero Inbound Router Ports**: Operates behind strict NAT and firewalls with zero open listening ports, maintaining outbound-only TLS 1.3 / WebSocket multiplexed sessions.
* **Persistent Headless PTY Terminal**: Headless tmux-style ring buffer guarantees interactive shell commands survive mobile disconnects and network hops without termination.
* **Yamux Virtual Stream Flow-Control**: Features per-stream 256 KiB flow-control windows with backpressure management, preventing stream starvation or memory exhaustion.
* **De-Obfuscating 4-Tier Command Safety Gate**: Evaluates AST segments across chained shell operators (`;`, `|`, `&`, `\n`), scrubbing ANSI escapes and evasion wrappers to protect outposts from accidental destruction.
* **Punycode & Traversal-Hardened Routing**: Enforces strict RFC 1035 label validation, neutralizing Punycode `xn--` homographs and path-traversal injection attempts.
* **Single Standalone Static Binary**: Statically linked against Musl libc, self-contained, with $<15\text{MB}$ memory footprint.

---

## 📦 Binary Verification & Download

Verified standalone binaries are distributed directly through the **[RMediaTech Sovereign Binary Vault](https://rmediatech.com/downloads)**:

| Platform | Architecture | Checksum (SHA-256) | Vault Download |
| :--- | :--- | :--- | :--- |
| **Linux (Static Musl)** | `x86_64` | `c4786083ab743f00f4bb244571644eea03d7362c100d91d3d3ee7990eea7f9dd` | [Download (1.6 MB)](https://rmediatech.com/bin/talos) |

### 1-Click Stream Download & Installation
```bash
# 1-Click Stream Install
curl -sSL https://rmediatech.com/install/talos | sh

# Or Direct Binary Download
curl -sSL https://rmediatech.com/bin/talos -o talos
chmod +x talos
```

### Cryptographic Provenance Verification (`SOVEREIGN-SIGN-01`)
All releases are cryptographically sealed by `Rick Walker (Sovereign Release Signing Key) <rick@rmediatech.com>` (Key ID: `4E428019A109578B`):

```bash
# Import Public Key
curl -sSL https://rmediatech.com/SOVEREIGN_RELEASE_KEY.asc | gpg --import

# Verify Detached OpenPGP Signature
curl -sSL https://rmediatech.com/signatures/talos -o talos.asc
gpg --verify talos.asc talos
```

---

## 🚀 Quickstart

```bash
# Start zero-inbound outpost sentinel daemon
talos outpost start

# Connect to persistent headless PTY shell
talos session attach

# Check active tunnel bridge status
talos status --json
```

---

## 🏛️ Mythological Lineage: Talos (Τάλως) & The Bronze Automaton Sentinel

* **The Bronze Shore Sentinel**: In Hellenic myth, **Talos** was the gigantic bronze automaton forged by the divine smith Hephaestus to circle the island of Crete three times a day, hurling massive boulders at hostile ships and guarding the perimeter with unceasing vigil. He possessed a single vein of divine ichor sealed by a single bronze nail.
* **Sovereign Architectural Role**: In our software fleet, **`talos`** acts as the tireless zero-inbound outpost sentinel. Stationed on remote hardware, field outposts, or edge micro-servers behind hostile NATs, it maintains an unbreakable outbound-only encrypted bridge to the Citadel, multiplexing remote terminal PTYs, video descriptors, and hardware sensor telemetry.

---

## 🤝 Universal Sovereign Sibling Bloodline (`SOVEREIGN-SIBLING-01`)

Every compiled `talos` release binary embeds the immutable Sovereign Lineage Watermark (`4E428019A109578B`) and canary token preimage. When Talos bridges outposts to Citadel nodes (`vigil`, `optic`, `conduit`, `phylax`):

* **Mutual Peer Cryptographic Handshake**: Outpost connections execute a constant-time HMAC-SHA256 handshake ($\le 60$s anti-replay window) to verify mutual bloodline before opening multiplexed virtual streams.
* **Autonomous Fleet Governance**: Governed locally and across nodes via [`sovereign-sibling`](../sovereign-sibling) and the `sibling` CLI for instant node authorization, quarantine, or revocation.

---

## 🧪 The Tri-Dimensional Reality Crucible (`SOVEREIGN-REALITY-3D-01`)

> *"A crucible is where raw metal enters the white-hot furnace to burn away every single impurity until only pure, unbreakable gold remains."*

We permanently reject superficial mocks. `talos` is tempered across a **Tri-Dimensional Reality Crucible**:

1. **Dimension 1: The Golden Path & Frictionless Zero-Inbound Conformance**:
   - Outbound-only TLS 1.3 / WebSocket Yamux virtual stream multiplexing with 256 KiB flow-control windows.
   - Headless PTY sessions that survive Wi-Fi to cellular roaming handovers and packet loss without killing child processes.
2. **Dimension 2: The Adversarial Red Crucible (De-Obfuscation & Command Safety)**:
   - Evaluated against hostile chained shell commands, ANSI escape wrapper evasions, and Punycode homograph routing exploits.
   - Hostile execution injection attempts are strictly intercepted at the gateway AST parser.
3. **Dimension 3: Ambient Environmental Chaos & Network Physics**:
   - Resilient against abrupt WAN link severing, TCP half-open connection drops, dirty power cycles, and wall-clock drift.

```bash
# Verify cryptographic provenance canary via Aletheia
$ aletheia scan /path/to/talos

# Verify detached OpenPGP signature
$ gpg --verify talos.asc talos
```

---

## 🛡️ License & Provenance

Dual-licensed under MIT OR Apache-2.0. Cryptographically sealed by Rick Walker (`4E428019A109578B`).
