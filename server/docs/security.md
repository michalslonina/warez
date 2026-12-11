# Security model

## Trust boundaries

| Boundary | Mechanism |
|---|---|
| worker → network | seccomp denies `socket`, `socketpair`, `connect`, `io_uring_setup` |
| worker → filesystem | landlock allows `staging/<net>` only; no `/proc/net`, no `/sys` |
| worker → other workers | separate UIDs; kernel DAC denies access |
| worker → resources | cgroups v2: `cpu.max`, `memory.max`, `pids.max`, `io.max` |
| worker → fork | seccomp allows `clone` only with `CLONE_THREAD\|CLONE_VM` |
| all egress → VPN | every socket set `SO_BINDTODEVICE=tun0` by the broker |

Workers hold zero capabilities. They cannot create a socket, so they cannot bypass the broker.

## Socket broker

The broker is a socket factory, not a proxy.

- Worker sends a request over channel B.
- Broker validates the target, creates the socket, sets `SO_BINDTODEVICE=tun0`, and passes the fd
  back with `SCM_RIGHTS`.
- Worker performs `read`/`write`/`accept4` itself; payload never passes through the broker.
- Outbound TCP: broker `connect()`s, returns the connected fd.
- Inbound TCP: broker `socket()` + `bind()` + `listen()`, returns the listening fd.
- UDP: broker creates the socket pinned to `tun0`; worker does `sendto`/`recvfrom`.

### Kill switch

`SO_BINDTODEVICE=tun0` is a per-socket attribute, not a routing rule. If `tun0` is down the kernel
has no route and `send()` fails with `ENETUNREACH`. The broker also refuses to create sockets unless
`tun0` is `IFF_UP|IFF_RUNNING`.

The pin narrows reachability: a worker cannot reach `127.0.0.1`, the LAN, or link-local metadata
because those routes do not use `tun0`. DNS is resolved by the broker, so workers cannot leak it.

## Traffic shaping

The broker keeps a `dup()` of every socket it hands out.

| Direction | Transport | Mechanism | Cost |
|---|---|---|---|
| upload | TCP | `SO_MAX_PACING_RATE` | kernel-only |
| download | TCP | `TCP_WINDOW_CLAMP` driven by token bucket + `TCP_INFO` | kernel-only, approximate |
| either | TCP | `splice()` proxy over a pipe | syscalls only, exact |
| either | UDP | `splice()` proxy or watchdog | syscalls only |

- Limit value changes apply live in every mode; no reconnect, no migration.
- Changing the enforcement mechanism uses an fd hand-back protocol: worker returns its fd over
  `SCM_RIGHTS`, broker starts/stops splicing, then returns the new fd. Same socket object, same
  stream, no re-handshake.
- Workers must treat transport as an abstraction (`read`/`write`) and must not depend on
  `getsockname()` or `TCP_INFO`.

## Broker sandbox

Separate seccomp allowlist: `socket`, `bind`, `connect`, `listen`, `sendmsg`, `recvmsg`,
`setsockopt`, `ioctl`, `poll`, `epoll_*`, `fstat`. No `open`, no `execve`, no filesystem.

Broker capability: `CAP_NET_RAW` only (required by `SO_BINDTODEVICE`). Supervisor holds
`CAP_SETUID`/`CAP_SETGID` to drop workers into their UIDs. No `CAP_SYS_ADMIN`, no `CAP_NET_ADMIN`,
no `unshare`.
