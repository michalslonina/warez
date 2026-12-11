# Kademlia (generic DHT)

Distributed key-value routing primitive based on XOR distance. Not a file-sharing network; it is
the routing layer under Mainline DHT, eMule Kad, the IPFS DHT, HyperDHT, and discv4/v5.

## Features

| Feature | Value |
|---|---|
| Status | alive (ubiquitous, active implementations) |
| Model | DHT / overlay |
| Search | XOR-distance iterative lookup; FIND_NODE / FIND_VALUE / STORE / PING |
| DHT | itself |
| Transport | UDP in the original design; implementation-dependent |
| Encryption | none in the protocol (added by implementations) |
| Anonymity | none (random/pseudonymous node IDs) |
| NAT traversal | none built in |
| IPv6 | implementation-dependent |
| Hashing | 160-bit node IDs in the original; configurable in newer variants |
| Chunking / multi-source | no — key/value or provider records |
| Source exchange | provider records (e.g. infohash → peers) |
| Queue / credits | no |
| Reference implementation | no official release (Maymounkov & Mazières, 2002) |
| Rust support | `kademlia`, `libp2p-kad`, `discv5` |

## Notes

- Every file-sharing DHT is a variant; a generic crate will not match eMule Kad on the wire.
- Suitable as an internal building block, not as a network to integrate directly.

## Client features

Reference client: generic implementations. Features vary by client.

| Feature | Support |
|---|---|
| Chat rooms | no |
| Private messages | no |
| File lists / browse | no (key/value or provider records only) |
| Profiles / user info | partial (node ID and contact at most) |
| Comments & ratings | no |
| Friends / buddies | partial (routing table and k-buckets; no friends) |
| Web UI / API / CLI | no (libraries; no standard console) |
| Media player / preview | no |
| Forums / boards | no |
| Hash links / collections | partial (keys are hashes in DHT uses) |
| Bandwidth limits / scheduler | no |
| Resume / partial files | no |
| Other | XOR iterative lookup, provider records, value expiry, Sybil considerations |

## Sources

- <https://en.wikipedia.org/wiki/Kademlia>
- <https://pdos.csail.mit.edu/~petar/papers/maymounkov-kademlia-lncs.pdf>
- <https://crates.io/crates/kademlia>
- <https://github.com/libp2p/go-libp2p-kad-dht>
