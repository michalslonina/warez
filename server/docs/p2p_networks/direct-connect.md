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

## Client features

Reference client: DC++ / EiskaltDC++ / AirDC++. Features vary by client.

| Feature | Support |
|---|---|
| Chat rooms | yes (hub main chat) |
| Private messages | yes |
| File lists / browse | yes (GetFileList/ADC GET list; partial file lists with PFSR) |
| Profiles / user info | yes (INF description, tag, share size, connection) |
| Comments & ratings | no (hub rules and moderation instead) |
| Friends / buddies | yes (favourite users/hubs with presence) |
| Web UI / API / CLI | yes (EiskaltDC++ daemon + CLI/Web UI; AirDC++ web/API; stock DC++ GUI only) |
| Media player / preview | no (external VLC/preview in some mods) |
| Forums / boards | no |
| Hash links / collections | yes (TTH/magnet links, TTH search; no collections) |
| Bandwidth limits / scheduler | yes (limits; Eiskalt timetable) |
| Resume / partial files | yes (segmented multi-source, PFSR) |
| Other | hub rules (min share, slots, ratio), redirects, TTH identity |

## Sources

- <https://dc-protocols.github.io/ADC.html>
- <https://dc-protocols.github.io/ADC-EXT.html>
- <https://dcplusplus.sourceforge.io/features.html>
- <https://client.feardc.net/NMDC.html>
