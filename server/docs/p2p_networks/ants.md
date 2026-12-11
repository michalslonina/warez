# ANts P2P

Java anonymous P2P with ant-colony/pheromone routing and cascaded connections. Dead.

## Features

| Feature | Value |
|---|---|
| Status | dead (last release 2008) |
| Model | overlay — anonymous multipath routing |
| Search | hash, string, structured queries; full-text index |
| DHT | none (pheromone-weighted tables) |
| Transport | TCP (4567/4568, sometimes 443) |
| Encryption | AES-128 + DH-512, point-to-point and end-to-end |
| Anonymity | overlay — cascaded connections, pseudonyms |
| NAT traversal | yes — outbound from any port; forward 443 if NAT |
| IPv6 | no/unknown |
| Hashing | undocumented (SHA-1 likely, unverified) |
| Chunking / multi-source | yes — partial, multipath, multi-source |
| Source exchange | yes — automatic source search |
| Queue / credits | unknown |
| Reference implementation | ANts P2P (Java, GPL) |
| Rust support | none |

## Notes

- Supports eDonkey links and internal anonymous web servers.
- Criticized for possible Sybil/MITM weaknesses.
- No development since 2008.

## Client features

Reference client: ANts P2P. Features vary by client.

| Feature | Support |
|---|---|
| Chat rooms | partial (IRC-based, explicitly non-anonymous) |
| Private messages | partial (via IRC) |
| File lists / browse | no (full-text/path search and anonymous web servers) |
| Profiles / user info | partial (pseudonyms/public keys only) |
| Comments & ratings | no |
| Friends / buddies | no |
| Web UI / API / CLI | partial (local HTTP proxy for internal sites, Java GUI) |
| Media player / preview | no |
| Forums / boards | partial (can host anonymous web pages) |
| Hash links / collections | partial (hash queries, eDonkey links) |
| Bandwidth limits / scheduler | unknown |
| Resume / partial files | yes (partial/multipath resume) |
| Other | anonymous web hosting, multipath routing, auto source search |

## Sources

- <https://fr.wikipedia.org/wiki/ANts_P2P>
- <https://dl.acm.org/doi/abs/10.1007/11596042_77>
