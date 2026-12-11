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

## Sources

- <https://retroshare.cc/>
- <https://deepwiki.com/RetroShare/libretroshare/6-file-transfer-system>
- <https://github.com/RetroShare/RetroShare>
- <https://www.whonix.org/wiki/RetroShare>
