# Hyphanet (formerly Freenet)

Censorship-resistant distributed datastore. Openness and anonymity trade off by mode: opennet
exposes IPs to peers, darknet does not.

## Features

| Feature | Value |
|---|---|
| Status | alive, small (build 1507, Sep 2026) |
| Model | hybrid — opennet and darknet simultaneously |
| Search | no global keyword search; KSK keys, freesite indexes |
| DHT | none conventional; small-world location routing |
| Transport | UDP over IPv4/IPv6 |
| Encryption | per-block symmetric encryption, key stored separately |
| Anonymity | strong in darknet; weak in opennet |
| NAT traversal | UDP hole punching |
| IPv6 | yes |
| Hashing | SHA-256 CHK content keys |
| Chunking / multi-source | chunking yes (32 KiB blocks); no multi-source |
| Source exchange | no |
| Queue / credits | no (failure table, backoff) |
| Reference implementation | Freenet "FRed" (Java, GPL-2.0+) |
| Rust support | none for Hyphanet; the new Rust Freenet is a different project |

## Notes

- Plausible deniability comes from storing keys separately from data.
- Not a general anonymity tool; a distributed datastore.
- Name split since 2023: "Freenet" now refers to Ian Clarke's Rust rewrite.

## Sources

- <https://www.hyphanet.org/>
- <https://en.wikipedia.org/wiki/Hyphanet>
- <https://github-wiki-see.page/m/hyphanet/wiki/wiki/IPv6>
