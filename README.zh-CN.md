# rudp

[English](README.md) | 简体中文

纯 Lin 实现的可靠 UDP 会话层，面向实时游戏、遥测与协同同步场景：包含无状态 Cookie 握手、包确认（ACK）、四种投递通道、RTT/RTO 估算、保活与超时检测、令牌桶限速、量化辅助工具以及确定性网络链路模拟器。

## 安装

```toml
[dependencies]
"lin-community/rudp" = "0.1.10"
```

```bash
lin add lin-community/rudp
```

要求 Lin `>=0.22.0`。唯一运行期依赖为 `lin-community/bytes >=0.3.1`（HMAC-SHA256 已迁移至标准库 `std.crypto`，不含本地 path 依赖）。`0.1.8` 新增单遍 `CollectDueInto`/`ProcessAck`、零分配 `ReceiveInto`、栈上通道标志与无溢出减法边界校验优化。

## 快速开始

### 服务端（单所有者游戏循环）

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
						.Connected(connId) => Println("connected " + (connId as I64).ToString())
						.Message(connId, channel, data) => {
							match server.Send(connId, channel, data) {
								.Ok(_) => {}
								.Err(e) => Println(e.ToString())
							}
						}
						.Disconnected(connId, _) => Println("disconnected " + (connId as I64).ToString())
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

### 客户端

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
						.Message(_, _, data) => Println("echo len=" + data.Len().ToString())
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

`Poll(timeoutMs)` 会最多等待 `timeoutMs` 以接收首个数据报（最小 1 ms），随后最多再批量排出 `recvBatchMax` 个数据报，且收到首包后最多额外等待 1 ms。`Poll(0)` 等价于 `Poll(1)`，适合在固定帧率循环中每帧调用。驱动层不会创建协程，也不会触发回调，所有事件均通过 `Poll` 返回。

## 通道

通道索引范围为 `0..channels.Len()-1`，通讯双方的通道布局必须一致（握手阶段通过 `ChannelLayoutHash` 校验）。

| 类型 | 线字节 | `IsReliable` | 投递语义 |
| :--- | :---: | :---: | :--- |
| `Unreliable` | 0 | 否 | 尽力投递，可能乱序、丢包或重复 |
| `UnreliableSequenced` | 1 | 否 | 尽力投递，丢弃比该通道最新包序号更旧的包 |
| `ReliableOrdered` | 2 | 是 | 精确一次投递，严格按 `msgId` 保序 |
| `ReliableUnordered` | 3 | 是 | 至少一次去重投递，不保证顺序 |

可靠通道拥有 256 条在途消息窗口以及有界积压队列（`maxPendingReliable`，默认 1024）。

## 线协议格式

所有多字节整数均采用大端序（网络字节序）。包类型字节的低 7 位表示包类型，`0x80` 为 `ACK_PRESENT` 标志位（仅用于已连接报文）。

| 类型 | 值 | 方向 | 总长度（字节） |
| :--- | :---: | :---: | :--- |
| `CONNECT_REQUEST` | 1 | C→S | 固定 128 |
| `CHALLENGE` | 2 | S→C | 固定 37 |
| `CHALLENGE_RESPONSE` | 3 | C→S | 固定 128 |
| `CONNECT_ACCEPT` | 4 | S→C | 固定 21 |
| `CONNECT_DENY` | 5 | S→C | 固定 14 |
| `PAYLOAD` | 6 | 双向 | 17 + 记录，且 `<= maxDatagramBytes` |
| `KEEPALIVE` | 7 | 双向 | 固定 17 |
| `DISCONNECT` | 8 | 双向 | 固定 18 |

字节布局（`off` 表示字节偏移）：

