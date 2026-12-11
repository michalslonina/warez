# MANOLITO (Blubster / Piolet)

Pablo Soto's proprietary MP3-only network, Gnutella-derived with gateway supernodes. Dead.

## Features

| Feature | Value |
|---|---|
| Status | dead (network moribund by ~2005; sites parked 2015) |
| Model | decentralized overlay with gateway supernodes |
| Search | UDP-flooded Gnutella-style queries; MP3 only |
| DHT | none |
| Transport | UDP 41170–41350 (network), TCP 10240–20480 (transfers) |
| Encryption | none |
| Anonymity | none |
| NAT traversal | unknown |
| IPv6 | no |
| Hashing | proprietary, undocumented |
| Chunking / multi-source | unverified |
| Source exchange | unknown |
| Queue / credits | unknown |
| Reference implementation | Blubster/Piolet (closed source) |
| Rust support | none |

## Notes

- Protocol reverse-engineered by Wireshark; many details remain proprietary.
- Do not implement.

## Client features

Reference client: Blubster / Piolet. Features vary by client.

| Feature | Support |
|---|---|
| Chat rooms | yes (text; Piolet adds voice chat) |
| Private messages | unknown (likely room-based only) |
| File lists / browse | unknown |
| Profiles / user info | partial (nick, shares) |
| Comments & ratings | no |
| Friends / buddies | yes (Hot List) |
| Web UI / API / CLI | no (GUI only) |
| Media player / preview | yes (internal MP3 player, playlists) |
| Forums / boards | no |
| Hash links / collections | yes (mp2p:// links, SHA-1, playlists/collections) |
| Bandwidth limits / scheduler | unknown |
| Resume / partial files | yes (autoresume) |
| Other | MP3/Ogg only, multisource UDP downloads, adware in some builds |

## Sources

- <https://www.wireshark.org/docs/dfref/m/manolito.html>
- <https://nl.wikipedia.org/wiki/MANOLITO>
- <https://rip.so/blubster.html>
