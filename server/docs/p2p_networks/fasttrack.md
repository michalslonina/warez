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

## Sources

- <https://en.wikipedia.org/wiki/FastTrack>
- <https://en.wikipedia.org/wiki/Kazaa>
- <https://en.wikipedia.org/wiki/IMesh>
