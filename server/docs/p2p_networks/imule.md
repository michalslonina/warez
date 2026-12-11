# eD2k over I2P (iMule)

aMule's eD2k/Kad implementation tunneled over I2P. Never interoperated with the public eD2k/Kad
network.

## Features

| Feature | Value |
|---|---|
| Status | dormant (last release 2016; marked inactive) |
| Model | overlay (I2P) running a Kad-style DHT |
| Search | DHT keyword search via Kad, over I2P |
| DHT | Kad (aMule implementation) over I2P |
| Transport | I2P SAM bridge; no direct TCP/UDP |
| Encryption | I2P garlic routing, end-to-end encrypted |
| Anonymity | overlay — peers see I2P destinations |
| NAT traversal | not applicable (I2P handles it) |
| IPv6 | not applicable |
| Hashing | eD2k MD4 |
| Chunking / multi-source | yes — eD2k chunks, swarming |
| Source exchange | yes (aMule source exchange over I2P) |
| Queue / credits | yes — aMule credit/queue system |
| Reference implementation | iMule (GPL, aMule-derived) |
| Rust support | none |

## Notes

- Trades speed and reach for anonymity.
- No public eD2k network interoperability.
- Attempts to tunnel stock eMule through I2P still failed at actual transfer (2024).

## Client features

Reference client: iMule (aMule fork). Features vary by client.

| Feature | Support |
|---|---|
| Chat rooms | partial (aMule-derived direct chat; channels unverified) |
| Private messages | yes (eD2k messages over I2P; unverified) |
| File lists / browse | yes (aMule share lists; unverified) |
| Profiles / user info | partial (aMule client details) |
| Comments & ratings | yes (Kad comments; unverified) |
| Friends / buddies | yes (aMule friend list; unverified) |
| Web UI / API / CLI | partial (aMule tools; bundled build unverified) |
| Media player / preview | yes (external player, aMule behavior) |
| Forums / boards | no |
| Hash links / collections | yes (ed2k:// and magnet links) |
| Bandwidth limits / scheduler | yes (aMule limits) |
| Resume / partial files | yes (aMule partial files) |
| Other | Kad only over I2P SAM; no public eD2k interop |

## Sources

- <https://de.wikipedia.org/wiki/IMule>
- <https://wiki.i2p-projekt.de/wiki/index.php/Filesharing_and_I2P>
- <https://forum.emule-project.net/index.php?showtopic=166889>
