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

## Sources

- <https://fr.wikipedia.org/wiki/ANts_P2P>
- <https://dl.acm.org/doi/abs/10.1007/11596042_77>
