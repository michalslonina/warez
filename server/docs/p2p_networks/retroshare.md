# RetroShare

Friend-to-friend secure suite: chat, mail, forums, channels, and files over a web of trust.

## Features

| Feature | Value |
|---|---|
| Status | alive, maintained (2026; 0.6.7.x) |
| Model | friend-to-friend / darknet + optional Turtle tunnels |
| Search | keyword search over friends'/FOAF shares |
| DHT | optional libbitdht (Kademlia-style) for friend discovery |
| Transport | TCP + UDP (pqissl/pqissludp); optional Tor/I2P |
| Encryption | TLS + PGP-authenticated certificates, forward secrecy |
| Anonymity | pseudonymous; friends see your IP; Tor/I2P optional |
| NAT traversal | UDP direct + DHT discovery; hole punching |
| IPv6 | no/partial |
| Hashing | SHA-1 whole-file, CRC32 per chunk |
| Chunking / multi-source | yes — chunk maps, multi-peer swarming |
| Source exchange | yes — availability maps |
| Queue / credits | no ratio system; download queue |
| Reference implementation | RetroShare (C++/Qt, GPL-2.0) |
| Rust support | none |

## Notes

- Privacy comes from strangers being unable to connect, not from onion routing.
- Optional Turtle tunnels provide anonymous transfers.
- F2F means there is no global search source.

## Client features

Reference client: RetroShare. Features vary by client.

| Feature | Support |
|---|---|
| Chat rooms | yes (chat lobbies/rooms) |
| Private messages | yes (encrypted mail, offline store-and-forward) |
| File lists / browse | yes (shared-file lists, friend directory browsing) |
| Profiles / user info | yes (PGP identities, profiles, avatars) |
| Comments & ratings | yes (channel/board/file comments and votes) |
| Friends / buddies | yes (PGP-certified web of trust) |
| Web UI / API / CLI | yes (optional web UI + JSON REST API, headless service) |
| Media player / preview | partial (MediaPlayerWidget, partial-file streaming) |
| Forums / boards | yes (GXS forums and boards) |
| Hash links / collections | yes (retroshare:// links, RsCollection .rsfc) |
| Bandwidth limits / scheduler | yes (limits, Turtle relay budget; no time scheduler) |
| Resume / partial files | yes |
| Other | Turtle anonymous routing, VoIP, distant chat, channels |

## Sources

- <https://retroshare.cc/>
- <https://deepwiki.com/RetroShare/libretroshare/6-file-transfer-system>
- <https://github.com/RetroShare/RetroShare>
- <https://www.whonix.org/wiki/RetroShare>
