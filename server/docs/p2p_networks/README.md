# P2P networks

Inventory of every protocol in the rustmule roadmap, researched December 2026. One document per
network; this page aggregates protocol features and client-level features separately.

## Aggregated features

| Network | Status | Model | Search | DHT | Transport | Encryption | Anonymity | NAT | IPv6 | Hashing | Multi-src | Credits | Rust |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| [eD2k](ed2k.md) | alive | server | central | — | TCP/UDP | obf | none | manual/UPnP/hole | partial | MD4/AICH | yes | yes | partial |
| [Kad](kad.md) | alive | DHT | keyword | Kad | UDP | obf | none | UPnP/hole | partial | MD4 | yes | yes | partial |
| [Overnet](overnet.md) | dead | DHT | keyword | Overnet | UDP/TCP | none | none | limited | no | MD4 | yes | — | none |
| [iMule](imule.md) | dormant | overlay | keyword | Kad/I2P | I2P | onion | overlay | n/a | n/a | MD4 | yes | yes | none |
| [BitTorrent](bittorrent.md) | alive | tracker/DHT | index/magnet | Mainline | TCP/uTP | obf opt | none | manual/UPnP/hole | partial | SHA-1/256 | yes | yes | yes |
| [Mainline DHT](mainline-dht.md) | alive | DHT | infohash | Mainline | UDP | none | none | manual/UPnP | partial | SHA-1/256 | no | no | yes |
| [WebTorrent](webtorrent.md) | alive | WebRTC/tracker | tracker/magnet | Node only | WebRTC | DTLS | none | ICE/STUN/TURN | partial | SHA-1 | yes | yes | partial |
| [BitTorrent over I2P](bittorrent-i2p.md) | alive | overlay | I2P trackers | I2P netDB | I2P | onion | overlay | n/a | partial | SHA-1 | yes | yes | none |
| [Soulseek](soulseek.md) | alive | server | central | — | TCP | obf | pseudo | manual/UPnP | no | none | no | queue | yes |
| [Direct Connect](direct-connect.md) | alive | hybrid hubs | hub | — | TCP/UDP | TLS opt | pseudo | active/passive | partial | TTH | yes | queue | none |
| [Gnutella](gnutella.md) | dormant | overlay | flood | optional | TCP/UDP | none/TLS | none | manual/UPnP/push | partial | SHA-1/TTH | yes | queue | partial |
| [Gnutella2](gnutella2.md) | dormant | hybrid | hub | — | TCP/UDP | none | none | manual/push | no | SHA-1/TTH | yes | queue | none |
| [FastTrack](fasttrack.md) | dead | hybrid | supernode | — | TCP/UDP | none | none | manual/push | no | UUHash | yes | spoofable | none |
| [Ares](ares.md) | dormant | hybrid/DHT | flood | Ares | TCP/UDP | none | none | hole | no | SHA-1 | yes | queue | none |
| [OpenFT](openft.md) | dead | hybrid | share index | — | TCP | none | none | relay | no | MD5 | yes | queue | none |
| [MANOLITO](manolito.md) | dead | overlay | flood | — | UDP/TCP | none | none | unknown | no | proprietary | unknown | unknown | none |
| [WinMX](winmx.md) | dormant | overlay | propagated | — | TCP/UDP | proprietary | none | relay | no | proprietary | yes | yes | none |
| [Perfect Dark](perfect-dark.md) | alive | DHT overlay | DKT | Unity | TCP/UDP | RSA/AES | overlay | relay | unknown | unknown | yes | quota | none |
| [Filetopia](filetopia.md) | dormant | hybrid | room | — | TCP/UDP | ECC/AES | none | none | no | SHA-1/undoc | unknown | yes | none |
| [ANts](ants.md) | dead | overlay | hash/text | — | TCP | AES/DH | overlay | hole | no | unknown | yes | unknown | none |
| [MUTE](mute.md) | dead | overlay | hash/name | — | TCP/UDP | link enc | overlay | none | no | SHA-1 | partial | no | none |
| [WASTE](waste.md) | dead | F2F | browse | — | TCP | RSA/Blowfish | darknet | none | no | SHA-1/MD5 | no | no | none |
| [Napster](napster.md) | dead | server | central | — | TCP | none | none | partial | no | MD5 | no | no | none |
| [I2P](i2p.md) | alive | overlay | per-site | netDB | TCP/UDP | onion | strong | introducers/UPnP | yes | SHA-256 | BT layer | BT layer | partial |
| [Hyphanet](hyphanet.md) | alive | hybrid | keys/index | location | UDP | per-block | strong/weak | hole | yes | SHA-256 | chunking | no | none |
| [GNUnet](gnunet.md) | alive | overlay | keyword/GNS | R5N | TCP/UDP | ECDHE/AES | strong | NAT lib/hole | yes | SHA-512 | yes | yes | partial |
| [ZeroNet](zeronet.md) | dormant | tracker swarms | per-site | — | TCP | none | none/Tor | UPnP | yes | SHA-512 | yes | no | partial |
| [RetroShare](retroshare.md) | alive | F2F | FOAF | optional | TCP/UDP | TLS/PGP | pseudo | UDP/DHT | partial | SHA-1 | yes | no | none |
| [Tribler](tribler.md) | alive | hybrid | IPv8 keyword | IPv8/Mainline | TCP/UDP | onion/MSE | optional onion | UPnP/hole | partial | SHA-1/256 | yes | tokens | none |
| [IPFS](ipfs.md) | alive | DHT/gateways | CID | Amino | TCP/QUIC | Noise/TLS | none | DCUtR/relay | yes | multihash | yes | wantlist | partial |
| [Dat/Hypercore](dat-hypercore.md) | alive | DHT | discovery key | HyperDHT | UDP | Noise | none | hole/relay | yes | BLAKE2b | yes | queue | yes |
| [FileTP](filetp-http-ftp.md) | dormant | server | none | — | TCP | TLS | none | none | partial | none | yes (Range) | queue | none |
| [Usenet](usenet.md) | alive | federated | server index | — | TCP | TLS | pseudo | none | partial | none | yes (yEnc) | no | yes |
| [libp2p](libp2p.md) | alive | overlay stack | none | optional | TCP/QUIC | Noise/TLS | none | DCUtR/relay | yes | multihash | no | no | yes |
| [Kademlia](kademlia.md) | alive | DHT primitive | XOR | itself | UDP | none | none | none | impl | 160-bit | no | no | yes |