```text
公共前缀：off0 protocolId U32 | off4 type U8

CONNECT_REQUEST (128): off5 version U8 (=1) | off6 clientNonce U64 | off14 channelLayoutHash U32 | off18..127 零填充
CHALLENGE (37): off5 clientNonce U64 | off13 issuedAtMs U64 | off21..36 cookie[16]
CHALLENGE_RESPONSE (128): off5 clientNonce U64 | off13 issuedAtMs U64 | off21..36 cookie[16] | off37..127 零填充
CONNECT_ACCEPT (21): off5 clientNonce U64 | off13 connId U32 | off17 maxDatagramBytes U16 | off19 reserved U16 (=0)
CONNECT_DENY (14): off5 clientNonce U64 | off13 reason U8 (1 ServerFull, 2 VersionMismatch, 3 ChannelMismatch, 4 Refused)

已连接头部 (17): off5 connId U32 | off9 seq U16 | off11 ack U16 | off13 ackBits U32
KEEPALIVE = 头部
DISCONNECT = 头部 + off17 reason U8
PAYLOAD = 头部 + 1..maxMessagesPerPacket 条记录：
  channel U8 | [msgId U16 -- 仅在该通道 IsReliable 时存在] | len U16 | data[len]
```

握手请求（`CONNECT_REQUEST` / `CHALLENGE_RESPONSE`）填充至 128 字节以防止放大攻击：服务端回复（37/21/14 字节）始终小于请求本身。

解码器契约：`type = buf[4] & 0x7F`，`ackPresent = (buf[4] & 0x80) != 0`。握手类型 `1..5` 若置位 `0x80` 视为畸形包；已连接类型 `6..8` 若未置位 `0x80` 则以 `hasAck = false` 解码（允许接收，但本实现发送时始终置位）。任何畸形输入（长度不符、非零填充、未知类型、截断记录、通道越界、零条或过多记录、记录长度超出剩余字节）均返回 `RudpError{ kind: .Io; message: "malformed: <reason>" }`；核心状态机会计数并丢弃，不向用户抛出错误。

底层编解码类型与函数（`WirePacket`、`MessageRecord`、`ConnHeader`、`EncodePacket`、`DecodePacket`、`PeekProtocolId`）目前为公开导出以便测试与工具复用，但暂不承诺其 API 稳定性。

## 配置选项

`RudpOptions.Default()` 的默认值与校验范围（`Validate()` 在出错时返回 `InvalidConfig` 并指明非法字段）：

| 字段 | 默认值 | 范围 / 规则 |
| :--- | :---: | :--- |
| `protocolId` | `0x4C494E31` (`"LIN1"`) | 应用自定义 U32，两端必须一致 |
| `channels` | `[ReliableOrdered, Unreliable]` | 1..16 项 |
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

`MaxMessageBytes() = maxDatagramBytes - 22`（17 字节包头 + 最坏 5 字节记录头，默认 1178）。`ChannelLayoutHash()` 是按顺序对 `ChannelKind.ToByte()` 计算的 FNV-1a 32 位哈希。

## 事件顺序保证

- 对同一 `connId`，`Connected(connId)` 一定先于任何 `Message(connId, ...)` 发出。
- 发出 `Disconnected(connId, ...)` 之后，不会再发出该 `connId` 的任何事件。
- 在 `ReliableOrdered` 通道上，投递消息严格遵循发送顺序。
- `Disconnected` 原因包括：`LocalClose`、`RemoteClose(U8 reason)`、`Timeout`、`ConnectTimeout`、`Denied(DenyReason)`、`ServerShutdown`。

## 单所有者模型

`RudpServer`、`RudpClient`、`ServerCore` 与 `ClientCore` **不是线程安全的**。每个实例必须由唯一所有者协程持有并调用其方法。本库从不创建协程，也不触发用户回调；所有事件均通过 `Poll` / `TakeEvents` 获取。`RudpServer` / `RudpClient` 是围绕 Sans-IO 核心的带超时阻塞驱动层；`ServerCore` / `ClientCore` 则可配合 `LinkSim` 在无套接字环境下进行确定性测试。

## 已知限制

