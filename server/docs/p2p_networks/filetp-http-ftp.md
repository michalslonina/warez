# HTTP / FTP (FileTP)

MLDonkey's direct-download module: plain URL downloads placed in the same queue and bandwidth
manager as its P2P networks. Not a P2P network — there is no peer discovery or sharing.

## Features

| Feature | Value |
|---|---|
| Status | dormant (MLDonkey 3.2.1, Aug 2024) |
| Model | centralized origin server |
| Search | none — user supplies a URL |
| DHT | none |
| Transport | TCP |
| Encryption | TLS for HTTPS (ocaml-ssl); plain FTP/SSH |
| Anonymity | none |
| NAT traversal | none (outbound only) |
| IPv6 | partial / unverified |
| Hashing | none |
| Chunking / multi-source | yes — HTTP Range; manual `mirror` sources |
| Source exchange | no — sources added manually |
| Queue / credits | client-side queue; no credits |
| Reference implementation | MLDonkey (OCaml, GPL-2.0-or-later) |
| Rust support | none specific (general HTTP/FTP clients exist) |

## Notes

- Requires `Content-Length` for HTTP downloads.
- Useful as a fallback transport, not as a discovery network.
- FTPS support is unverified.

## Client features

Reference client: MLDonkey. Features vary by client.

| Feature | Support |
|---|---|
| Chat rooms | no |
| Private messages | no |
| File lists / browse | no (direct URL only) |
| Profiles / user info | no |
| Comments & ratings | no |
| Friends / buddies | no |
| Web UI / API / CLI | yes (web UI :4080, telnet :4000, GTK GUI, console) |
| Media player / preview | no |
| Forums / boards | no |
| Hash links / collections | no (plain URLs) |
| Bandwidth limits / scheduler | yes (rate caps, bw_toggle; no time scheduler) |
| Resume / partial files | yes (resume, .part files) |
| Other | multi-network client, download queue, manual mirror sources |

## Sources

- <https://en.wikipedia.org/wiki/MLDonkey>
- <https://sources.debian.org/src/mldonkey/3.1.6-1/src/networks/fileTP/fileTPMain.ml/>
- <https://repology.org/project/mldonkey/packages>
