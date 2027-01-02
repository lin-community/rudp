# Architecture — `rudp` (`0.1.12`)

Pure-Lin reliable UDP session layer for real-time games, telemetry, and collaborative sync (`lin >= 0.22.0`, Apache-2.0, zero FFI, single runtime dependency `lin-community/bytes >=0.3.1`).

## 1. Layered Module DAG (`src/`)

```text
Layer 4 (Blocking-With-Timeout UDP Drivers & Facade):
  src/rudp.lin             Public package facade
  src/server.lin           RudpServer (single-owner UDP poll loop, 65535B reusable recv buffer)
  src/client.lin           RudpClient (single-owner UDP poll loop)
  src/net_support.lin      std.net v2 IPv4/IPv6 socket & Resolve helpers
          │
Layer 3 (Deterministic Sans-IO Session Cores & Simulator):
  src/server_core.lin      ServerCore (multi-peer table, stateless HMAC cookie challenge)
  src/client_core.lin      ClientCore (handshake state machine, retry/timeout)
  src/sim.lin              LinkSim deterministic network simulator (loss, jitter, reorder)
          │
Layer 2 (Peer Reliability, Rate Limiting & Handshake):
  src/peer.lin             Per-connection ACK/ackBits tracking, RTT/RTO, keepalive/timeout
  src/peer_send.lin        Single-pass CollectDueInto / packet assembly (up to maxMessagesPerPacket)
  src/reliable.lin         4 delivery channels (Unreliable, UnreliableSequenced, ReliableOrdered, ReliableUnordered)
  src/handshake.lin        HMAC-SHA256 stateless cookie generation/verification (std.crypto)
  src/ratelimit.lin        Token-bucket inbound/outbound and handshake rate limiters
          │
Layer 1 (Wire Framing, Math & Types):
  src/wire.lin             Big-endian packet encode/decode (types 1..8, 128B anti-amplification padding)
  src/seq.lin              16-bit wrap-around sequence arithmetic
  src/quant.lin            Fixed-point / quantized game state helpers (avoids core.math.Sqrt)
  src/options.lin          RudpOptions, ChannelKind, ChannelLayoutHash (FNV-1a 32), Validate()
  src/error.lin            RudpError, RudpErrorKind, DenyReason, DisconnectReason
```

## 2. Core Contracts & Invariants

1. **Single-Owner Concurrency Model**:
   - `RudpServer`, `RudpClient`, `ServerCore`, and `ClientCore` are intentionally **not thread-safe** and never spawn coroutines or invoke callbacks.
   - Each instance is owned by one coroutine; events (`Connected`, `Message`, `Disconnected`) are drained explicitly via `Poll(timeoutMs)` or `TakeEvents()`.
2. **Anti-Amplification Stateless-Cookie Handshake**:
   - `CONNECT_REQUEST` (`128 B`) and `CHALLENGE_RESPONSE` (`128 B`) are zero-padded so server replies (`CHALLENGE` `37 B`, `CONNECT_ACCEPT` `21 B`, `CONNECT_DENY` `14 B`) are always strictly smaller than client requests.
   - Both endpoints validate `protocolId` and FNV-1a 32 `ChannelLayoutHash`; mismatches are denied cleanly (`DenyReason.ChannelMismatch`).
3. **Channel & Event Ordering Guarantees**:
   - `Connected(connId)` always precedes any `Message(connId, ...)`, and no event follows `Disconnected(connId, ...)`.
   - `ReliableOrdered` delivers messages exactly-once in strict `msgId` order over a 256-message in-flight window and bounded backlog (`maxPendingReliable`, default `1024`).
   - Hot paths reuse preallocated buffers (`CollectDueInto`, `ReceiveInto`, 65535-byte UDP recv buffer) with subtraction-form wire bounds checks.

## 3. Failure & Degradation Behavior

| Failure Mode | Contract & Error Surface |
| :--- | :--- |
| Invalid `RudpOptions` range | Rejected up front by `Validate()` (`RudpErrorKind.InvalidConfig`) |
| Oversized application payload (`> maxDatagramBytes - 22`) | Rejected synchronously without partial send (`TooLarge`) |
| Malformed, zero-byte, or oversized (`> maxDatagramBytes`) UDP packet | Counted in `droppedMalformed` and silently discarded by cores without breaking active peers |
| Socket read timeout / would-block during `Poll(timeoutMs)` | Ends current poll batch cleanly without incrementing `recvErrors` |
| Handshake flood or inbound packet burst | Throttled via `handshakePerSec`/`handshakeBurst` and `recvPacketsPerSec`/`recvBurstPackets` token buckets |
| Peer silence exceeding `timeoutMs` | Emits `Disconnected(connId, .Timeout)` and frees peer slot |

## 4. Non-Goals & Known Boundaries

- **Cleartext payload**: The HMAC-SHA256 handshake cookie defends against IP spoofing/amplification only; application payloads are not encrypted or authenticated.
- **No AIMD/cwnd congestion control**: Rate bounding relies on `maxPacketsPerUpdate` and token buckets rather than loss-based cwnd adaptation.
- **No message fragmentation**: Single messages must fit within `maxDatagramBytes - 22` bytes (default `1178 B`); larger payloads return `TooLarge`.
- **Single-owner polling model**: Blocking UDP sockets with read timeouts (`Poll(0)` == `Poll(1)`).
