# WinMX Peer Network (WPN / WPNP)

Primary/secondary peer overlay bootstrapped by Frontcode peer-cache servers. Official network went
dark in 2005; a small patched community persists.

## Features

| Feature | Value |
|---|---|
| Status | dormant (official servers offline 2005) |
| Model | decentralized primary/secondary overlay |
| Search | propagated network search; hash-only search |
| DHT | none (peer caches) |
| Transport | TCP (encrypted) + UDP (primary handshakes) |
| Encryption | proprietary WPNP crypto, 16-byte keyblocks |
| Anonymity | none (pseudonymous) |
| NAT traversal | secondary nodes relay via primaries; no hole punching |
| IPv6 | no |
| Hashing | proprietary step-based hash, not MD5/SHA-1 |
| Chunking / multi-source | yes — multi-point download |
| Source exchange | yes — multiple sources per search |
| Queue / credits | yes — upload queue/slots |
| Reference implementation | WinMX 3.53 (closed source) |
| Rust support | none (Go `wpnp-crypto-go` exists) |

## Notes

- Frontcode shut down under RIAA pressure after *MGM v. Grokster*.
- Winny's protocol was based on WinMX.
- Proprietary crypto and hashing make reimplementation costly.

## Client features

Reference client: WinMX. Features vary by client.

| Feature | Support |
|---|---|
| Chat rooms | yes (native WPN rooms, primary-hosted) |
| Private messages | yes (across rooms, blockable) |
| File lists / browse | yes (Browse user share list) |
| Profiles / user info | partial (whois: nick, connection, shares) |
| Comments & ratings | no |
| Friends / buddies | yes (Hotlist with online/offline notify) |
| Web UI / API / CLI | no (Windows GUI; third-party bots/plugins) |
| Media player / preview | no (plugins show now-playing) |
| Forums / boards | no |
| Hash links / collections | partial (hash-only search; no URI scheme) |
| Bandwidth limits / scheduler | yes (bandwidth monitor/limits) |
| Resume / partial files | yes |
| Other | OpenNap support, chat bots/moderation, room-list workarounds |

## Sources

- <https://en.wikipedia.org/wiki/WinMX>
- <https://www.winmxworld.com/tutorials/secondary_to_primary_login_sequence.html>
- <https://pkg.go.dev/github.com/WinMX/wpnp-crypto-go>