- **无加密与载荷认证**：握手 Cookie 仅基于 HMAC-SHA256 防御地址伪造与放大攻击；业务载荷以明文传输且不做完整性认证。
- **无完整拥塞控制**：仅在每次 `Update` 时限制 `maxPacketsPerUpdate` 并施加出入站令牌桶限速，未实现 AIMD / `cwnd` / 基于丢包的速率自适应。
- **不支持消息分片**：单条应用消息长度必须 `<= maxDatagramBytes - 22` 字节（默认 1178）；超长消息返回 `TooLarge`。
- **通道布局必须一致**：通信双方必须使用相同的 `channels` 与 `protocolId`，不匹配时握手阶段通过 `ChannelLayoutHash` 拒绝。
- **带超时阻塞套接字模型**：`std.net` UDP 套接字采用阻塞并设置读超时（`SetReadTimeout(Duration)`）的方式；收到首包后 `Poll` 至少等待 1 ms 以排出后续报文。超时与 would-block 会结束本轮批处理而不增加 `recvErrors`；真正的套接字错误仍会递增 `recvErrors`。
- **超大报文处理**：每个套接字复用预分配的 65535 字节接收缓冲区以完整观测任意 IPv4/IPv6 UDP 数据报；超出 `maxDatagramBytes` 的报文会在 Unix 与 Windows 上一致丢弃并计入 `droppedMalformed`。
- **IPv4/IPv6**：主机名通过 `std.net.Resolve` 解析（双栈主机名优先 IPv4）；绑定与连接均支持 IPv4 与 IPv6 字面量（例如 `::1`）。
- **零字节数据报**：空 UDP 数据报会被接收为 0 字节包并被核心作为畸形包丢弃，不会与超时混淆。
- **数学与格式化说明**：量化工具不使用 `core.math.Sqrt`；测试规避了 `F64.ToString()` 在 Linux 上的指数格式差异。

## 示例

可运行的游戏状态同步示例位于 [examples/game_sync.lin](examples/game_sync.lin)，演示如何使用 Sans-IO 核心（`ServerCore` / `ClientCore`）、确定性网络模拟器（`LinkSim`）以及位置/角度量化工具（`QuantizeRange`、`DequantizeRange`、`QuantizeAngle`、`DequantizeAngle`）在丢包与抖动环境下同时发送可靠事件与不可靠位置快照。

## 路线图

- 消息分片与重组（`FRAGMENT` 类型，最多 256 片）。
- 加密通道（X25519 握手与 ChaCha20-Poly1305 载荷加密）。
- 拥塞控制（基于丢包的 AIMD 发送速率自适应）。
- 位级 `BitWriter` / `BitReader` 与快照增量压缩。

## 测试与基准测试

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

性能基准（Apple Silicon `aarch64-macos`，`Lin 0.22.0-rc.1`，`lin bench . --samples 5 --time 200ms`）：

| 基准项 | `0.1.9` | `0.1.10` | 加速比 | 吞吐（`0.1.10`） | 内存 / 分配（`0.1.10`） |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchPeerBuildOutgoing64Reliable` | `34.0 us`（`14.6 KB / 42a`） | `11.9 us` | **2.86x** | `512.3 MB/s` | `11.1 KB / 30a` |
| `BenchCoreRoundTrip1000Msgs` | `2.0 ms`（`614.0 KB / 6726a`） | `950.2 us` | **2.10x** | `2.0 MB/s` | `564.7 KB / 6504a` |
| `BenchWireEncodePayload10x100B` | `1.3 us`（`713.3 MB/s`） | `1.0 us` | **1.30x** | `934.0 MB/s` | `1.3 KB / 2a` |
| `BenchWireDecodePayload10x100B` | `2.8 us`（`3.1 KB / 22a`） | `2.7 us` | **1.04x** | `352.3 MB/s` | `2.0 KB / 22a` |

## 许可证

Apache-2.0。详见 [LICENSE](LICENSE)。
