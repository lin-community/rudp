# Roadmap — `rudp`

Target ecosystem tier: **Tier 2 Real-Time Transport Library** (Pure-Lin Reliable UDP Session Layer).

## Maturity Tiers & Exit Criteria

| Stage | Target Grade | Exit Criteria |
| :--- | :---: | :--- |
| **Stage 1 (Current `0.1.12`)** | **A** | Zero-FFI stateless-cookie handshake, 4 delivery channels, 16-bit wrap-around ACKs, RTT/RTO, token-bucket rate limits, quantization helpers, `LinkSim` deterministic simulator, `std.net` v2 IPv4/IPv6 drivers, single-pass `CollectDueInto`/`ReceiveInto` optimizations, clean `lin fmt --check`, `lin check --deny-warnings`, `lin test --no-cache` (`def`, `--race`), and Tier 2 docs suite. |
| **Stage 2 (`0.2.x` Fragmentation & Security)** | **A+** | `FRAGMENT` packet type with bounded reassembly (up to 256 fragments), optional X25519 + ChaCha20-Poly1305 encrypted channel (nonce `connId || seq`), and loss-based AIMD send-rate congestion control. |
| **Stage 3 (`0.3.x` Production Game/Telemetry)** | **S** | Bit-level `BitWriter`/`BitReader` and snapshot delta compression helpers, connection migration across NAT rebinding, and multi-hour Linux packet-loss/reorder soak verification. |

## Prerequisites & Upstream Dependencies

- `lin-community/bytes >=0.3.1` (binary buffer helpers)
- `std.crypto` (HMAC-SHA256 cookies; future X25519 + AEAD encryption)
- `std.net` v2 (IPv4/IPv6 UDP sockets with explicit read timeouts)

## Tracked Work Items

1. **Message Fragmentation & Reassembly (`0.2`)**: Introduce `FRAGMENT` wire type supporting up to 256 fragments per message with strict per-peer reassembly memory caps and stale-fragment eviction.
2. **Authenticated Encrypted Channel (`0.2`)**: Add optional X25519 handshake + ChaCha20-Poly1305 payload encryption with replay-protected `connId || seq` nonces.
3. **Congestion Control (`0.2`)**: Implement loss-based AIMD pacing integrated with RTT/RTO estimates.
4. **Bit-Packing & Snapshot Delta Helpers (`0.2+`)**: Provide `BitWriter`/`BitReader` and baseline delta encoding for low-bandwidth game state synchronization.
