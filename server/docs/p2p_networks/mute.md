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

## Sources

- <https://fr.wikipedia.org/wiki/MUTE>
- <https://www.freshports.org/net-p2p/mute-net/>
- <https://dl.acm.org/doi/abs/10.1007/11888116_9>