### Legend

- **Status**: alive — active in 2026; dormant — connectable or sporadically maintained; dead — discontinued.
- **Model**: server, DHT, hybrid, overlay, F2F (friend-to-friend), tracker.
- **Search**: central, DHT, flood, hub, index, per-site, CID (content-addressed), none.
- **Encryption**: none, obf (obfuscation only), TLS, onion, proprietary, per-block/link encryption.
- **Anonymity**: none, pseudo, overlay, strong; combinations mean mode-dependent.
- **NAT**: manual port forwarding, UPnP/NAT-PMP, hole punching, relay, n/a.
- **IPv6**: yes, partial, no, n/a (overlay), impl (implementation-dependent).
- **Rust**: yes — usable library or client; partial — WIP, FFI, or incomplete; none.

## Client features

Client-level features in reference clients. Values: `Y` yes, `P` partial, `N` no, `—` not applicable, `?` unverified.

| Network | Chat rooms | PM | File lists | Profiles | Comments | Friends | Web UI/API | Preview | Boards | Links | BW sched | Resume | Other |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| [eD2k](ed2k.md) | Y | Y | Y | P | Y | Y | Y | Y | N | Y | Y | Y | AICH repair, SecIdent, PowerShare, IP filter, UPnP |
| [Kad](kad.md) | P | Y | Y | P | Y | Y | Y | Y | N | Y | Y | Y | Kad keyword and source lookup, nodes.dat bootstrap, KadGlobe telemetry |
| [Overnet](overnet.md) | P | P | Y | P | P | Y | Y | N | N | Y | P | Y | multi-network daemon, DHT source lookup; network dead |
| [iMule](imule.md) | P | Y | Y | P | Y | Y | P | Y | N | Y | Y | Y | Kad only over I2P SAM; no public eD2k interop |
| [BitTorrent](bittorrent.md) | N | N | P | N | N | N | Y | P | N | Y | Y | Y | RSS, categories/labels, search plugins, torrent creator, sequential |
| [Mainline DHT](mainline-dht.md) | N | N | — | N | N | N | — | — | N | Y | — | — | bootstrap nodes, BEP 44 storage; library only |
| [WebTorrent](webtorrent.md) | N | N | P | N | N | N | P | Y | N | Y | Y | P | sequential strategy, Chromecast/AirPlay/DLNA casting |
| [BitTorrent over I2P](bittorrent-i2p.md) | N | N | P | N | Y | N | Y | Y | N | Y | Y | Y | built-in open tracker, I2P netDB, UDP trackers |
| [Soulseek](soulseek.md) | Y | Y | Y | Y | N | Y | Y | N | N | N | Y | Y | wishlist auto-rerun, paid privileges, similar-interest discovery |
| [Direct Connect](direct-connect.md) | Y | Y | Y | Y | N | Y | Y | N | N | Y | Y | Y | hub rules (min share, slots, ratio), redirects, TTH identity |
| [Gnutella](gnutella.md) | P | P | Y | N | P | P | P | P | N | Y | Y | Y | QRP, host cache, push proxies, PARQ, optional DHT, TLS/IPv6 |
| [Gnutella2](gnutella2.md) | P | Y | Y | P | Y | N | N | Y | N | Y | Y | Y | multi-network client, album-art metadata, library manager, IRC |
| [FastTrack](fasttrack.md) | N | P | Y | P | N | P | P | Y | N | P | P | Y | spoofable Participation Level credits, adware bundling |
| [Ares](ares.md) | Y | Y | P | P | N | P | N | Y | N | Y | Y | Y | media library, tabbed multi-search, remote queue priority, BitTorrent support |
| [OpenFT](openft.md) | N | N | P | P | N | N | Y | N | N | P | Y | P | multi-network plugin daemon, share resync, ratio/ETA display |
| [MANOLITO](manolito.md) | Y | ? | ? | P | N | Y | N | Y | N | Y | ? | Y | MP3/Ogg only, multisource UDP downloads, adware in some builds |
| [WinMX](winmx.md) | Y | Y | Y | P | N | Y | N | N | N | P | Y | Y | OpenNap support, chat bots/moderation, room-list workarounds |
| [Perfect Dark](perfect-dark.md) | N | N | N | P | N | N | N | N | Y | Y | P | Y | 40 GB minimum share, NTFS, self-update, ECDSA-signed boards/files |
| [Filetopia](filetopia.md) | Y | Y | Y | Y | Y | Y | N | ? | Y | ? | Y | Y | free-share vs trade modes, bouncers, room moderation, encrypted rooms |
| [ANts](ants.md) | P | P | N | P | N | N | P | N | P | P | ? | Y | anonymous web hosting, multipath routing, auto source search |
| [MUTE](mute.md) | P | N | N | P | N | N | N | N | N | P | N | N | ant routing, no download queue, all transfers at once |
| [WASTE](waste.md) | Y | Y | Y | P | N | Y | N | N | N | N | P | ? | darknet 10-50 nodes, drag-drop send, 'Saturate' cover traffic |
| [Napster](napster.md) | Y | Y | Y | P | N | Y | P | Y | N | N | N | P | six-pane GUI, library pane, search/transfer/feedback views |
| [I2P](i2p.md) | P | Y | N | P | Y | N | Y | Y | N | Y | Y | Y | eepsite hosting, bundled tracker, I2P-only netDB |
| [Hyphanet](hyphanet.md) | N | Y | N | P | P | Y | Y | N | Y | Y | Y | Y | freesites, WoT, Sone microblog, plugins |
| [GNUnet](gnunet.md) | Y | Y | N | P | N | P | P | N | N | Y | Y | Y | GNS (RFC 9498), VPN, reclaimID, erasure-coded blocks |
| [ZeroNet](zeronet.md) | N | Y | Y | P | Y | N | Y | P | Y | Y | N | Y | ZeroHello/ZeroBlog/ZeroWiki/ZeroName, Tor toggle, plugin API |
| [RetroShare](retroshare.md) | Y | Y | Y | Y | Y | Y | Y | P | Y | Y | Y | Y | Turtle anonymous routing, VoIP, distant chat, channels |
| [Tribler](tribler.md) | N | N | P | P | N | N | P | Y | N | Y | Y | Y | 0-3 hop onion, TrustChain tokens, decentralized keyword search |
| [IPFS](ipfs.md) | N | N | Y | P | N | P | Y | P | N | Y | P | Y | pinning, MFS, IPNS, CAR import/export, UnixFS/DAG, gateways |
| [Dat/Hypercore](dat-hypercore.md) | N | N | Y | P | N | P | P | N | N | P | N | Y | versioned snapshots, diff/mirror, real-time watch, Hyperbee/Hyperblobs, Autobase |
| [FileTP](filetp-http-ftp.md) | N | N | N | N | N | N | Y | N | N | N | Y | Y | multi-network client, download queue, manual mirror sources |
| [Usenet](usenet.md) | N | N | P | N | P | N | Y | P | Y | P | P | Y | crossposting, moderated groups, killfiles/scoring, retention, peering |
| [libp2p](libp2p.md) | N | N | N | P | N | P | N | N | N | N | P | N | identify, ping, relay, DCUtR, AutoNAT, gossipsub, request-response, WebRTC |
| [Kademlia](kademlia.md) | N | N | N | P | N | P | N | N | N | P | N | N | XOR iterative lookup, provider records, value expiry, Sybil considerations |

