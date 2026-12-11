# Usenet / NNTP

Federated store-and-forward server mesh. Clients connect to one provider; servers peer with each
other. Not peer-to-peer in the file-sharing sense, but a viable download transport.

## Features

| Feature | Value |
|---|---|
| Status | alive (2026, niche) |
| Model | federated server mesh (store-and-forward) |
| Search | server-side overview index + third-party indexers/NZB |
| DHT | none |
| Transport | TCP (NNTP, NNTPS, STARTTLS) |
| Encryption | TLS (optional; some providers post-quantum hybrid) |
| Anonymity | pseudonymous (peers do not see each other) |
| NAT traversal | none (clients dial out) |
| IPv6 | partial/yes, provider-dependent |
| Hashing | none — Message-ID identifiers |
| Chunking / multi-source | yes — multi-part yEnc, RAR/PAR2, multiple providers |
| Source exchange | no — server peering |
| Queue / credits | no — server-side spool |
| Reference implementation | INN (GPL); leafnode for small sites |
| Rust support | `nntp-rs`, `nzb-nntp`, `hopf-nntp`, `rek2_nntp` |

## Notes

- Binary retention and completeness are provider-dependent.
- Only a small fraction of newsgroups still carry traffic.
- Google Groups stopped Usenet posting in 2024.

## Client features

Reference client: INN + Pan/slrn. Features vary by client.

| Feature | Support |
|---|---|
| Chat rooms | no |
| Private messages | no (email is separate) |
| File lists / browse | partial (group list, overview, thread tree; not a filesystem) |
| Profiles / user info | no (From/Organization headers only) |
| Comments & ratings | partial (threaded posts and follow-ups; no ratings) |
| Friends / buddies | no (killfiles and scorefiles only) |
| Web UI / API / CLI | yes (NNTP API; Pan/slrn/tin; web gateways) |
| Media player / preview | partial (Pan article/inline-image preview) |
| Forums / boards | yes (newsgroups are threaded boards) |
| Hash links / collections | partial (Message-ID, news: URIs, NZB; no content hash) |
| Bandwidth limits / scheduler | partial (connection limits and pipelining; no scheduler) |
| Resume / partial files | yes (multipart reassembly + PAR2) |
| Other | crossposting, moderated groups, killfiles/scoring, retention, peering |

## Sources

- <https://en.wikipedia.org/wiki/Usenet>
- <https://www.usenetexpress.com/blog/post/20260228_nntppipelining/>
- <https://www.uzantoreto.com/zh-cn/stats/nntp4/2026/04/>
