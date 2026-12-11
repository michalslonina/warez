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

## Client features

Reference client: WebTorrent JS / Desktop / CLI. Features vary by client.

| Feature | Support |
|---|---|
| Chat rooms | no |
| Private messages | no |
| File lists / browse | partial (torrent.files select/deselect; no remote browse) |
| Profiles / user info | no |
| Comments & ratings | no |
| Friends / buddies | no |
| Web UI / API / CLI | partial (JS/Node API, Desktop GUI, CLI; no REST API unverified) |
| Media player / preview | yes (streaming-first, seek while downloading, HTML5 player) |
| Forums / boards | no |
| Hash links / collections | yes (btih; btmh partial) |
| Bandwidth limits / scheduler | yes (client-wide limits; no schedule) |
| Resume / partial files | partial (pause/resume; cross-restart unverified) |
| Other | sequential strategy, Chromecast/AirPlay/DLNA casting |

## Sources

- <https://github.com/webtorrent/webtorrent>
- <https://github.com/webtorrent/webtorrent/blob/HEAD/docs/bep_support.md>
- <https://www.libtorrent.org/features-ref.html>