## Documents

### eDonkey family
- [eD2k](ed2k.md) — server-based network, MD4 hashes, credits
- [Kad](kad.md) — eMule's serverless DHT
- [Overnet](overnet.md) — dead Kademlia predecessor
- [iMule](imule.md) — eD2k/Kad over I2P

### BitTorrent
- [BitTorrent](bittorrent.md) — v1/v2, magnets, uTP, PEX/LPD
- [Mainline DHT](mainline-dht.md) — trackerless peer discovery
- [WebTorrent](webtorrent.md) — BitTorrent over WebRTC
- [BitTorrent over I2P](bittorrent-i2p.md) — I2PSnark

### File-sharing networks
- [Soulseek](soulseek.md)
- [Direct Connect](direct-connect.md) — NMDC and ADC
- [Gnutella](gnutella.md)
- [Gnutella2](gnutella2.md)
- [FastTrack](fasttrack.md)
- [Ares](ares.md)
- [OpenFT](openft.md)
- [MANOLITO](manolito.md)
- [WinMX](winmx.md)
- [Perfect Dark](perfect-dark.md)
- [Filetopia](filetopia.md)
- [ANts](ants.md)
- [MUTE](mute.md)
- [WASTE](waste.md)
- [Napster](napster.md)

### Darknets and overlays
- [I2P](i2p.md)
- [Hyphanet](hyphanet.md) — formerly Freenet
- [GNUnet](gnunet.md)
- [ZeroNet](zeronet.md)
- [RetroShare](retroshare.md)
- [Tribler](tribler.md)

### Other transports and building blocks
- [IPFS](ipfs.md) — Bitswap and content addressing
- [Dat/Hypercore](dat-hypercore.md)
- [FileTP](filetp-http-ftp.md) — HTTP/FTP direct download
- [Usenet](usenet.md) — NNTP
- [libp2p](libp2p.md)
- [Kademlia](kademlia.md)

## Method

- Facts were checked online in December 2026; each document links its sources.
- Fields that could not be confirmed are marked "unverified" in the network document.
- Client features describe reference clients, not protocol guarantees — many are client-only
  additions. `?` marks behavior that could not be confirmed; see each document for the client used.
- Not every entry is a network: libp2p and Kademlia are building blocks; FileTP and Usenet are
  transports. They are included because the roadmap lists them.
