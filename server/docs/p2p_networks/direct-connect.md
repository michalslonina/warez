# Direct Connect (NMDC / ADC)

Federated hubs, each a community server, with peer-to-peer transfers. NMDC is the legacy protocol;
ADC is the modern, hash-verified one.

## Features

| Feature | Value |
|---|---|
| Status | alive (2026; DC++ 0.884) |
| Model | hybrid — independent hubs + P2P transfers |
| Search | hub-routed keyword search; active UDP peer search; TTH search (ADC) |
| DHT | none (third-party add-ons only) |
| Transport | TCP (hub, client-client); UDP (search, NATT) |
| Encryption | NMDCS/ADCS TLS; SUDP AES; KEYP cert pinning |
| Anonymity | pseudonymous (IP visible) |
| NAT traversal | active/passive modes; ADC NATT TCP hole punching; UPnP |
| IPv6 | partial — ADC `TCP6`/`UDP6`; NMDC IPv4-only |
| Hashing | ADC TTH (Tiger Tree, 1024-byte leaves); NMDC none |
| Chunking / multi-source | yes — segmented multi-source; partial-file sharing |
| Source exchange | yes — DC++ source exchange, TTH search |
| Queue / credits | queue and upload slots; no standard credit system |
| Reference implementation | DC++ (GPLv2); EiskaltDC++, FlylinkDC++ |
| Rust support | none published; ADC module in `nirc-rs` |

## Notes

- NMDC is IPv4-only and unhashed; implement ADC first.
- Hubs are curated communities; private hubs add access control.
- Public hublists show roughly 26k–32k concurrent users (unverified).

## Sources

- <https://dc-protocols.github.io/ADC.html>
- <https://dc-protocols.github.io/ADC-EXT.html>
- <https://dcplusplus.sourceforge.io/features.html>
- <https://client.feardc.net/NMDC.html>
