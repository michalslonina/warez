# OpenFT (giFT)

Hierarchical share-index network from the giFT project. Despite the name, not FastTrack-compatible.

## Features

| Feature | Value |
|---|---|
| Status | dead (giFT 0.11.8.1, 2004) |
| Model | hybrid — USER / SEARCH / INDEX node roles |
| Search | share lists indexed by SEARCH parents; recursive forwarding |
| DHT | none |
| Transport | TCP; `{int16 len; int16 opcode; data}` frames |
| Encryption | none |
| Anonymity | none |
| NAT traversal | partial — third-node push |
| IPv6 | no |
| Hashing | MD5 |
| Chunking / multi-source | yes — offset ranges across MD5-sharing hosts |
| Source exchange | yes — search results supply sources |
| Queue / credits | queue yes; credits undocumented |
| Reference implementation | giFT + OpenFT plugin (C, GPL) |
| Rust support | none |

## Notes

- Obsolete since 2004; Debian dropped the packages in 2010.
- Useful as an example of share-list indexing, not as a target.

## Client features

Reference client: giFT / giFTcurs. Features vary by client.

| Feature | Support |
|---|---|
| Chat rooms | no |
| Private messages | no |
| File lists / browse | partial (FT_BROWSE, direct peers only, incomplete) |
| Profiles / user info | partial (node info only) |
| Comments & ratings | no |
| Friends / buddies | no |
| Web UI / API / CLI | yes (daemon client protocol :1213, giFTcurs CLI, giftwin32) |
| Media player / preview | no |
| Forums / boards | no |
| Hash links / collections | partial (hash-based download, no URI scheme) |
| Bandwidth limits / scheduler | yes (up/down throttle, per-user cap) |
| Resume / partial files | partial (chunk ranges; resume undocumented) |
| Other | multi-network plugin daemon, share resync, ratio/ETA display |

## Sources

- <https://en.wikipedia.org/wiki/GiFT>
- <https://sources.debian.org/src/mldonkey/3.1.6-1/docs/OpenFT.txt/>
- <https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=595574>
