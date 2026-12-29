# rudp

English | [简体中文](README.zh-CN.md)

Pure-Lin reliable UDP session layer for real-time games, telemetry, and collaborative sync: stateless-cookie handshake, packet ACKs, four delivery channels, RTT/RTO, keepalive/timeout, token-bucket rate limiting, quantization helpers, and a deterministic link simulator.

## Installation

```toml
[dependencies]
"lin-community/rudp" = "0.1.10"
```

```bash
lin add lin-community/rudp
```

Requires Lin `>=0.22.0` (adapted to `std.net` v2 IPv4/IPv6 sockets). The only runtime dependency is `lin-community/bytes >=0.3.1` (HMAC-SHA256 uses `std.crypto`; registry only, no path dependencies). Recent `0.1.8` optimizations include single-pass `CollectDueInto`/`ProcessAck`, zero-alloc `ReceiveInto`, stack channel flags, and subtraction-form wire bounds.

## Quick Start

### Server (single-owner game loop)

```lin
import rudp

pub fun RunServer() -> I64 {
	let opts = rudp.RudpOptions.Default()
	var server = match rudp.RudpServer.Bind("127.0.0.1", 9000, opts) {
		.Ok(s) => s
		.Err(e) => {
			Println(e.ToString())
			return 1
		}
	}
	for {
		match server.Poll(16) {
			.Ok(events) => {
				for ev in events {
					match ev {
						.Connected(connId) => Println("connected " + I64ToString(connId as I64))
						.Message(connId, channel, data) => {
							match server.Send(connId, channel, data) {
								.Ok(_) => {}
								.Err(e) => Println(e.ToString())
							}
						}
						.Disconnected(connId, _) => Println("disconnected " + I64ToString(connId as I64))
					}
				}
			}
			.Err(e) => {
				Println(e.ToString())
				break
			}
		}
	}
	server.Close()
	0
}
```

### Client

```lin
import rudp

pub fun RunClient() -> I64 {
	let opts = rudp.RudpOptions.Default()
	var client = match rudp.RudpClient.Connect("127.0.0.1", 9000, opts) {
		.Ok(c) => c
		.Err(e) => {
			Println(e.ToString())
			return 1
		}
	}
	for {
		match client.Poll(16) {
			.Ok(events) => {
				for ev in events {
					match ev {
						.Connected(_) => {
							let msg: List[U8] = [104 as U8, 105 as U8]
							match client.Send(0, msg) {
								.Ok(_) => {}
								.Err(e) => Println(e.ToString())
							}
						}
						.Message(_, _, data) => Println("echo len=" + I64ToString(data.Len() as I64))
						.Disconnected(_, _) => break
					}
				}
			}
			.Err(e) => {
				Println(e.ToString())
				break
			}
		}
	}
	client.Close()
	0
}
```

`Poll(timeoutMs)` waits up to `timeoutMs` for the first datagram (minimum 1 ms), then drains up to `recvBatchMax` datagrams and waits at most 1 ms more after the first packet. `Poll(0)` is equivalent to `Poll(1)`; a 60 Hz loop can call `Poll(0)` every frame. Drivers never spawn coroutines and never invoke callbacks; all events are returned from `Poll`.

## Channels

Channels are indexed `0..channels.Len()-1`; the layout must match on both endpoints (verified by `ChannelLayoutHash` during the handshake).

| Kind | Wire byte | `IsReliable` | Delivery semantics |
| :--- | :---: | :---: | :--- |
| `Unreliable` | 0 | no | Best-effort; may reorder/drop/duplicate |
| `UnreliableSequenced` | 1 | no | Best-effort; packets older than the newest packet seq for that channel are dropped |
| `ReliableOrdered` | 2 | yes | Exactly-once, strictly ordered by `msgId` |
| `ReliableUnordered` | 3 | yes | At-least-once deduplicated delivery in any order |

Reliable channels have a 256-message in-flight window and a bounded backlog (`maxPendingReliable`, default 1024).

## Wire Format

All multi-byte integers are big-endian (network order). Packet type byte: low 7 bits = packet type, `0x80` = `ACK_PRESENT` flag (used only by connected packets).

