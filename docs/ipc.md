# Control plane

## Channels

| Channel | Between | Carries |
|---|---|---|
| A | control ↔ broker | policy, budgets, accounting |
| B | worker ↔ broker | socket requests and fds only |
| C | worker ↔ control | lifecycle, jobs, stats, commands |

Each worker has two sockets by design: a flooded channel C cannot block socket delivery on channel B,
and the broker never sees protocol bytes.

All channels are `AF_UNIX` `SOCK_SEQPACKET`, authenticated with `SO_PEERCRED`.

## Worker record

```rust
struct WorkerRecord {
    id: WorkerId,              // "bt", "ed2k", "soulseek"
    kind: NetKind,
    state: State,              // Starting → Ready → Running ⇄ Paused → Draining → Dead
    generation: u32,           // increments on every restart
    config_hash: [u8; 32],     // worker rejects Hello on mismatch
    pid: Pid,
    pidfd: PidFd,              // no PID-reuse races
    restarts: u32,
    backoff: Duration,
    last_beat: Instant,
    budget: Budget,
}
```

## Reconciliation

- Control stores **desired state**, not observed state.
- Worker sends `Hello` with its actual state; control sends the difference as `Configure`.
- Heartbeat every 5 s; 3 missed beats → kill and restart with jittered backoff.
- 5 restarts in 60 s → worker marked `Dead`; the rest of the tree keeps running.
- Broker holds its own copy of the policy. A compromised worker cannot raise its own limits.

## Wire format

- Length-delimited frames, `bincode`.
- No FlatBuffers/Protobuf: both ends are the same process image and version, and payload bytes
  never cross IPC anyway.
- Upgrade = restart the daemon; `config_hash` catches mismatches.
- Inbound queues are bounded and read with a byte-rate cap; overflow closes the connection.
