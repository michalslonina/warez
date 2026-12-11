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

## Sources

- <https://en.wikipedia.org/wiki/Usenet>
- <https://www.usenetexpress.com/blog/post/20260228_nntppipelining/>
- <https://www.uzantoreto.com/zh-cn/stats/nntp4/2026/04/>
