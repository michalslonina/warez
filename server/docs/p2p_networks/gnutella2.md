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

## Client features

Reference client: Shareaza. Features vary by client.

| Feature | Support |
|---|---|
| Chat rooms | partial (Shareaza chat/IRC; no standard rooms, unverified) |
| Private messages | yes (Shareaza private messages) |
| File lists / browse | yes (browse host, shared-file list) |
| Profiles / user info | partial (Shareaza profile: name, location, interests, avatar) |
| Comments & ratings | yes (G2 metadata ratings and comments in results) |
| Friends / buddies | no |
| Web UI / API / CLI | no (GUI only) |
| Media player / preview | yes (integrated media player) |
| Forums / boards | no |
| Hash links / collections | yes (magnet, ed2k, SHA-1/TTH; collections) |
| Bandwidth limits / scheduler | yes (scheduler and limits) |
| Resume / partial files | yes (TTH-verified swarming and partial files) |
| Other | multi-network client, album-art metadata, library manager, IRC |

## Sources

- <https://en.wikipedia.org/wiki/Gnutella2>
- <https://en.wikipedia.org/wiki/Shareaza>
- <https://g2.doxu.org/>
