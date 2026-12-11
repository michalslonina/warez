# Kad (eMule Kademlia)

eMule's serverless DHT, the resilient half of the eDonkey ecosystem. Incompatible on the wire with
generic Kademlia and with Overnet.

## Features

| Feature | Value |
|---|---|
| Status | alive (2026) |
| Model | DHT (Kademlia variant, 128-bit key space) |
| Search | DHT keyword search over filename tokens; hash source lookup |
| DHT | Kad v8/v9 |
| Transport | UDP for DHT; TCP/obfuscated TCP for transfers |
| Encryption | RC4-based UDP obfuscation; no content encryption |
| Anonymity | none/pseudonymous (NodeID + IP visible to contacts) |
| NAT traversal | UPnP/NAT-PMP/PCP, buddy relay for Low ID, hole punching |
| IPv6 | partial — DHT stays IPv4 by design; IPv6 peers as tags |
| Hashing | reuses eD2k MD4 file hashes; keywords hashed to 128-bit IDs |
| Chunking / multi-source | transfers use eD2k chunks; swarming |
| Source exchange | yes — DHT stores/returns source locations |
| Queue / credits | yes — eMule/aMule credit system applies |
| Reference implementation | eMule (GPLv2), aMule (GPLv2) |
| Rust support | Ember-P2P (GPLv3, Kad v8/v9), KadGlobe telemetry |

## Notes

- Bootstrap still needs eD2k servers or `nodes.dat`.
- Serverless, so shutting down servers does not kill it.
- Not anonymous; DPI can identify the traffic as P2P.

## Client features

Reference client: eMule / aMule. Features vary by client.

| Feature | Support |
|---|---|
| Chat rooms | partial (inherited client chat, not Kad-native) |
| Private messages | yes (eD2k messages after Kad lookup) |
| File lists / browse | yes (eD2k share lists) |
| Profiles / user info | partial (client details; no social profile) |
| Comments & ratings | yes (comments and ratings published via Kad) |
| Friends / buddies | yes (friend list, plus Kad buddy relay) |
| Web UI / API / CLI | yes (same as eD2k) |
| Media player / preview | yes (partial-file preview via external player) |
| Forums / boards | no |
| Hash links / collections | yes (ed2k:// links, collections) |
| Bandwidth limits / scheduler | yes (up/down caps, scheduler) |
| Resume / partial files | yes (.part files) |
| Other | Kad keyword and source lookup, nodes.dat bootstrap, KadGlobe telemetry |

## Sources

- <https://en.wikipedia.org/wiki/Kad_network>
- <https://github.com/amule-org/amule/blob/master/docs/IPv6.md>
- <https://github.com/untaimed18/Ember-P2P>
- <https://emule-qt.org/2026/10/26/emule-qt-seven-months-in/>
