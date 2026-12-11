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

## Sources

- <https://de.wikipedia.org/wiki/IMule>
- <https://wiki.i2p-projekt.de/wiki/index.php/Filesharing_and_I2P>
- <https://forum.emule-project.net/index.php?showtopic=166889>
