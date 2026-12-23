# cdp

纯 Lin 实现的 Chrome DevTools Protocol（CDP）客户端，支持环回 HTTP Target 发现（`/json/list`）与 WebSocket JSON-RPC 通信，基于 [`ws`](https://github.com/lin-community/ws) 与 [`grove`](https://github.com/lin-community/grove) 构建。

- 100% 纯 Lin（无 `std.ffi`、`@Extern`、`@Link`、`unsafe`，零外部 Chrome / Node 绑定）。
- Sans-IO 核心层（`src/codec.lin`）可在全目标（含 `wasm32` / `js`）编译与测试。
- 网络客户端层（`src/client.lin`）隔离在 `@file:When(BuildTarget.HAS_NET && BuildTarget.HAS_THREADS)` 之后。

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/cdp" = ">=0.1.0"
```

随后执行 `lin fetch .`。要求 Lin `>=0.20.0`（已在 [linlang-dev/lin](https://github.com/linlang-dev/lin) `0.20.2` 验证）。

## 快速开始

```lin
import cdp

pub fun Example() {
	let targets = match cdp.DiscoverTargets("http://127.0.0.1:9222") {
		.Ok(ts) => ts
		.Err(e) => {
			println(e.ToString())
			return
		}
	}
	if targets.Len() == 0 { return }

	let limits = cdp.CdpLimits.Default()
	let client = match cdp.CdpClient.Connect(targets[0].webSocketDebuggerUrl, limits) {
		.Ok(c) => c
		.Err(e) => {
			println(e.ToString())
			return
		}
	}
	defer client.Close()

	_ = client.Navigate("https://example.com")
	_ = client.Evaluate("document.title")
	_ = client.CaptureScreenshot()
}
```

### Sans-IO 编解码与 URL 校验

```lin
import cdp

pub fun CodecExample() {
	let _ = cdp.ValidateWsDebuggerUrl("ws://127.0.0.1:9222/devtools/page/1", false)
	let req = cdp.CdpRequest{
		id: 1
		method: "Page.navigate"
		paramsJson: "{\"url\":\"https://example.com\"}"
	}
	let wire = cdp.EncodeCommand(req)
	let msg = cdp.ParseIncoming("{\"id\":1,\"result\":{\"frameId\":\"F1\"}}", cdp.CdpLimits.Default())
	_ = wire
	_ = msg
}
```

## 公开 API

- **类型与错误**：`CdpErrorKind`（`InvalidUrl`、`Protocol`、`Transport`、`Timeout`、`RemoteError`、`LimitExceeded`、`Closed`）、`CdpError`、`CdpLimits`、`TargetInfo`、`CdpRequest`、`CdpResponse`、`CdpEvent`、`CdpMessage`
- **Sans-IO（全目标）**：`EncodeCommand(req)`、`ParseIncoming(raw, limits)`、`ValidateWsDebuggerUrl(rawUrl, allowRemote)`、`ValidateHttpBaseUrl(rawUrl)`、`ParseTargetsJson(raw, maxBytes)`
- **网络客户端（`HAS_NET && HAS_THREADS`）**：`DiscoverTargets(httpBaseUrl)`、`CdpClient.Connect(wsUrl, limits)`、`Send(self, method, paramsJson)`、`Navigate(self, url)`、`Evaluate(self, expression)`、`CaptureScreenshot(self)`、`DrainEvents(self)`、`Close(self)`

## 安全默认策略

- `CdpClient.Connect` 默认以 `allowRemote = false` 调用 `ValidateWsDebuggerUrl`，仅放行 `ws://127.0.0.1:<port>/...` 与 `ws://localhost:<port>/...`。
- 无论 `allowRemote` 取值如何，均严格拒绝 CRLF、控制字节、空白、`userinfo@`、`#fragment`、反斜杠与非 `ws://` scheme。
- `DiscoverTargets` 禁用重定向（`followRedirects: false`），并限制响应体上限为 16 MiB。
- `CdpLimits` 在 WebSocket 帧层与 JSON 解析前双重强制 `maxMessageBytes`（默认 16 MiB）。
- `EncodeCommand` 严格校验 `paramsJson` 为无重复键 JSON 对象，并对 `method` / `sessionId` 做 `std.json.EscapeString` 转义。

## 性能基线

在 `lin 0.20.2`（`aarch64-macos`）下执行 `lin bench . --samples 5 --time 200ms` 实测：

| 基准项 | 中位数 | 均值 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: |
| `BenchEncodeCdpCommand` | 9.7 us | 10.9 us | 921 B | 7 |
| `BenchParseCdpResponse` | 16.0 us | 17.2 us | 1.8 KB | 11 |
| `BenchParseCdpEvent` | 16.4 us | 17.7 us | 1.8 KB | 12 |
| `BenchValidateDebuggerUrl` | 1.8 us | 2.1 us | 0 B | 0 |

## 已知限制

- `CdpClient.Send` 通过 `Channel[Bool](1)` 互斥锁在单连接上串行化请求/响应；等待响应期间收到的 `CdpEvent` 通知缓存在受限队列（上限 `maxPendingCalls`）中，可通过 `DrainEvents()` 取出。
- `CdpClient.Connect` 出于安全默认仅允许环回 `ws://` 端点（`allowRemote = false`）；如需远程连接请在本地建立安全隧道。
- 在 `Lin 0.20.2` 下对 `grove.http` 使用显式别名 `import grove.http as ghttp` 以规避与 `std.http` 的默认别名冲突（`#ISSUE-058`）。
- `ws.Conn.maxFrameBytes` 限制单帧载荷，`ParseIncoming` 同时对重组后的完整文本消息强制检查 `limits.maxMessageBytes`。

## 开发与验证

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```

集成测试均运行在进程内环回 Mock HTTP + WebSocket 服务器之上，零外部 Chrome 依赖。

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
