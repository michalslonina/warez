# Tribler

BitTorrent client with a decentralized IPv8 overlay: keyword search, optional onion circuits, and
bandwidth tokens.

## Features

| Feature | Value |
|---|---|
| Status | alive (2026; v8.4.3) |
| Model | hybrid — BitTorrent swarms + IPv8 overlay |
| Search | decentralized keyword search over IPv8 |
| DHT | IPv8 Kademlia + Mainline DHT via libtorrent |
| Transport | UDP (uTP) and TCP; onion circuits over UDP |
| Encryption | per-hop Curve25519/AES-GCM onion; MSE/PE links |
| Anonymity | optional 1–3 hop onion; not Tor-grade |
| NAT traversal | UPnP/NAT-PMP, UDP hole punching, uTP |
| IPv6 | partial |
| Hashing | SHA-1 (v1), SHA-256 (v2/hybrid) |
| Chunking / multi-source | yes — BitTorrent pieces |
| Source exchange | yes (PEX) |
| Queue / credits | yes — TrustChain bandwidth tokens |
| Reference implementation | Tribler (Python, GPL-3.0); py-ipv8 (LGPL-3.0) |
| Rust support | none |

## Notes

- The only system here with an explicit bandwidth-token economy.
- Onion exit nodes see traffic; anonymity is weaker than Tor.
- Early-2026 ISP blacklisting of exits caused outages.

## Sources

- <https://github.com/Tribler/tribler>
- <https://tribler.readthedocs.io/en/latest/reference/software_architecture.html>
- <https://github.com/Tribler/py-ipv8>
