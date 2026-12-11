# WebTorrent (BitTorrent over WebRTC)

BitTorrent peer wire over WebRTC data channels, with WebSocket trackers for signalling.

## Features

| Feature | Value |
|---|---|
| Status | alive (2026) |
| Model | WebRTC overlay + WebSocket trackers |
| Search | WS/WSS trackers, magnets; DHT only in Node.js |
| DHT | Mainline DHT in Node.js; browsers tracker-only |
| Transport | WebRTC data channels; WebSocket trackers |
| Encryption | DTLS (mandatory) |
| Anonymity | none (ICE candidates expose addresses) |
| NAT traversal | ICE / STUN / TURN |
| IPv6 | partial (ICE-dependent) |
| Hashing | SHA-1 (v1); v2 partial |
| Chunking / multi-source | yes — BitTorrent piece model |
| Source exchange | trackers; PEX in Node.js only |
| Queue / credits | yes — tit-for-tat within small swarms |
| Reference implementation | WebTorrent (JS, MIT) |
| Rust support | `bittorrent-rs` WebRTC feature; `webtorrent-rs` lacks WebRTC |

## Notes

- Browser and TCP swarms were historically separate.
- libtorrent 2.1 added WebRTC transport, enabling hybrid desktop peers.
- Not usable for headless daemons without a WebRTC stack.

## Sources

- <https://github.com/webtorrent/webtorrent>
- <https://github.com/webtorrent/webtorrent/blob/HEAD/docs/bep_support.md>
- <https://www.libtorrent.org/features-ref.html>
