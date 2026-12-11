# I2P

General-purpose garlic-routed anonymizing overlay. File sharing rides on BitTorrent inside I2P
tunnels, not on a native content store.

## Features

| Feature | Value |
|---|---|
| Status | alive (2026; I2P 2.14.1, i2pd 2.61.0) |
| Model | overlay (self-contained anonymizing network) |
| Search | none network-wide; per-site indexes |
| DHT | netDb — Kademlia-style among floodfill routers |
| Transport | NTCP2 over TCP, SSU2 over UDP |
| Encryption | garlic routing, 3-hop tunnels, AES-256, X25519, EdDSA |
| Anonymity | strong (no clearnet exit) |
| NAT traversal | SSU2 introducers, UPnP/NAT-PMP |
| IPv6 | yes |
| Hashing | SHA-256 (identities); SHA-1 inside torrents |
| Chunking / multi-source | at the BitTorrent layer (I2PSnark) |
| Source exchange | yes (PEX in I2PSnark) |
| Queue / credits | BitTorrent choking/queueing |
| Reference implementation | Java I2P (GPLv2), i2pd (BSD-3-Clause) |
| Rust support | `i2pd-sys`, `tachyon-i2p` (FFI, no native router) |

## Notes

- Router-level anonymity; content discovery is a separate application problem.
- ~15k–20k routers visible to independent scans (project claims 40k+).
- A Feb 2026 Sybil/DoS incident dented stability.

## Sources

- <https://i2p.net/en/docs/overview/tech-intro/>
- <https://github.com/i2p/i2p.website>
- <https://crates.io/crates/tachyon-i2p>
