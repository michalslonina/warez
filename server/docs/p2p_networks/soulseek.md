# Soulseek

Central-server file-sharing network, dominant for music and deep catalogues. The server handles
login, discovery, and search brokering; transfers are peer-to-peer.

## Features

| Feature | Value |
|---|---|
| Status | alive (2026) |
| Model | centralized server + P2P transfers |
| Search | server-side keyword search (rooms, wishlists) |
| DHT | none |
| Transport | TCP (server 2242, peer 2234) |
| Encryption | 4-byte XOR obfuscation only |
| Anonymity | pseudonymous (IP visible to peers) |
| NAT traversal | manual port forward, UPnP/NAT-PMP, brokered indirect |
| IPv6 | no (32-bit IPv4 addresses) |
| Hashing | none at protocol level; identity = user + path + size |
| Chunking / multi-source | no — single source, byte-offset resume |
| Source exchange | no |
| Queue / credits | per-user queue and slots; no ratio economy |
| Reference implementation | SoulseekQt (proprietary), Nicotine+ (GPLv3) |
| Rust support | `soulseek-client`, `soulseek-rs-lib`, `soulseek-rs` |

## Notes

- Central server is a single point of failure; there is no DHT fallback.
- Clients also implement the historical distributed search tree.
- Small files, strong sharing etiquette, per-user upload queues.

## Sources

- <https://nicotine-plus.org/doc/SLSKPROTOCOL.html>
- <https://github.com/nicotine-plus/nicotine-plus/blob/master/doc/SLSKPROTOCOL.md>
- <https://github.com/reseek-rs/soulseek-client>
- <https://crates.io/crates/soulseek-rs-lib>
