# MUTE

Jason Rohrer's anonymous P2P network using ant-colony routing and pseudo-identities. Dead.

## Features

| Feature | Value |
|---|---|
| Status | dead (last release 2009) |
| Model | overlay — ant-colony routing |
| Search | filename or SHA-1, routed hop-by-hop |
| DHT | none (probabilistic ant routing) |
| Transport | TCP + UDP (port 4900) |
| Encryption | link-by-link AES + DH/RSA; relays can decrypt |
| Anonymity | overlay — only neighbors know an IP |
| NAT traversal | none automatic |
| IPv6 | no/unknown |
| Hashing | SHA-1 |
| Chunking / multi-source | partial — resume only, no simultaneous sources |
| Source exchange | no |
| Queue / credits | no queue; all transfers at once |
| Reference implementation | MUTE (C++, GPL) |
| Rust support | none (Go port exists) |

## Notes

- Trades speed for anonymity; transfers are slow by design.
- Formal analysis found a pseudo-identity attack.
- Not maintained since 2009.

## Client features

Reference client: MUTE. Features vary by client.

| Feature | Support |
|---|---|
| Chat rooms | partial (rudimentary serverless chat) |
| Private messages | no |
| File lists / browse | no (search only) |
| Profiles / user info | partial (pseudo-IDs only) |
| Comments & ratings | no |
| Friends / buddies | no |
| Web UI / API / CLI | no (GUI; Kommute/MFC variants) |
| Media player / preview | no |
| Forums / boards | no |
| Hash links / collections | partial (search by SHA-1/'Grab Hash'; no URI) |
| Bandwidth limits / scheduler | no |
| Resume / partial files | no (patch only proposed) |
| Other | ant routing, no download queue, all transfers at once |

## Sources

- <https://fr.wikipedia.org/wiki/MUTE>
- <https://www.freshports.org/net-p2p/mute-net/>
- <https://dl.acm.org/doi/abs/10.1007/11888116_9>
