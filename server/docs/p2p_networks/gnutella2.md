# Gnutella2

Shareaza's two-tier hub/leaf protocol. Despite the name it is not Gnutella-compatible.

## Features

| Feature | Value |
|---|---|
| Status | dormant (last real activity ~2017) |
| Model | hybrid — hubs/supernodes and leaves |
| Search | hub query routing; keyword and hash queries over UDP |
| DHT | none |
| Transport | TCP (hub links, transfers) + UDP (search) |
| Encryption | none |
| Anonymity | none (IP exposed) |
| NAT traversal | manual port forward, UPnP, push |
| IPv6 | no |
| Hashing | SHA-1 + Tiger Tree hashes |
| Chunking / multi-source | yes — TTH-verified partial files |
| Source exchange | yes (ASE 1.0 proposal) |
| Queue / credits | per-client queues; no credits |
| Reference implementation | Shareaza (GPLv2, Windows) |
| Rust support | none |

## Notes

- No active development; small residual user base.
- Legacy-only; avoid for security-sensitive use.

## Sources

- <https://en.wikipedia.org/wiki/Gnutella2>
- <https://en.wikipedia.org/wiki/Shareaza>
- <https://g2.doxu.org/>
