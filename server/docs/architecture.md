# Architecture

One binary, one process tree, one process image. Privilege separation is done with kernel
primitives the daemon configures itself — no container runtime, no netns, no veth, no nftables,
no routing changes.

## Process tree

```mermaid
flowchart TD
    S["supervisor<br/>single-threaded · privileged<br/>no sockets · no state"]
    C["control<br/>uid rustmule · SQLite<br/>policy · desired state"]
    B["socket broker<br/>CAP_NET_RAW<br/>socket factory"]
    W1["worker: bt<br/>uid rustmule-bt"]
    W2["worker: ed2k<br/>uid rustmule-ed2k"]
    W3["worker: soulseek<br/>uid rustmule-soulseek"]
    T["tun0<br/>external OpenVPN"]

    S -->|fork| C
    S -->|fork| B
    S -->|fork| W1
    S -->|fork| W2
    S -->|fork| W3

    C <-->|"channel A · UDS"| B
    W1 <-->|"channel C · UDS"| C
    W2 <-->|"channel C · UDS"| C
    W3 <-->|"channel C · UDS"| C

    W1 <-->|"channel B · fd requests"| B
    W2 <-->|"channel B · fd requests"| B
    W3 <-->|"channel B · fd requests"| B

    B -->|"sockets bound to tun0"| T
    C -.->|"cgroup v2 limits"| W1
    C -.->|"cgroup v2 limits"| W2
    C -.->|"cgroup v2 limits"| W3
```

## Roles

| Role | UID | Capabilities | Owns |
|---|---|---|---|
| supervisor | root | `CAP_SETUID`, `CAP_SETGID`, `CAP_NET_RAW` | fork, cgroups, socketpairs, reaping |
| control | `rustmule` | none | SQLite, config, policy, worker registry |
| broker | `rustmule` | `CAP_NET_RAW` | socket creation, fd passing, shaping |
| worker | `rustmule-<net>` | none | one protocol, one network |

## Fork rule

- The supervisor **never creates a thread**. It forks for its entire life.
- Fork only happens before any runtime exists; children enter the tokio runtime after isolation.
- No child ever forks. The supervisor is the trunk, everything else is a leaf.

## Startup

1. `rustmule start` pins itself to its delegated cgroup subtree and becomes the supervisor.
2. Supervisor creates cgroup v2 subtrees and socketpairs, then forks `control`, `broker`, and one
   worker per enabled network.
3. Each child blocks on its socketpair until the supervisor signals readiness, then applies
   isolation, drops privileges, and enters its role.
4. `control` reconciles declared state; workers start handling traffic.
5. Supervisor waits, reaps, and restarts dead children with backoff.

## Deployment

- systemd unit, `Type=notify`, `Delegate=yes` on the service cgroup.
- `tun0` is provided by an external OpenVPN instance; the daemon never configures routing.
- Optional: run the whole service inside a dedicated user slice.

## Non-goals

- Container orchestration.
- Network namespaces, veth pairs, nftables, `ip route`/`ip rule`.
- A monolithic single-process client.
