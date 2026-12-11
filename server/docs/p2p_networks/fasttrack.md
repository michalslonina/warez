# FastTrack

Kazaa/iMesh supernode network. Historically massive, now dead.

## Features

| Feature | Value |
|---|---|
| Status | dead (Kazaa ~2006, iMesh 2016) |
| Model | hybrid — supernodes index and forward |
| Search | supernode keyword search |
| DHT | none |
| Transport | TCP (signaling, HTTP-style transfers) + UDP |
| Encryption | none |
| Anonymity | none (IP exposed) |
| NAT traversal | manual port forward; push via supernode |
| IPv6 | no |
| Hashing | UUHash — MD5 of first 300 KB + sampled checksum |
| Chunking / multi-source | yes — byte ranges, up to ~16 sources |
| Source exchange | partial (supernode/hash lookup) |
| Queue / credits | Kazaa participation level; client-side, spoofable |
| Reference implementation | Kazaa (proprietary, defunct); giFT/MLDonkey (GPL) |
| Rust support | none |

## Notes

- Only the first 300 KB are hashed, which enabled pollution and corrupt multi-source data.
- Credit score was computed client-side and trivially forged.
- Useful as a negative case study, not a target.

## Client features

Reference client: Kazaa / giFT. Features vary by client.

| Feature | Support |
|---|---|
| Chat rooms | no |
| Private messages | partial (rudimentary IM from Kazaa 1.2) |
| File lists / browse | yes (view all files a user shares) |
| Profiles / user info | partial (limited) |
| Comments & ratings | no |
| Friends / buddies | partial (contacts; not clearly confirmed) |
| Web UI / API / CLI | partial (giFT daemon with pluggable frontends; no web UI) |
| Media player / preview | yes (Kazaa player, AVI preview of partial files) |
| Forums / boards | no |
| Hash links / collections | partial (sig2dat quicklinks; no collections) |
| Bandwidth limits / scheduler | partial (speed limits; scheduler unverified) |
| Resume / partial files | yes (byte ranges, partial preview) |
| Other | spoofable Participation Level credits, adware bundling |

## Sources

- <https://en.wikipedia.org/wiki/FastTrack>
- <https://en.wikipedia.org/wiki/Kazaa>
- <https://en.wikipedia.org/wiki/IMesh>
