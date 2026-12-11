# eD2k (eDonkey2000)

Server-based file-sharing network. The original client died in 2006; the network survives on
eMule/aMule and a small Rust server revival.

## Features

| Feature | Value |
|---|---|
| Status | alive (2026: ~136k users, ~34 servers) |
| Model | centralized servers, hybrid with Kad in practice |
| Search | server filename keyword search; hash lookup |
| DHT | none natively; Kad runs alongside |
| Transport | TCP (client-server, client-client); UDP (server search, Kad) |
| Encryption | RC4 obfuscation with MD5-derived keys; AICH integrity |
| Anonymity | none (IP visible; user hash is pseudonymous) |
| NAT traversal | manual forward, UPnP, NAT-PMP/PCP, Low ID, hole punching |
| IPv6 | partial (newer eMule Qt/aMule only) |
| Hashing | MD4 root over 128-bit chunk hashes; AICH SHA-1 tree |
| Chunking / multi-source | yes — 9,728,000-byte chunks, swarming |
| Source exchange | yes (eMule source exchange) |
| Queue / credits | yes — per-client credits in `clients.met`, 1–10 modifier |
| Reference implementation | eMule (GPLv2), aMule (GPLv2) |
| Rust support | `ed2k-rs` (hash), `ed2k` crate, `ed2k-server` (index server), Ember client |

## Notes

- Client identity is a user hash, but IPs are exposed to servers and peers.
- Credits reward upload history; fresh clients start in long queues.
- AICH is integrity only, not encryption.

## Sources

- <https://en.wikipedia.org/wiki/EDonkey_network>
- <https://telemacore.github.io/ed2k-server-list/>
- <https://github.com/andrey23127/ed2k-server>
- <https://github.com/runfalk/ed2k-rs>
