# rustmule

A security-first, multi-network P2P daemon written in Rust — an eventual replacement for MLDonkey.

**Status: pre-alpha. Nothing is implemented yet.**

## Design

- [Architecture](server/docs/architecture.md)
- [Security model](server/docs/security.md)
- [Control plane](server/docs/ipc.md)
- [P2P network analysis](server/docs/p2p_networks/README.md)

## Protocol roadmap

Every protocol below is currently **unsupported**. The list is an inventory of what could
feasibly be supported in the future, not a promise.

Legend: `x` — unsupported.

### eDonkey family

| Protocol | Status |
|---|---|
| eD2k (eDonkey2000) | x |
| Kad (eMule DHT) | x |
| Overnet | x |
| eD2k over I2P (iMule) | x |

### BitTorrent

| Protocol | Status |
|---|---|
| BitTorrent v1 | x |
| BitTorrent v2 (BEP 52) | x |
| Mainline DHT (BEP 5) | x |
| Magnet links / metadata exchange (BEP 9) | x |
| uTP (BEP 29) | x |
| Peer Exchange / Local Peer Discovery | x |
| WebTorrent (WebRTC) | x |
| BitTorrent over I2P (I2PSnark) | x |

### Other file-sharing networks

| Protocol | Status |
|---|---|
| Soulseek | x |
| Direct Connect (NMDC) | x |
| Direct Connect (ADC) | x |
| Gnutella | x |
| Gnutella2 | x |
| FastTrack | x |
| Ares | x |
| OpenFT | x |
| MANOLITO | x |
| WinMX Peer Network (WPN) | x |
| Perfect Dark | x |
| Filetopia | x |
| ANts P2P | x |
| MUTE | x |
| WASTE | x |
| Napster (legacy) | x |

### Anonymous / darknets

| Protocol | Status |
|---|---|
| I2P | x |
| Freenet | x |
| GNUnet | x |
| ZeroNet | x |
| RetroShare | x |
| Tribler | x |

### Content-addressed and other transports

| Protocol | Status |
|---|---|
| IPFS (Bitswap) | x |
| Dat / Hypercore | x |
| HTTP / FTP (FileTP) | x |
| Usenet (NNTP) | x |

### Building blocks

| Protocol | Status |
|---|---|
| libp2p | x |
| Kademlia (generic) | x |