| Type | Value | Direction | Total length |
| :--- | :---: | :---: | :--- |
| `CONNECT_REQUEST` | 1 | C→S | fixed 128 |
| `CHALLENGE` | 2 | S→C | fixed 37 |
| `CHALLENGE_RESPONSE` | 3 | C→S | fixed 128 |
| `CONNECT_ACCEPT` | 4 | S→C | fixed 21 |
| `CONNECT_DENY` | 5 | S→C | fixed 14 |
| `PAYLOAD` | 6 | both | 17 + records, `<= maxDatagramBytes` |
| `KEEPALIVE` | 7 | both | fixed 17 |
| `DISCONNECT` | 8 | both | fixed 18 |

Byte layouts (off = offset):

```text
Common prefix: off0 protocolId U32 | off4 type U8

CONNECT_REQUEST (128): off5 version U8 (=1) | off6 clientNonce U64 | off14 channelLayoutHash U32 | off18..127 zero padding
CHALLENGE (37): off5 clientNonce U64 | off13 issuedAtMs U64 | off21..36 cookie[16]
CHALLENGE_RESPONSE (128): off5 clientNonce U64 | off13 issuedAtMs U64 | off21..36 cookie[16] | off37..127 zero padding
CONNECT_ACCEPT (21): off5 clientNonce U64 | off13 connId U32 | off17 maxDatagramBytes U16 | off19 reserved U16 (=0)
CONNECT_DENY (14): off5 clientNonce U64 | off13 reason U8 (1 ServerFull, 2 VersionMismatch, 3 ChannelMismatch, 4 Refused)

Connected header (17): off5 connId U32 | off9 seq U16 | off11 ack U16 | off13 ackBits U32
KEEPALIVE = header
DISCONNECT = header + off17 reason U8
PAYLOAD = header + 1..maxMessagesPerPacket records:
  channel U8 | [msgId U16 -- only when that channel IsReliable] | len U16 | data[len]
```

Handshake padding (`CONNECT_REQUEST` / `CHALLENGE_RESPONSE` to 128 bytes) prevents amplification: server replies (37/21/14 bytes) are always smaller than requests.

Decoder contract: `type = buf[4] & 0x7F`, `ackPresent = (buf[4] & 0x80) != 0`. Handshake types `1..5` with `0x80` are malformed; connected types `6..8` without `0x80` decode with `hasAck = false` (allowed, though this implementation always sets it). Any malformed input (wrong length, non-zero padding, unknown type, truncated record, out-of-range channel, zero/too-many records, record length exceeding remaining bytes) returns `RudpError{ kind: .Io; message: "malformed: <reason>" }`; cores count and drop it without surfacing user errors.

Low-level codec types/functions (`WirePacket`, `MessageRecord`, `ConnHeader`, `EncodePacket`, `DecodePacket`, `PeekProtocolId`) are public for testing/tooling but their stability is not guaranteed.

## Options

`RudpOptions.Default()` values and validation ranges (`Validate()` returns `InvalidConfig` naming the offending field):

| Field | Default | Range / rule |
| :--- | :---: | :--- |
| `protocolId` | `0x4C494E31` (`"LIN1"`) | application-defined U32, must match |
| `channels` | `[ReliableOrdered, Unreliable]` | 1..16 entries |
| `maxDatagramBytes` | 1200 | `[576, 1472]` |
| `maxConnections` | 64 | `[1, 4096]` |
| `keepAliveMs` | 250 | `[10, 10000]` |
| `timeoutMs` | 10000 | `> keepAliveMs * 2` |
| `connectRetryMs` | 250 | `>= 1` |
| `connectTimeoutMs` | 5000 | `>= 1` |
| `challengeTtlMs` | 5000 | `>= 1` |
| `initialRtoMs` | 200 | `>= 1` |
| `minRtoMs` | 50 | `>= 1` |
| `maxRtoMs` | 2000 | `>= minRtoMs` |
| `maxPendingReliable` | 1024 | `>= 0` |
| `maxMessagesPerPacket` | 64 | `[1, 64]` |
| `maxPacketsPerUpdate` | 8 | `>= 1` |
| `recvPacketsPerSec` | 256 | `>= 1` |
| `recvBurstPackets` | 64 | `>= 1` |
| `handshakePerSec` | 512 | `>= 1` |
| `handshakeBurst` | 128 | `>= 1` |
| `recvBatchMax` | 256 | `>= 1` |

`MaxMessageBytes() = maxDatagramBytes - 22` (17-byte header + 5-byte worst-case record header; default 1178). `ChannelLayoutHash()` is FNV-1a 32 over `ChannelKind.ToByte()` in order.

## Event Ordering Guarantees

