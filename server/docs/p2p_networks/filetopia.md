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

## Sources

- <https://en.wikipedia.org/wiki/Filetopia>
- <https://www.filetopia.org/help/Features.html>
- <https://www.pcmag.com/archive/filetopia-304-44829>
