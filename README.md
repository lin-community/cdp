# cdp

English | [简体中文](README.zh-CN.md)

Pure-Lin Chrome DevTools Protocol (CDP) client with loopback HTTP target discovery (`/json/list`), WebSocket JSON-RPC messaging, out-of-order `CdpMultiplexer` pipelining, and `wss://` TLS URL support, built on top of [`ws`](https://github.com/lin-community/ws) and [`grove`](https://github.com/lin-community/grove).

- 100% pure Lin (zero `std.ffi`, `@Extern`, `@Link`, `unsafe`, or external Chrome/Node binaries).
- Sans-IO core (`src/codec.lin`) compiles and tests on all targets including `wasm32` / `js`.
- Networked client (`src/client.lin`) gated behind `@file:When(BuildTarget.HAS_NET && BuildTarget.HAS_THREADS)`.

## Installation

Add `cdp` to your `lin.toml`:

```toml
[dependencies]
"lin-community/cdp" = "^0.1.5"
```

Then run `lin fetch .`. Requires Lin `>=0.22.0-rc.1` ([linlang-dev/lin](https://github.com/linlang-dev/lin)).

## Quick Start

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

### Sans-IO Codec & URL Validation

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

## Public API

- **Types & errors**: `CdpErrorKind` (`InvalidUrl`, `Protocol`, `Transport`, `Timeout`, `RemoteError`, `LimitExceeded`, `Closed`), `CdpError`, `CdpLimits`, `TargetInfo`, `CdpRequest`, `CdpResponse`, `CdpEvent`, `CdpMessage`, `CdpConnectConfig`
- **Sans-IO (all targets)**: `EncodeCommand(req)`, `ParseIncoming(raw, limits)`, `ValidateWsDebuggerUrl(rawUrl, allowRemote)`, `IsTlsWsUrl(rawUrl)`, `ValidateWssDebuggerUrl(rawUrl, allowRemote)`, `ValidateDebuggerUrl(rawUrl, allowRemote, allowWss)`, `ValidateHttpBaseUrl(rawUrl)`, `ParseTargetsJson(raw, maxBytes)`
- **Pipelined Multiplexer (Sans-IO)**: `MAX_EVENT_HANDLERS`, `CdpEventHandler`, `CdpMultiplexer` (`New`, `PendingCount`, `RegisterCall`, `OnEvent`, `OffEvent`, `CancelPending`, `FeedFrame`, `DrainUnmatchedEvents`)
- **Transport (`HAS_NET && HAS_THREADS`)**: `DiscoverTargets(httpBaseUrl)`, `CdpClient.Connect(wsUrl, limits)`, `CdpClient.ConnectWithConfig(cfg)`, `Send(self, method, paramsJson)`, `Navigate(self, url)`, `Evaluate(self, expression)`, `CaptureScreenshot(self)`, `DrainEvents(self)`, `Close(self)`

## Security & Defaults

- `CdpClient.Connect` calls `ValidateWsDebuggerUrl(wsUrl, false)`, allowing **only** `ws://127.0.0.1:<port>/...` or `ws://localhost:<port>/...` by default.
- Opt into `wss://` TLS endpoints (and optional remote hosts / custom `tlsServerName`) explicitly via `CdpClient.ConnectWithConfig(CdpConnectConfig{ ..., allowWss: true })`.
- CRLF, control bytes, whitespace, `userinfo@`, `#fragment`, backslashes, and unsupported schemes are always rejected even when `allowRemote == true`.
- `DiscoverTargets` disables HTTP redirects (`followRedirects: false`) and caps response size at 16 MiB.
- `CdpLimits` enforces `maxMessageBytes` (default 16 MiB) before JSON parsing and at the WebSocket frame layer.
- `EncodeCommand` validates `paramsJson` as a strict JSON object with no duplicate keys and escapes `method` / `sessionId` via `std.json.EscapeString`.

## Performance Baselines

Measured with `lin bench --opt speed --samples 5 --time 200ms .` (`Lin 0.22.0-rc.1`, `aarch64-macos`):

| Benchmark | Before (`0.1.4`) | After (`0.1.5`) | Speedup | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchEncodeCdpCommand` | 1.6 us | 1.4 us | 1.14x | 903 B | 6 |
| `BenchParseCdpResponse` | 3.8 us | 3.4 us | 1.12x | 1.8 KB | 11 |
| `BenchParseCdpEvent` | 4.2 us | 3.8 us | 1.11x | 1.8 KB | 12 |
| `BenchValidateDebuggerUrl` | 257.1 ns | 132.7 ns | 1.94x | 0 B | 0 |

## Known Limitations

- `CdpClient.Send` serializes one in-flight request/response per connection under its `Channel[Bool](1)` mutex; interleaved `CdpEvent` notifications are captured in a bounded queue (`maxPendingCalls`) and retrieved via `DrainEvents()`. For concurrent out-of-order JSON-RPC pipelining and event subscriptions, use the Sans-IO `CdpMultiplexer`.
- `CdpClient.Connect` defaults to loopback `ws://` (`allowRemote = false`, `allowWss = false`); use `CdpClient.ConnectWithConfig` for verified `wss://` TLS endpoints.
- `ws.Conn.maxFrameBytes` limits individual frame payloads while `ParseIncoming` enforces `limits.maxMessageBytes` on reassembled text messages.

## Development & Verification

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```

All integration tests run against an in-process loopback mock HTTP + WebSocket server with zero external Chrome dependency.

## License

Apache-2.0 — see [LICENSE](LICENSE).
