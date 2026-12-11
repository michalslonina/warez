# WASTE

Nullsoft's friend-to-friend darknet: a small encrypted mesh of trusted peers.

## Features

| Feature | Value |
|---|---|
| Status | dead (original discontinued 2008; BlackBelt fork 2023) |
| Model | friend-to-friend (darknet), typically 10–50 nodes |
| Search | browsing/search within the trusted mesh; no global index |
| DHT | none |
| Transport | TCP (default 1337) |
| Encryption | RSA identity + Blowfish/PCBC; MD5 auth (weak) |
| Anonymity | darknet model; per-packet routing; optional cover traffic |
| NAT traversal | none in original; UPnP in BlackBelt |
| IPv6 | no/unknown |
| Hashing | SHA-1 for key identity; MD5 for message auth |
| Chunking / multi-source | no/unknown |
| Source exchange | no — exchanges public keys |
| Queue / credits | no |
| Reference implementation | WASTE (C++, GPL) |
| Rust support | none |

## Notes

- AOL pulled distribution days after release in 2003.
- PCBC without sequence numbers/HMAC is cryptographically weak.
- The model is a template for F2F design, not a usable network.

## Client features

Reference client: WASTE. Features vary by client.

| Feature | Support |
|---|---|
| Chat rooms | yes (private and public rooms) |
| Private messages | yes (instant messages) |
| File lists / browse | yes (browse shared files/folders) |
| Profiles / user info | partial (nick and key fingerprint) |
| Comments & ratings | no |
| Friends / buddies | yes (trusted-key membership is the buddy list) |
| Web UI / API / CLI | no (Windows GUI; BlackBelt fork cross-platform) |
| Media player / preview | no |
| Forums / boards | no |
| Hash links / collections | no |
| Bandwidth limits / scheduler | partial (no scheduler documented) |
| Resume / partial files | unknown |
| Other | darknet 10-50 nodes, drag-drop send, 'Saturate' cover traffic |

## Sources

- <https://en.wikipedia.org/wiki/WASTE>
- <https://www.technologyreview.com/2003/06/11/275240/will-waste-push-file-sharing-further-underground/>
- <https://marc.info/?l=cryptography&m=105439365316639&w=2>
