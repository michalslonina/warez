# Dat / Hypercore (Hyperdrive)

Append-only signed Merkle logs replicated over a topic-based DHT. The original Dat brand is legacy;
the live stack is Holepunch's Hypercore/Hyperswarm/Hyperdrive.

## Features

| Feature | Value |
|---|---|
| Status | alive (2026, Hypercore 10 LTS) |
| Model | DHT (topic-based peer discovery) |
| Search | discovery-key addressing; no global index |
| DHT | HyperDHT (Kademlia-based) |
| Transport | UDP (DHT and hole-punched Noise streams) |
| Encryption | Noise (XX/25519/XChaChaPoly/BLAKE2b); Ed25519-signed entries |
| Anonymity | none (pseudonymous Noise keys) |
| NAT traversal | UDP hole punching; relay fallback |
| IPv6 | yes (per build: unverified) |
| Hashing | BLAKE2b Merkle tree; Ed25519 signatures |
| Chunking / multi-source | yes — sparse replication across peers |
| Source exchange | DHT announce on discovery key; have/bitfield exchange |
| Queue / credits | request queue / flow control |
| Reference implementation | hypercore/hyperdrive (JS, MIT) |
| Rust support | `hypercore` 0.16, `hypercore-protocol-rs`, `hyperswarm-rs` |

## Notes

- Hyperdrive = Hyperbee index + Hyperblobs content over Hypercore logs.
- Strong mobile NAT traversal; Bluetooth discovery via the Pear stack.
- No content search — you must already know the public key.

## Client features

Reference client: Hyperdrive / Pear. Features vary by client.

| Feature | Support |
|---|---|
| Chat rooms | no core (Keet app supplies DMs, groups, channels, calls) |
| Private messages | no core (Keet) |
| File lists / browse | yes (readdir/list/entry, versioned filesystem) |
| Profiles / user info | partial (key/invite identity; Keet nickname/avatar) |
| Comments & ratings | no |
| Friends / buddies | partial (Hyperswarm topics; Keet contacts) |
| Web UI / API / CLI | partial (JS API + Pear CLI; no standard web UI/RPC) |
| Media player / preview | no core (app-layer playback) |
| Forums / boards | no |
| Hash links / collections | partial (hyper://<key>/path, 32-byte keys) |
| Bandwidth limits / scheduler | no core |
| Resume / partial files | yes (sparse/on-demand, downloadRange) |
| Other | versioned snapshots, diff/mirror, real-time watch, Hyperbee/Hyperblobs, Autobase |

## Sources

- <https://github.com/holepunchto/hypercore>
- <https://github.com/holepunchto/hyperdrive>
- <https://docs.pears.com/building-blocks/hyperswarm>
- <https://github.com/datrs/hypercore-protocol-rs>
