# Gnutella

Unstructured flooding overlay with an ultrapeer/leaf hierarchy. Historically important, now a
long-tail network kept connectable mainly by gtk-gnutella.

## Features

| Feature | Value |
|---|---|
| Status | dormant (2026; gtk-gnutella 1.3.2 alive) |
| Model | unstructured overlay (ultrapeers/leaves) |
| Search | flooded keyword queries + Query Routing Protocol |
| DHT | none in protocol; optional Kademlia DHT in gtk-gnutella |
| Transport | TCP + UDP |
| Encryption | none by protocol; optional TLS in gtk-gnutella |
| Anonymity | none (IP exposed) |
| NAT traversal | manual port forward, UPnP, push routing |
| IPv6 | partial (gtk-gnutella only) |
| Hashing | SHA-1 URNs and Tiger Tree hashes |
| Chunking / multi-source | yes — swarming, 512 KiB default chunks |
| Source exchange | yes — alternate locations, download mesh |
| Queue / credits | per-client queues; no credits |
| Reference implementation | gtk-gnutella (GPLv2); LimeWire (historical) |
| Rust support | `gnutella` crate (WIP, 2020) |

## Notes

- Very few active users; searches are slow and results sparse.
- Query flooding scales poorly; QRP only mitigates it.
- Not worth implementing except for completeness.

## Client features

Reference client: gtk-gnutella / LimeWire. Features vary by client.

| Feature | Support |
|---|---|
| Chat rooms | partial (LimeWire peer chat; not protocol-native) |
| Private messages | partial (LimeWire IM; not protocol-native) |
| File lists / browse | yes (Browse Host convention) |
| Profiles / user info | no |
| Comments & ratings | partial (LimeWire Credence only) |
| Friends / buddies | partial (LimeWire 5 XMPP buddy list only) |
| Web UI / API / CLI | partial (gtk-gnutella --shell headless CLI; no web UI) |
| Media player / preview | partial (LimeWire built-in player) |
| Forums / boards | no |
| Hash links / collections | yes (SHA-1 URN and TTH magnet links) |
| Bandwidth limits / scheduler | yes (gtk-gnutella limits/scheduling) |
| Resume / partial files | yes (swarming and PFSP partial sharing) |
| Other | QRP, host cache, push proxies, PARQ, optional DHT, TLS/IPv6 |

## Sources

- <https://gtk-gnutella.sourceforge.io/?lang=en&page=features>
- <https://en.wikipedia.org/wiki/Gnutella>
- <https://crates.io/crates/gnutella>
