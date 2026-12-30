# cofiswarm-backend-mlx

Go library that implements Cofiswarm’s `InferenceBackend` contract against a local [`mlx_lm.server`](https://github.com/ml-explore/mlx-lm) instance (OpenAI-compatible streaming chat completions).

**[Part of Cofiswarm](https://keepdevops.github.io/cofiswarm-desktop/).**  
Author: Bret Kuhne, Coficube LLC.

## What it does

This repository is a **library module only** (`github.com/keepdevops/cofiswarm-backend-mlx`). There is no `cmd/`, CLI, or long-running service binary in the tree.

| Path | Role |
|------|------|
| [`pkg/mlx`](pkg/mlx) | `Backend` type implementing `cofiswarm-backend-sdk/pkg/backend.InferenceBackend` |
| [`test/scripts`](test/scripts) | Standalone layout assertion + XDG sandbox env helpers |
| [`test/standalone`](test/standalone) | Empty XDG-shaped directory skeleton for role `backend-mlx` |

`pkg/mlx.Backend` talks to one `mlx_lm.server` on `http://127.0.0.1:<port>/v1`:

- **`GenerateStream`** — `POST /v1/chat/completions` with `stream: true`, parses SSE `data:` frames, emits content deltas, then a final `Done` chunk. System prompt and user prompt are merged into a **single** `user` message (`system\n\nuser`). Connection and non-200 HTTP failures return a Go `error` (callers can mark the agent unavailable).
- **`Health`** — `GET /v1/models` (not `/health`); 5s client timeout.
- **`Embed`** — always returns an error (`embed() not supported — use the RAG sidecar`).
- **`Close`** — no-op.
- **Per-port serialization** — at most one in-flight generate request per port (buffered channel semaphore), with `Pressure()` exposing a snapshot of inflight counts.

Defaults when constructing with `New`: `max_tokens` 512 (via SDK `DefaultMaxTokens` when `maxTokens <= 0`), `temperature` 0.2 when the constructor’s `temperature` argument is `0`. Request-level `MaxTokens` / `Temperature` of `0` fall back to those backend fields the same way. Optional `Stop` sequences are forwarded when present. The HTTP client used for generation has a 300s timeout.

## How it fits in Cofiswarm

[Cofiswarm](https://keepdevops.github.io/cofiswarm-desktop/) is a local-first multi-agent LLM workbench. This repo is a **self-supporting Go module** in that family: it depends on [`cofiswarm-backend-sdk`](https://github.com/keepdevops/cofiswarm-backend-sdk) for the shared `InferenceBackend` interface and is meant to be imported by larger Cofiswarm Go applications that drive Apple Silicon MLX inference ports.

It does **not** start or manage `mlx_lm.server`; a separate process (or another Cofiswarm component) must already be listening on the chosen port. The Python `MlxBackend` that once lived here was removed; this tree is Go-only.

## Requirements

- **Go 1.25+** (module declares `go 1.25.0`; verified here with the toolchain that `go` downloads for that version)
- Network access to resolve `github.com/keepdevops/cofiswarm-backend-sdk` (pinned in `go.mod` / `go.sum`)
- For **real** inference (not required for unit tests): a running `mlx_lm.server` on loopback exposing OpenAI-compatible `/v1/chat/completions` and `/v1/models`

## Install / build

Commands below were run in this environment against this tree.

```bash
go mod download
go build ./...
```

Both succeeded. `go build ./...` produces no binary of its own; it type-checks/compiles the `pkg/mlx` library package.

As a dependency of another module:

```bash
go get github.com/keepdevops/cofiswarm-backend-mlx@latest
```

## Usage

### Tests (verified)

```bash
go test ./...
# ok  github.com/keepdevops/cofiswarm-backend-mlx/pkg/mlx

make test
# runs ./test/scripts/assert-layout.sh backend-mlx  then  go test ./...
# ok: standalone layout for backend-mlx

./test/scripts/assert-layout.sh backend-mlx
# ok: standalone layout for backend-mlx
```

Unit tests use `httptest` to fake `/v1/models` and SSE chat completions; they do **not** require a live MLX server.

### Library (API shape verified against `pkg/mlx`)

```go
package main

import (
	"context"
	"fmt"

	"github.com/keepdevops/cofiswarm-backend-mlx/pkg/mlx"
	"github.com/keepdevops/cofiswarm-backend-sdk/pkg/backend"
)

func main() {
	// port must match a running mlx_lm.server on 127.0.0.1
	b := mlx.New(8080, "scout", "You are Scout.", 0, 0)
	defer b.Close()

	h := b.Health(context.Background())
	fmt.Printf("health ok=%v detail=%s\n", h.OK, h.Detail)

	err := b.GenerateStream(
		context.Background(),
		backend.GenerateRequest{Prompt: "rate it"},
		func(c backend.TokenChunk) error {
			if c.Text != "" {
				fmt.Print(c.Text)
			}
			return nil
		},
	)
	if err != nil {
		fmt.Println(err)
	}

	fmt.Println(mlx.Pressure()) // map[port]inflight
}
```

A throwaway program using this snippet (with a `replace` to this checkout) **compiled successfully**. Against port `8080` with no server listening, `Health` reported connection refused and `GenerateStream` returned `mlx-backend scout: connection error: ...`, as expected.

`test/scripts/env.sh` exports `XDG_CONFIG_HOME` / `XDG_DATA_HOME` / `XDG_STATE_HOME` (and related `COFISWARM_*` roots) into `test/standalone/` for integration-style sandboxes. This library package does not read those variables itself.

## Configuration

There are **no** config files, flags, or environment variables consumed by `pkg/mlx`.

| Constructor / field | Meaning |
|---------------------|---------|
| `New(port, agentID, systemPrompt, maxTokens, temperature)` | Builds a backend aimed at `http://127.0.0.1:<port>/v1` |
| `port` | Loopback port of `mlx_lm.server` |
| `agentID` | Included in error strings (e.g. `mlx-backend scout: ...`) |
| `systemPrompt` | Prefixed onto the user prompt when non-empty |
| `maxTokens` / `temperature` | Defaults as above when zero / non-positive |

The layout dirs under `test/standalone/{config,share,state,opt,run}/…` exist for the shared Cofiswarm role layout check; the library does not resolve runtime paths from them.

## Status / limitations

- **Library only** — no installable CLI, daemon, or model download/serve path in this repo.
- **`Embed` is intentionally unsupported** — always errors; embeddings are expected from a RAG sidecar elsewhere in Cofiswarm.
- **Needs a live `mlx_lm.server` for real generation** — unit tests mock HTTP; this environment did not run Apple Silicon MLX inference.
- **Loopback only** — base URL is hard-coded to `127.0.0.1` (no TLS, no remote host option).
- **Temperature / max-tokens zero means “use default”** — you cannot select temperature exactly `0.0` via `New` or a request field of `0` (both map to the 0.2 / backend default path).
- **Malformed SSE frames are skipped** silently during streaming (no log hook in this package).
- **Layout / XDG sandbox** is for deployment-convention tests, not application config.
- **No committed secrets** were found in this tree (no `.env` contents, keys, or credential files tracked).

## License

Apache License 2.0. See [`LICENSE`](LICENSE).

Copyright 2026 Bret Kuhne, Coficube LLC.
