# GNUnet

GNU's modular P2P framework: DHT, anonymity (GAP), file sharing (FS), name system (GNS), and VPN.

## Features

| Feature | Value |
|---|---|
| Status | alive (2026; 0.29.0) |
| Model | overlay — DHT + GAP anonymity mesh |
| Search | keyword (KSK), namespaces (SKS), GNU Name System |
| DHT | R5N (randomized Kademlia variant) |
| Transport | TCP, UDP, HTTP(S), WLAN, Bluetooth |
| Encryption | ECDHE Curve25519, AES-256/Twofish, Ed25519 |
| Anonymity | strong — GAP with cover traffic, per-operation level |
| NAT traversal | NAT library, UDP hole punching, UPnP, ICMP |
| IPv6 | yes |
| Hashing | SHA-512 |
| Chunking / multi-source | yes — 1 KiB GBlocks, erasure coding, multi-peer |
| Source exchange | partial — DHT/namespace and GAP routing, no PEX |
| Queue / credits | GAP credit rating + ATS bandwidth allocation |
| Reference implementation | GNUnet (C, AGPL-3.0-or-later) |
| Rust support | old/unmaintained FFI crates (`gnunet`, `gnunet-sys`) |

## Notes

- Per-file anonymity level distinguishes FS from pure DHT stores.
- Small research network; no reliable peer count.
- Broad framework, not just file sharing.

## Client features

Reference client: GNUnet (FS, GNS, MESSENGER). Features vary by client.

| Feature | Support |
|---|---|
| Chat rooms | yes (MESSENGER rooms over CADET) |
| Private messages | yes (MESSENGER, receiver-hidden) |
| File lists / browse | no (FS search/download only) |
| Profiles / user info | partial (Ed25519 peer identity, GNS egos) |
| Comments & ratings | no |
| Friends / buddies | partial (GNS delegation and messenger contacts; no F2F graph) |
| Web UI / API / CLI | partial (REST API, limited web UI, full CLI) |
| Media player / preview | no (CONVERSATION provides voice) |
| Forums / boards | no |
| Hash links / collections | yes (gnunet://fs/... URIs, GNS names) |
| Bandwidth limits / scheduler | yes (ATS quotas, per-service config) |
| Resume / partial files | yes (FS download resume) |
| Other | GNS (RFC 9498), VPN, reclaimID, erasure-coded blocks |

## Sources

- <https://docs.gnunet.org/>
- <https://en.wikipedia.org/wiki/GNUnet>
- <https://crates.io/crates/gnunet>
