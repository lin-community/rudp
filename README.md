# rudp

Pure-Lin reliable UDP session layer for real-time games, telemetry, and collaborative sync: stateless-cookie handshake, packet ACKs, four delivery channels, RTT/RTO, keepalive/timeout, token-bucket rate limiting, quantization helpers, and a deterministic link simulator.

## Installation

```bash
lin add lin-community/rudp
```

Requires Lin `>=0.19.2`. Runtime dependencies are `lin-community/bytes` and `lin-community/hmac` (registry only, no path dependencies).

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
| `maxMessagesPerPacket` | 64 | `[1, 255]` (wire decoder caps at 64) |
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

- **IPv4 only**: `std.net` exposes only IPv4 (`SockAddrIn`); hosts are resolved via `std.net.ResolveHost` and IPv6 literals are not supported.
- **No encryption or payload authentication**: the handshake cookie is only an HMAC-SHA256 anti-spoofing/amplification defense; payloads are sent in cleartext and are not authenticated.
- **No full congestion control**: only `maxPacketsPerUpdate` per tick and the outbound/inbound token buckets are applied; there is no AIMD/cwnd/loss-based rate adaptation.
- **No message fragmentation**: a single application message must be `<= maxDatagramBytes - 22` bytes (default 1178); larger messages return `TooLarge`.
- **Channel layout must match**: both endpoints must use identical `channels` and `protocolId`; mismatch is denied during handshake via `ChannelLayoutHash`.
- **Blocking + timeout socket model**: `std.net` is blocking; `Poll` waits at least 1 ms to drain after the first packet, and `UdpSocket.RecvFrom` cannot distinguish timeout from error (both return `Err("udp recvfrom failed")`; counted as `recvErrors`, upstream lin issue #30). Set read timeout is always at least 1 ms (`SetReadTimeoutMs(0)` would block forever).
- **Datagram truncation**: `RecvFrom(maxDatagramBytes + 1)` is used so oversize datagrams are detected and counted as malformed when received with more bytes than `maxDatagramBytes`.
- **Math/formatting note**: quantization does not use `core.math.Sqrt` (upstream #28); tests avoid `F64.ToString()` exponent formatting issues on Linux (upstream #27).
- **Temporary varint shim**: until `bytes 0.3.0` is published, the package pins registry baseline `bytes >=0.2.0` and keeps `src/varint_shim.lin` internally with the V-1 varint API/behavior; it will be removed after `bytes 0.3.0` is available.

## Performance

Measured with `lin bench src --samples 5 --format md` on `lin 0.19.2 | aarch64-macos`, machine `Mac18,5` (Apple arm64, macOS 27.3):

| Benchmark | Median | +/- | Mean | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchWireEncodePayload10x100B` | 29.1 us | 8.3% | 30.0 us | 32.7 MB/s | 4.1 KB | 11 |
| `BenchWireDecodePayload10x100B` | 73.3 us | 6.9% | 75.4 us | 13.0 MB/s | 3.8 KB | 74 |
| `BenchPeerBuildOutgoing64Reliable` | 335.6 us | 11.4% | 355.5 us | 18.2 MB/s | 39.4 KB | 152 |
| `BenchCoreRoundTrip1000Msgs` | 19.9 ms | 8.1% | 20.6 ms | 0.1 MB/s | 1.3 MB | 19226 |

## Roadmap (0.2)

- Message fragmentation/reassembly (`FRAGMENT` type, up to 256 fragments).
- Encrypted channel (X25519 handshake, ChaCha20-Poly1305 payload, nonce = `connId || seq`, using the in-house `crypto` package).
- Congestion control (loss-based AIMD send rate).
- IPv6 support once `std.net` supports it.
- Bit-level `BitWriter`/`BitReader` and snapshot delta compression.

## Testing & Benchmarks

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
lin bench src --samples 5 --format md
```

## License

Apache-2.0. See [LICENSE](LICENSE).
