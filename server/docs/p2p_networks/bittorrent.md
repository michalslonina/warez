# BitTorrent

Tracker-based swarming protocol with optional DHT. v1 remains the compatibility baseline; v2 grows
mainly through hybrid torrents.

## Features

| Feature | Value |
|---|---|
| Status | alive (2026) |
| Model | tracker-based + Mainline DHT |
| Search | external index/tracker; magnet + DHT for trackerless |
| DHT | Mainline DHT (BEP 5) |
| Transport | TCP, uTP over UDP, WebRTC |
| Encryption | MSE/PE optional; no encryption by default |
| Anonymity | none (peer IPs visible) |
| NAT traversal | manual, UPnP, NAT-PMP/PCP, BEP 55 hole punching |
| IPv6 | partial (BEP 7 trackers, BEP 32 separate DHT) |
| Hashing | v1 SHA-1 pieces; v2 SHA-256 Merkle trees |
| Chunking / multi-source | yes — rarest-first, endgame, multi-peer |
| Source exchange | yes — tracker, PEX, DHT |
| Queue / credits | yes — tit-for-tat choking |
| Reference implementation | libtorrent (BSD-3-Clause) |
| Rust support | `librqbit` (v1 engine), `mainline` DHT, `librqbit-utp` |

## Protocol modules

| Module | Purpose | Rust status |
|---|---|---|
| v1 (BEP 3) | SHA-1 pieces, the compatibility baseline | mature (`librqbit`) |
| v2 (BEP 52) | SHA-256 per-file Merkle trees, piece layers | immature |
| Mainline DHT (BEP 5) | trackerless peer discovery | mature (`mainline`) |
| Magnet / BEP 9 | fetch info dict from peers | mature |
| uTP (BEP 29) | LEDBAT congestion control over UDP | `librqbit-utp` |
| PEX (BEP 11) | peer gossip over existing connections | yes |
| LPD (BEP 14) | LAN multicast discovery | yes |
| WebTorrent | WebRTC transport | partial |

## Notes

- BEP 3/9/11/14/29 are frozen since 2017 but actively implemented.
- v2-only torrents are rare; hybrid v1+v2 is the transition path.
- MSE/PE is de facto, not a BEP; it is obfuscation, not content encryption.

## Sources

- <https://bittorrent.org/beps/bep_0003.html>
- <https://bittorrent.org/beps/bep_0052.html>
- <https://www.libtorrent.org/features-ref.html>
- <https://github.com/ikatson/rqbit>
