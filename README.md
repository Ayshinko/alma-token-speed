# alma-token-speed

**Live tokens-per-second for [Alma](https://alma.now) desktop.**
A status chip in the chat composer that shows the local model's *actual decode
speed while it is still generating*, plus a calibrated per-turn average, TTFT,
and cumulative output count.

It reads the local inference engine's own counters (Strata `/metrics`), so no
token estimation is involved: the numbers are the engine's authoritative
output-token / decode-time ledger.

| What | How |
|---|---|
| Live tok/s | `live.tok_s` while `live.state` is generating; em-dash style fallback to the last request's `decode_tok_s` when idle |
| Turn average | Deltas of `totals.output_tokens` / `totals.decode_ms` across `chat.message.willSend` → `chat.message.didReceive`; recalibrated with one extra poll at receive time |
| Tool-time exclusion | Free: the engine only decodes while generating, so tool wall time never enters `decode_ms` |
| TTFT | `requests[0].first_engine_token_s` |
| Engine restart safety | Totals monotonicity check re-aligns all baselines when the engine resets its counters |
| Offline handling | Stale totals are never trusted for calibration; reset is refused while offline |

The chip:

- Generating: `⚡ 159.4 tok/s`
- Idle: `⚡ idle · last 188.9`
- Prefill/busy without a rate yet: `⚡ busy · prefill`
- Engine unreachable: `⚡ offline`

Tooltip carries state/phase, live and last-request speeds, TTFT, turn average,
cumulative output, GPU utilization, poll time and the last error. Clicking the
chip runs **Token Speed: turn report**; a second command **Token Speed: reset
cumulative output** zeroes the counter at the current engine total.

## Install

- Marketplace: Settings → Plugins (once listed in the official registry).
- Or by URL: Settings → Plugins → Install → GitHub URL →
  `https://github.com/Ayshinko/alma-token-speed`.

The plugin needs no dependencies (plain JSON Schema, zero `npm install`) and
one permission: `network:localhost` — it only ever talks to the local engine.

## Requirements

- Alma desktop with the plugin SDK (`createStatusBarItem`, lifecycle hooks).
- A local Strata engine serving `/metrics` (default `http://127.0.0.1:8080/metrics`).
  With a remote model, or no engine running, the chip shows `—`/`offline`.

## Settings

| Key | Default | What |
|---|---|---|
| `metricsUrl` | `http://127.0.0.1:8080/metrics` | Strata `/metrics` endpoint (localhost only) |
| `pollMs` | `1000` | Poll interval, 500–10000 ms |

## Lineage

A port of the measurement idea from my other two plugins:
[pi-token-speed](https://github.com/Ayshinko/pi-token-speed) /
[hermes-token-speed](https://github.com/Ayshinko/hermes-token-speed) (Hermes desktop,
renderer event stream) and
[orca-strata-tps](https://github.com/Ayshinko/orca-strata-tps) (Orca status bar,
Strata `/metrics` polling). Same goal — honest live TPS — three different hosts.

## 中文说明

给 Alma 桌面版的实时 tok/s 芯片：数据来自本地 Strata 引擎的 `/metrics`，
生成时显示实时解码速度，空闲显示上一个请求的速度；回合平均用引擎自己的
output_tokens/decode_ms 账本在消息收发之间做差值校准（不用正则估 token），
工具执行时间天然剔除。还带 TTFT、累计输出、GPU 占用（tooltip）。点击芯片出
turn report，另有 reset 命令。设置项：metricsUrl、pollMs。只访问 localhost，
零依赖。引擎重启会自动重对齐基线，离线时不会用陈旧数据污染校准。

## License

MIT — see [LICENSE](LICENSE). Alma and Strata are trademarks of their respective owners.