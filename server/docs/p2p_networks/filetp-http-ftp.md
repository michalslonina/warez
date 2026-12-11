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

## Sources

- <https://en.wikipedia.org/wiki/MLDonkey>
- <https://sources.debian.org/src/mldonkey/3.1.6-1/src/networks/fileTP/fileTPMain.ml/>
- <https://repology.org/project/mldonkey/packages>
