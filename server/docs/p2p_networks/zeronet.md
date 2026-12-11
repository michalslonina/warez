# ZeroNet

Decentralized web of signed sites distributed over BitTorrent-style swarms and trackers.

## Features

| Feature | Value |
|---|---|
| Status | dormant (original repo last commit 2020; forks sporadic) |
| Model | hybrid — tracker-assisted swarms, no central site server |
| Search | local/per-site only; no network-wide index |
| DHT | none (tracker-dependent by design) |
| Transport | raw TCP (msgpack peer protocol, 15441); optional Tor |
| Encryption | none on transport; ECDSA content signatures |
| Anonymity | none by default (Tor optional) |
| NAT traversal | UPnP; no hole punching |
| IPv6 | yes |
| Hashing | SHA-512; site address RIPEMD-160(SHA-256(pubkey)) |
| Chunking / multi-source | yes — 1 MB Bigfile pieces, multi-source |
| Source exchange | yes (PEX + trackers) |
| Queue / credits | no |
| Reference implementation | ZeroNet (Python, GPL-2.0) |
| Rust support | `zeronet-rs` (not on crates.io), `zeronet_tracker` crate |

## Notes

- Tracker dependence is the structural weak point.
- Signed sites, not an anonymity network.
- ~1–2 dozen active English-speaking users (2024 estimate).

## Client features

Reference client: ZeroNet / forks. Features vary by client.

| Feature | Support |
|---|---|
| Chat rooms | no (ZeroMe/ZeroTalk zites) |
| Private messages | yes (ZeroMail zite, ECIES + AES-256) |
| File lists / browse | yes (zite file tree, ZeroUP file hosting) |
| Profiles / user info | partial (site owner keys, ZeroID, ZeroMe profiles) |
| Comments & ratings | yes (zite-level: ZeroTalk/ZeroMe comments and upvotes) |
| Friends / buddies | no core (ZeroMe follows) |
| Web UI / API / CLI | yes (local UI :43110, JSON API, CLI) |
| Media player / preview | partial (browser HTML5; ZeroPlay zite) |
| Forums / boards | yes (ZeroTalk, ZeroBoard zites) |
| Hash links / collections | yes (zite addresses, zero:// links, Bigfile Merkle root) |
| Bandwidth limits / scheduler | no core |
| Resume / partial files | yes (Bigfile piecefield, partial files) |
| Other | ZeroHello/ZeroBlog/ZeroWiki/ZeroName, Tor toggle, plugin API |

## Sources

- <https://github.com/HelloZeroNet/ZeroNet>
- <https://zeronet.io/docs/help_zeronet/network_protocol/>
- <https://github.com/ZeroNetX/zeronet-rs>
