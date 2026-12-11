# Overnet

Serverless Kademlia-style successor to eDonkey2000. Discontinued in 2006; its protocol was reused
by the Storm botnet.

## Features

| Feature | Value |
|---|---|
| Status | dead (discontinued Sep 2006) |
| Model | DHT (Kademlia-based, incompatible with Kad) |
| Search | DHT keyword and hash search |
| DHT | Overnet |
| Transport | UDP (DHT/search), TCP (transfers) |
| Encryption | none in the base protocol |
| Anonymity | none (peer IPs in source records) |
| NAT traversal | limited probing; no full hole punching |
| IPv6 | no |
| Hashing | MD4 128-bit IDs; eDonkey-style MD4 root |
| Chunking / multi-source | yes — ~9.28 MB chunks, swarming |
| Source exchange | yes — native DHT source discovery |
| Queue / credits | queue yes; credits unverified |
| Reference implementation | original client (closed); MLDonkey (GPL) |
| Rust support | none |

## Notes

- No interoperability with eMule Kad.
- Relevant only as protocol history.
- Do not implement unless targeting archive/compat scenarios.

## Client features

Reference client: original Overnet / MLDonkey. Features vary by client.

| Feature | Support |
|---|---|
| Chat rooms | partial (MLDonkey friends chat) |
| Private messages | partial (MLDonkey message command) |
| File lists / browse | yes (peer file lists; MLDonkey files/gfr) |
| Profiles / user info | partial (MLDonkey vfr/bw_stats) |
| Comments & ratings | partial (MLDonkey local comments.met) |
| Friends / buddies | yes (MLDonkey friend_add and friend slot) |
| Web UI / API / CLI | yes (MLDonkey telnet :4000, HTTP :4080, GTK/Sancho GUIs) |
| Media player / preview | no |
| Forums / boards | no |
| Hash links / collections | yes (bcp:// and ed2k:// links) |
| Bandwidth limits / scheduler | partial (MLDonkey rate caps; no scheduler) |
| Resume / partial files | yes (partial files) |
| Other | multi-network daemon, DHT source lookup; network dead |

## Sources

- <https://en.wikipedia.org/wiki/Overnet>
- <https://wiki.amule.org/wiki/Overnet>
- <https://sources.debian.org/src/mldonkey/3.1.6-1/docs/overnet.txt>
