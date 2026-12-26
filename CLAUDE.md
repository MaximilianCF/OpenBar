# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

AGENTS.md (imported above) holds the workflow, the everyday commands and the repository invariants. What follows only adds to it.

## More commands

Run these from `work/`, the Go module root (module name `candle`; OpenBar was called Candle up to 0.6.1):

```sh
go run .                                         # run the app
go vet ./...                                     # the only linter CI runs
go test -count=1 -run '^TestName$' .             # one test; most UI and app tests are in the root package
CANDLE_SHOTS=/some/dir go test -run '^TestName$' .   # tests that support it also write PNGs of the screen

# Regenerate docs/pine-compatibility.md after adding or changing a Pine builtin (a test compares them)
go test ./pine -run TestCompatibilityDoc -update-compat

# Live feeds, needing the network
CANDLE_LIVE=1 go test -run TestLive .
CANDLE_LIVE=1 go test -run TestExchangesLive ./market

go run ./cmd/probe binance -symbol BTCUSDT -interval 1m   # check a real feed's history and stream
go run ./cmd/stratcheck -file indicators/strat_trend.pine -symbol BTCUSDT -interval 4h   # backtest a shipped strategy

# Cross-compile check, as CI does for darwin/arm64, darwin/amd64, windows/amd64 and linux/amd64
GOOS=windows GOARCH=amd64 go build -o /dev/null .
```

## Architecture

The app is one large `package main` in `work/`, over libraries that know nothing of the UI:

- `market`: quote and exchange APIs behind one `Feed` interface (`Klines`, `Stream`, `Symbols`, `Watch`).
- `pine`: the Pine Script compiler and bar-by-bar runtime.
- `trading`: signed private exchange requests that place real orders. `exness` holds the request signing `market` and `trading` share.
- `deriv`: pure functions over derivatives data. `secret`: the system credential store. `lang`: translations.
- `signalbot`: a Telegram bot. Its `main` is `signalbot_main.go`, built from the root package with `-tags signalbot`, which replaces `main.go`.

### Application state and threads

- `application` (`app.go`) is the whole state and belongs to the main thread. Background work starts with `a.spawn` and hands its results back with `a.post`; it never touches the state directly. HTTP handlers use `a.callMain`.
- `application` embeds `*chartWindow` (`windows.go`) and `*cell` (`cell.go`), so `a.bars`, `a.view` or `a.cells` mean whichever chart or window is being built, drawn or handled. To act on another one, use `a.on(cell, fn)` or `a.in(window, fn)`. A field added to `application` with the same name as a `cell` field shadows it, making every chart share one value (`TestApplicationShadowsNoCellField` catches this).
- `cell.gen` counts symbol and interval switches: an async answer that carries an older `gen` must be dropped.
- `a.post` runs on the main window, not the front one. Orders and strategy alerts follow the main window's active chart only.
- `main.go` wires in everything from the OS (dialogs, clipboard, notifications, vault, windows) as function fields on `application`. Tests leave them stubbed, so new OS access should go the same way.

### From a symbol to bars on the chart

A symbol's prefix or suffix chooses its source (`CME:NQ`, `SSE:600795`, `BYBIT:ETHUSDT`, `BTCUSDT.P`; bare names are Binance spot). In `app.go`, `feedOf` maps symbol to feed, `barFeedOf` applies the settings (session, price adjustment), and `barFeed` adds the on-disk cache (`kline_cache.go`) and the intraday view. Cells showing the same market share one `sharedFeed`.

A new non-crypto source needs at least a `market.IsX` test, a case in `feedOf` and one in `byFeed` (which groups watchlist quotes). Crypto exchanges are entries in `market.Exchanges`. Any new HTTP client on `application` also has to be stubbed in `testAppFrom` (`view_test.go`).

Optional abilities such as trades, order book, open interest and liquidations are small interfaces found by type assertion or through `a.tradesOf`, `a.booksOf`, `a.derivsOf` and `a.liqsOf`.

### Indicators and Pine

Every indicator is an `indKind` (`indicator.go`), worked out by one of three things: a Go `calc`, a `liveKind` for data other than bars, or a compiled `pine.Script`. Shipped scripts are embedded from `work/indicators/*.pine` (`scripts.go`). The user's own scripts are read from the indicators folder beside the settings, polled while the app runs (`custom.go`).

The Pine runtime keeps values per bar, so a live tick reruns only the newest bar. That result must equal a full run. `request.security` data comes from `security_feed.go`.

### Settings and secrets

`settings.go` stores the setup as JSON in the user config folder; settings files from older versions must still load (see `parseSettings`). Credentials go in the `vault`, not the JSON. A new setting that is a credential or belongs to one machine must be added to `machineOwn` (`bundle.go`), or it leaks into exports and the sync folder.

### Local API and MCP

An opt-in server on `127.0.0.1:19836` offers a JSON API (`agent_api.go`) and an MCP endpoint at `/mcp` (`mcp.go`). Add an MCP tool by appending to `mcpTools` in an `init`.

## Conventions

- UI strings are written in Chinese in the code and are the translation keys. When one Chinese word needs two English ones, add a context after a bar: `lang.T("坐标|画线")`. English entries may go in any `work/lang/en_*.go`.
- UI tests find controls by their Chinese text: `click(t, tt, "切换周期")`, with `tt := newTester(testApp(), false)`.
- In tests `a.post` runs at once and `a.spawn` drops the work. A test of async loading has to replace both.
- A file ported from another project says `Ported from <URL>` and needs a matching `tools/ported/*/SOURCE` and license; then run `go run tools/licenses.go` from the repository root.
- `CHANGELOG.md` is in Chinese, and a release build stops if its version has no section there.
- A change in product capabilities is reflected in `README.md`, `README.zh-CN.md`, `docs/index.html`, `docs/zh.html`, `docs/llms.txt` and `docs/sitemap.xml`. GitHub Pages serves `docs/` from `main` with no build step.
