# Ares (Ares Galaxy)

Gnutella-derived supernode/leaf network with a Kademlia-style DHT and hashlinks. Legacy.

## Features

| Feature | Value |
|---|---|
| Status | dormant (last official release 2020) |
| Model | hybrid — supernode/leaf + DHT |
| Search | flooded queries; SHA-1 hashlinks (`arlnk://`) |
| DHT | Ares DHT |
| Transport | TCP (data), UDP (bootstrap, DHT, NAT) |
| Encryption | none documented |
| Anonymity | none |
| NAT traversal | UDP hole punching via supernodes |
| IPv6 | no/unknown |
| Hashing | SHA-1 |
| Chunking / multi-source | yes — ~256 KiB chunks |
| Source exchange | yes — DHT/hash-based |
| Queue / credits | queue/slots; credits undocumented |
| Reference implementation | Ares Galaxy (Delphi, GPL) |
| Rust support | none |

## Notes

- Added native BitTorrent in 2009; that never displaced dedicated clients.
- Peak ~1M users in 2005; now legacy.

## Client features

Reference client: Ares Galaxy. Features vary by client.

| Feature | Support |
|---|---|
| Chat rooms | yes (hosted rooms, arlnk://chatroom) |
| Private messages | yes (direct IM, disableable) |
| File lists / browse | partial (share browse via user/chat context) |
| Profiles / user info | partial (nick, IP, speed, share count) |
| Comments & ratings | no |
| Friends / buddies | partial (chat favorites) |
| Web UI / API / CLI | no (Windows GUI only) |
| Media player / preview | yes (audio/video, preview while downloading, playlists) |
| Forums / boards | no |
| Hash links / collections | yes (arlnk:// hashlinks and magnet export) |
| Bandwidth limits / scheduler | yes (limits and scheduler) |
| Resume / partial files | yes (partial chunks) |
| Other | media library, tabbed multi-search, remote queue priority, BitTorrent support |

## Sources

- <https://en.wikipedia.org/wiki/Ares_Galaxy>
- <https://patents.google.com/patent/US20120084429A1>