- For a given `connId`, `Connected(connId)` is always emitted before any `Message(connId, ...)`.
- After `Disconnected(connId, ...)` no further event for that `connId` is emitted.
- On `ReliableOrdered` channels, delivered messages are in exact send order.
- `Disconnected` reasons: `LocalClose`, `RemoteClose(U8 reason)`, `Timeout`, `ConnectTimeout`, `Denied(DenyReason)`, `ServerShutdown`.

## Single-Owner Rule

`RudpServer`, `RudpClient`, `ServerCore`, and `ClientCore` are **not thread-safe**. Hold each instance in exactly one owner coroutine and call its methods from that coroutine only. The library never spawns coroutines and never invokes user callbacks; events are collected via `Poll` / `TakeEvents`. `RudpServer`/`RudpClient` are thin blocking-with-timeout drivers around the Sans-IO cores; `ServerCore`/`ClientCore` are deterministic and testable without sockets using `LinkSim`.

## Known Limitations

- **No encryption or payload authentication**: the handshake cookie is only an HMAC-SHA256 anti-spoofing/amplification defense; payloads are sent in cleartext and are not authenticated.
- **No full congestion control**: only `maxPacketsPerUpdate` per tick and the outbound/inbound token buckets are applied; there is no AIMD/cwnd/loss-based rate adaptation.
- **No message fragmentation**: a single application message must be `<= maxDatagramBytes - 22` bytes (default 1178); larger messages return `TooLarge`.
- **Channel layout must match**: both endpoints must use identical `channels` and `protocolId`; mismatch is denied during handshake via `ChannelLayoutHash`.
- **Blocking + timeout socket model**: `std.net` UDP sockets are blocking with an explicit read timeout (`SetReadTimeout(Duration)`); `Poll` waits at least 1 ms to drain after the first packet. Timeouts and would-block results end the poll batch without incrementing `recvErrors`; genuine socket errors still increment `recvErrors`.
- **Oversized datagram handling**: sockets reuse a preallocated 65535-byte receive buffer so any IPv4 or IPv6 UDP datagram is observed in full; packets larger than `maxDatagramBytes` are dropped and counted in `droppedMalformed` consistently on Unix and Windows (Windows `RecvFrom` returns `WSAEMSGSIZE` instead of truncating when the buffer is too small).
- **IPv4/IPv6**: hosts are resolved with `std.net.Resolve` (IPv4 preferred for dual-stack hostnames); bind/connect accept both IPv4 literals and IPv6 literals such as `::1`.
- **Zero-byte datagrams**: an empty UDP datagram is received as a 0-byte packet and dropped as malformed by the cores without being confused with a timeout.
- **Math/formatting note**: quantization does not use `core.math.Sqrt` (upstream #28); tests avoid `F64.ToString()` exponent formatting issues on Linux (upstream #27).

## Performance

Measured on Apple Silicon (`aarch64-macos`) with `Lin 0.22.0-rc.1` (`lin bench . --samples 5 --time 200ms`):

| Benchmark | `0.1.9` | `0.1.10` | Speedup | Throughput (`0.1.10`) | B/op / allocs (`0.1.10`) |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchPeerBuildOutgoing64Reliable` | `34.0 us` (`14.6 KB / 42a`) | `11.9 us` | **2.86x** | `512.3 MB/s` | `11.1 KB / 30a` |
| `BenchCoreRoundTrip1000Msgs` | `2.0 ms` (`614.0 KB / 6726a`) | `950.2 us` | **2.10x** | `2.0 MB/s` | `564.7 KB / 6504a` |
| `BenchWireEncodePayload10x100B` | `1.3 us` (`713.3 MB/s`) | `1.0 us` | **1.30x** | `934.0 MB/s` | `1.3 KB / 2a` |
| `BenchWireDecodePayload10x100B` | `2.8 us` (`3.1 KB / 22a`) | `2.7 us` | **1.04x** | `352.3 MB/s` | `2.0 KB / 22a` |

The UDP drivers reuse a single preallocated 65535-byte receive buffer per socket and send `List[U8]` payloads via `Slice[U8]` without String intermediate copies.

## Roadmap (0.2)

- Message fragmentation/reassembly (`FRAGMENT` type, up to 256 fragments).
- Encrypted channel (X25519 handshake, ChaCha20-Poly1305 payload, nonce = `connId || seq`, using the in-house `crypto` package).
- Congestion control (loss-based AIMD send rate).
- Bit-level `BitWriter`/`BitReader` and snapshot delta compression.

## Testing & Benchmarks

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

## License

Apache-2.0. See [LICENSE](LICENSE).
