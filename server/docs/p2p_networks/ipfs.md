# IPFS / Bitswap

Content-addressed block exchange on top of libp2p. Bitswap is the transfer layer; the network is
the libp2p Amino DHT plus gateways and pinning services.

## Features

| Feature | Value |
|---|---|
| Status | alive (2026) |
| Model | DHT + centralized gateways/pinning |
| Search | content addressing (CID), DHT provider records |
| DHT | libp2p Kademlia (Amino DHT) |
| Transport | TCP, QUIC, WebTransport, WebRTC, WebSocket |
| Encryption | Noise or TLS 1.3 |
| Anonymity | none (pseudonymous PeerIDs) |
| NAT traversal | DCUtR hole punching, AutoNAT, Circuit Relay v2, UPnP |
| IPv6 | yes |
| Hashing | multihash (sha2-256 default) |
| Chunking / multi-source | yes — UnixFS, 256 KiB default; parallel multi-peer |
| Source exchange | DHT provider records + Bitswap wantlists |
| Queue / credits | wantlist priorities; no payment scheme |
| Reference implementation | Kubo (Go, Apache-2.0/MIT) |
| Rust support | `rust-ipfs` archived 2024; community fork; no first-class node |

## Notes

- No keyword search: you need a CID, which must come from an external index.
- Kubo's maintenance status changed in late 2026 — verify before depending on it.
- `iroh`/`iroh-blobs` is a separate BLAKE3-based stack, not IPFS-compatible.

## Client features

Reference client: Kubo / Helia. Features vary by client.

| Feature | Support |
|---|---|
| Chat rooms | no (pubsub primitives are app-layer) |
| Private messages | no |
| File lists / browse | yes (ipfs ls/get, MFS, gateway directories) |
| Profiles / user info | partial (ipfs id: PeerID, addresses, protocols) |
| Comments & ratings | no |
| Friends / buddies | partial (swarm peers and peerstore; no friends) |
| Web UI / API / CLI | yes (CLI, RPC API, WebUI) |
| Media player / preview | partial (browser/gateway renders; no built-in player) |
| Forums / boards | no |
| Hash links / collections | yes (CIDs, /ipfs/<cid>, IPNS) |
| Bandwidth limits / scheduler | partial (stats bw, resource manager; no scheduler) |
| Resume / partial files | yes (block-level retention) |
| Other | pinning, MFS, IPNS, CAR import/export, UnixFS/DAG, gateways |

## Sources

- <https://docs.ipfs.tech/concepts/bitswap/>
- <https://specs.ipfs.tech/bitswap-protocol/>
- <https://github.com/ipfs/kubo/blob/master/docs/changelogs/v0.43.md>
- <https://lib.rs/crates/rust-ipfs>
