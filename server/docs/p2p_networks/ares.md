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

## Sources

- <https://en.wikipedia.org/wiki/Ares_Galaxy>
- <https://patents.google.com/patent/US20120084429A1>
