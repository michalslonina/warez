# Overnet

Serverless Kademlia-style successor to eDonkey2000. Discontinued in 2006; its protocol was reused
by the Storm botnet.

## Features

| Feature | Value |
|---|---|
| Status | dead (discontinued Sep 2006) |
| Model | DHT (Kademlia-based, incompatible with Kad) |
| Search | DHT keyword and hash search |
| DHT | Overnet |
| Transport | UDP (DHT/search), TCP (transfers) |
| Encryption | none in the base protocol |
| Anonymity | none (peer IPs in source records) |
| NAT traversal | limited probing; no full hole punching |
| IPv6 | no |
| Hashing | MD4 128-bit IDs; eDonkey-style MD4 root |
| Chunking / multi-source | yes — ~9.28 MB chunks, swarming |
| Source exchange | yes — native DHT source discovery |
| Queue / credits | queue yes; credits unverified |
| Reference implementation | original client (closed); MLDonkey (GPL) |
| Rust support | none |

## Notes

- No interoperability with eMule Kad.
- Relevant only as protocol history.
- Do not implement unless targeting archive/compat scenarios.

## Sources

- <https://en.wikipedia.org/wiki/Overnet>
- <https://wiki.amule.org/wiki/Overnet>
- <https://sources.debian.org/src/mldonkey/3.1.6-1/docs/overnet.txt>
