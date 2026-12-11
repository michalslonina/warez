# Perfect Dark

Japanese anonymous "Unity" network built from a distributed keyword table, DHT, and encrypted
distributed storage. Closed source, but still maintained.

## Features

| Feature | Value |
|---|---|
| Status | alive (2026; v1.29, Oct 2024) |
| Model | DHT/overlay (Unity: DKT + DHT + distributed store) |
| Search | DKT tree search with boolean operators; hash retrieval |
| DHT | proprietary Unity DHT |
| Transport | TCP + UDP (53/5353, 64256 connectivity) |
| Encryption | RSA-2048 + AES-128 per block; ECDSA-160 signatures |
| Anonymity | overlay/mixnet with probabilistic forwarding |
| NAT traversal | unknown; relay/mixnet rather than hole punching |
| IPv6 | unknown |
| Hashing | per-block hash, algorithm undocumented |
| Chunking / multi-source | yes — encrypted parts from distributed store |
| Source exchange | yes — DHT block/hash lookup |
| Queue / credits | participation minimums, not tit-for-tat |
| Reference implementation | Perfect Dark (closed source, Windows) |
| Rust support | none |

## Notes

- Requires NTFS and ≥40 GB shared; Windows-only.
- ~30k nodes in 2018, declining since 2015.
- Protocol is undocumented; reimplementation is not realistic.

## Client features

Reference client: Perfect Dark. Features vary by client.

| Feature | Support |
|---|---|
| Chat rooms | no (scrolling 'flow' text only) |
| Private messages | no (requested, never implemented) |
| File lists / browse | no (search/hash only) |
| Profiles / user info | partial (anonymous sign IDs) |
| Comments & ratings | no |
| Friends / buddies | no |
| Web UI / API / CLI | no (Windows GUI only) |
| Media player / preview | no |
| Forums / boards | yes (distributed anonymous boards) |
| Hash links / collections | yes (add/copy hash to download) |
| Bandwidth limits / scheduler | partial (rate limits tied to participation; no scheduler) |
| Resume / partial files | yes (distributed encrypted blocks) |
| Other | 40 GB minimum share, NTFS, self-update, ECDSA-signed boards/files |

## Sources

- <https://en.wikipedia.org/wiki/Perfect_Dark_(P2P)>
- <https://ja.wikipedia.org/wiki/Perfect_Dark>
