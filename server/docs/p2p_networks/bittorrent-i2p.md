# BitTorrent over I2P (I2PSnark)

BitTorrent running entirely inside the I2P overlay, with I2P trackers and netDB.

## Features

| Feature | Value |
|---|---|
| Status | alive (2026; I2P 2.14.x) |
| Model | overlay (I2P), tracker-based + netDB |
| Search | I2P eepsites, I2P trackers, netDB, magnets |
| DHT | I2P netDB (Kademlia-like), not Mainline |
| Transport | I2P tunnels (NTCP2 TCP, SSU2 UDP) |
| Encryption | I2P native (garlic routing) |
| Anonymity | overlay (I2P) |
| NAT traversal | none needed (no inbound ports) |
| IPv6 | partial (I2P transports support it) |
| Hashing | SHA-1 (v1); v2 groundwork in 2.14 |
| Chunking / multi-source | yes — pieces up to 64 MiB |
| Source exchange | I2P trackers, PEX, DHT |
| Queue / credits | yes — tit-for-tat |
| Reference implementation | I2PSnark (Java, GPL-2+) |
| Rust support | none for a compatible client |

## Notes

- Peers, trackers, and data never leave I2P.
- Cross-seeding with clearnet is manual, via dual-network clients.
- No Rust client exists; the I2P router itself has Rust implementations.

## Client features

Reference client: I2PSnark. Features vary by client.

| Feature | Support |
|---|---|
| Chat rooms | no |
| Private messages | no (I2P messengers are separate apps) |
| File lists / browse | partial (file priorities and completed files; no peer browse) |
| Profiles / user info | no (configurable comment author name only) |
| Comments & ratings | yes (per-torrent comments and community ratings) |
| Friends / buddies | no |
| Web UI / API / CLI | yes (router console web UI, limited add-torrent API) |
| Media player / preview | yes (HTML5 player, audio playlist, image lightbox) |
| Forums / boards | no (separate eepsite forums) |
| Hash links / collections | yes (magnets, trackers, .torrent URLs) |
| Bandwidth limits / scheduler | yes (per-torrent and global limits; no scheduler) |
| Resume / partial files | yes (partial files and recheck) |
| Other | built-in open tracker, I2P netDB, UDP trackers |

## Sources

- <https://www.i2p.net/en/blog/2026/10/20/i2p_2.14.0_release/>
- <https://github.com/i2p/i2p.i2p>
- <https://i2p.net/en/docs/development/licenses/>
