# Filetopia

Encrypted community client with discovery servers, user rooms, and credit-based trading.

## Features

| Feature | Value |
|---|---|
| Status | dormant/dead (last stable 2019) |
| Model | hybrid — discovery servers + P2P + user rooms |
| Search | room/channel-scoped search; no global search (FX) |
| DHT | none implemented (planned) |
| Transport | TCP + UDP; HTTP/HTTPS/SOCKS proxy capable |
| Encryption | ECC key exchange + AES/Rijndael (also RC6/Twofish/MARS/IDEA/Blowfish) |
| Anonymity | none by default; optional bouncer proxy |
| NAT traversal | none automatic; bouncers |
| IPv6 | no/unknown |
| Hashing | SHA-1 for passwords; file hash undocumented |
| Chunking / multi-source | unverified |
| Source exchange | unknown |
| Queue / credits | yes — free-share vs trade mode, ~2:1 credits |
| Reference implementation | Filetopia / FX (closed source) |
| Rust support | none |

## Notes

- Encrypted IM, chat, and files since 1999.
- Population was typically under ~4,000.
- Closed source; limited protocol documentation.

## Client features

Reference client: Filetopia / Filetopia FX. Features vary by client.

| Feature | Support |
|---|---|
| Chat rooms | yes (public/private and user-hosted rooms) |
| Private messages | yes (secure direct and offline messaging) |
| File lists / browse | yes (fully browsable share lists) |
| Profiles / user info | yes (user info in rooms and buddies) |
| Comments & ratings | yes (board posts with comments and votes) |
| Friends / buddies | yes (buddy/friends list) |
| Web UI / API / CLI | no (Windows GUI; bouncer proxy) |
| Media player / preview | unknown |
| Forums / boards | yes (room walls and message boards) |
| Hash links / collections | unknown |
| Bandwidth limits / scheduler | yes (strict two-way trade ratio ~2:1) |
| Resume / partial files | yes (watch list retries interrupted transfers) |
| Other | free-share vs trade modes, bouncers, room moderation, encrypted rooms |

## Sources

- <https://en.wikipedia.org/wiki/Filetopia>
- <https://www.filetopia.org/help/Features.html>
- <https://www.pcmag.com/archive/filetopia-304-44829>
