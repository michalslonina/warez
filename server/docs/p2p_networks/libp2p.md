# libp2p

Modular P2P networking stack, not a file-sharing network. Provides transports, encryption, stream
multiplexing, peer identity, and optional discovery/routing modules.

## Features

| Feature | Value |
|---|---|
| Status | alive (2026; rust-libp2p v0.56) |
| Model | overlay / building block |
| Search | none built in; Kademlia module provides discovery |
| DHT | libp2p Kademlia (optional) |
| Transport | TCP, QUIC, WebSocket, WebRTC, WebTransport |
| Encryption | Noise or TLS 1.3 |
| Anonymity | none (pseudonymous PeerIDs) |
| NAT traversal | DCUtR, AutoNAT, Circuit Relay v2, UPnP |
| IPv6 | yes |
| Hashing | multihash (configurable); PeerID from public key |
| Chunking / multi-source | no — applications build this |
| Source exchange | no built in; Kademlia provider records available |
| Queue / credits | no — stream muxers provide flow control |
| Reference implementation | go-libp2p (MIT); rust-libp2p (MIT) |
| Rust support | first class: `libp2p`, `libp2p-kad`, `libp2p-quic`, `libp2p-noise`, `libp2p-relay`, `libp2p-dcutr` |

## Notes

- Used by IPFS, Filecoin, Ethereum consensus gossip, Polkadot, Celestia.
- A reasonable substrate only if several future networks need the same stack.
- Adds a large dependency tree; protocol-specific stacks may be leaner.

## Client features

Reference client: rust-libp2p. Features vary by client.

| Feature | Support |
|---|---|
| Chat rooms | no core (gossipsub/floodsub are app-layer) |
| Private messages | no core (request-response and streams) |
| File lists / browse | no |
| Profiles / user info | partial (identify: PeerID, multiaddrs, protocols) |
| Comments & ratings | no |
| Friends / buddies | partial (peerstore, Kademlia, mDNS, rendezvous) |
| Web UI / API / CLI | no (library and examples; p2pd unverified) |
| Media player / preview | no |
| Forums / boards | no |
| Hash links / collections | no (multihash/CID via app layer) |
| Bandwidth limits / scheduler | partial (connection limits and metrics; no shaping) |
| Resume / partial files | no |
| Other | identify, ping, relay, DCUtR, AutoNAT, gossipsub, request-response, WebRTC |

## Sources

- <https://libp2p.io/>
- <https://github.com/libp2p/rust-libp2p>
- <https://github.com/libp2p/go-libp2p/releases>
