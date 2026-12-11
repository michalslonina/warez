# Napster (legacy)

The first mass-market P2P system: a central index with peer-to-peer transfers. Shut down in 2001.

## Features

| Feature | Value |
|---|---|
| Status | dead (shut down July 2001) |
| Model | centralized server |
| Search | query to central index; server returns matching peers |
| DHT | none |
| Transport | TCP (metaserver 8875, control 8888/7777, peers 6688/6699) |
| Encryption | none |
| Anonymity | none |
| NAT traversal | partial — firewall clients have the holder connect outward |
| IPv6 | no |
| Hashing | MD5 |
| Chunking / multi-source | no — whole file from one source |
| Source exchange | no — server supplies the source list |
| Queue / credits | no credits; client-side upload queue |
| Reference implementation | Napster client (closed source) |
| Rust support | none |

## Notes

- Peak ~1.5M simultaneous users.
- The modern "Napster" brand is unrelated to the protocol.
- Relevant only as the canonical centralized-index design.

## Sources

- <https://en.wikipedia.org/wiki/Napster>
- <https://sources.debian.org/src/mldonkey/3.1.6-1/docs/napster-protocol.txt/>
- <https://sources.debian.org/src/teknap/1.4-1/doc/napster.txt/>
