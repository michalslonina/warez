# Mainline DHT (BEP 5)

Kademlia-style UDP DHT used for trackerless BitTorrent peer discovery. One of the largest deployed
DHTs.

## Features

| Feature | Value |
|---|---|
| Status | alive (2026) |
| Model | DHT (Kademlia-based) |
| Search | `get_peers` by infohash; trackerless torrents and magnets |
| DHT | Mainline DHT (BEP 5); extensions BEP 32/42/43/44/51 |
| Transport | UDP (default 6881) |
| Encryption | none (KRPC plaintext) |
| Anonymity | none (pseudonymous 160-bit node IDs) |
| NAT traversal | manual/UPnP; BEP 55 hole punching is separate |
| IPv6 | partial — BEP 32 runs a separate IPv6 DHT |
| Hashing | 20-byte keys: SHA-1 infohash; truncated SHA-256 for v2 |
| Chunking / multi-source | no — discovery only; BEP 44 stores small data |
| Source exchange | yes (`get_peers` / `announce_peer`) |
| Queue / credits | no |
| Reference implementation | libtorrent (BSD-3-Clause); anacrolix/torrent (MPL-2.0) |
| Rust support | `mainline` (active), `librqbit` built-in DHT, `magpie-bt-dht` |

## Notes

- Dual-stack nodes keep two independent routing tables (BEP 32).
- KRPC is plaintext; anyone on-path can observe lookups.
- Node counts cited for 2026 (~10M) are unverified.

## Client features

Reference client: no user-facing client. Features vary by client.

| Feature | Support |
|---|---|
| Chat rooms | no |
| Private messages | no |
| File lists / browse | n/a (no content; host client UI) |
| Profiles / user info | no |
| Comments & ratings | no |
| Friends / buddies | no |
| Web UI / API / CLI | n/a (host client provides it) |
| Media player / preview | n/a |
| Forums / boards | no |
| Hash links / collections | yes (resolves magnets by infohash) |
| Bandwidth limits / scheduler | n/a (host client) |
| Resume / partial files | n/a (node state is ephemeral) |
| Other | bootstrap nodes, BEP 44 storage; library only |

## Sources

- <https://bittorrent.org/beps/bep_0005.html>
- <https://bittorrent.org/beps/bep_0032.html>
- <https://en.wikipedia.org/wiki/Mainline_DHT>
- <https://github.com/pubky/mainline>
