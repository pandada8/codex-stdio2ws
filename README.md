# codex-stdio2ws

Expose a shared `codex app-server` as a stdio JSON-RPC child process.

```
parent process                     codex-stdio2ws                  codex app-server
  stdin  (JSON-RPC lines) ──▶  stdin pump ──▶ WebSocket text frames ──▶  control socket
  stdout (JSON-RPC lines) ◀── socket pump ◀── WebSocket text frames ◀──  (Unix socket)
```

## Why

Paseo (and anything else that drives Codex over stdio) starts one private
`codex app-server` per session. Those processes cannot be shared: while
`codex app-server` is in its default `stdio://` mode it is single-client
(`single_client_mode` in Codex's app-server) and does not publish a control
socket, so other Codex clients cannot see or attach to those sessions.

Codex already ships the shared alternative: `codex app-server daemon start`
serves many clients over a control socket, and `codex agents` browses the
sessions on it. Two things get in the way of just using it:

1. The control socket is a **WebSocket** endpoint on a Unix socket
   (`GET /rpc`, `Host: localhost`), not a byte stream.
2. `codex app-server proxy` only relays bytes between stdio and that socket.
   It assumes the peer speaks WebSocket; a client that speaks
   newline-delimited JSON-RPC gets no response.

This program is the missing half: it performs the WebSocket upgrade itself and
bridges frames to lines. Existing stdio JSON-RPC clients need no changes.

## Build

Requires Zig 0.16.

```sh
zig build                  # zig-out/bin/codex-stdio2ws (ReleaseSafe)
zig build -Doptimize=ReleaseSmall
zig build test
zig build run -- --sock /path/to/app-server-control.sock
```

One of these runs per agent session, so the build mode is the whole story on
footprint. Measured idle RSS for the same binary connected to a daemon:

| `-Doptimize` | binary | idle RSS |
| ------------ | ------ | -------- |
| `Debug`      | 16.3MB | 5.2MB    |
| `ReleaseSafe` (default) | 4.0MB | 1.4MB |
| `ReleaseFast` | 4.0MB | 1.2MB |
| `ReleaseSmall` | 0.2MB | 0.9MB  |

ReleaseSafe is the default because it keeps Zig's checks: a parser bug panics
instead of reading past a frame. A 131KB response does not move RSS, so frame
payloads are not worth pooling.

## Usage

```sh
codex-stdio2ws [--sock <path>]
```

`--sock` defaults to `$CODEX_STDIO2WS_SOCK`, then
`$CODEX_HOME/app-server-control/app-server-control.sock`, then
`$HOME/.codex/app-server-control/app-server-control.sock`. Pin the socket with
`CODEX_STDIO2WS_SOCK` when the host rewrites `CODEX_HOME` (T3 Code does, with a
shadow home per account) but the daemon lives somewhere else. Start the daemon
first if it is not running:

```sh
codex app-server daemon start
printf '%s\n' '{"id":1,"method":"initialize","params":{"clientInfo":{"name":"probe","title":"probe","version":"1.0.0"}}}' \
  | codex-stdio2ws
```

Set `CODEX_STDIO2WS_DEBUG=1` to log frame traffic to stderr. stdout stays a
clean JSON-RPC channel; every diagnostic goes to stderr.

## Behaviour worth knowing

### Using it as a provider command (no host changes)

Anything that lets you replace the `codex` command can point at this binary
instead, without host code changes:

```json
{
  "command": {
    "mode": "replace",
    "argv": ["codex-stdio2ws", "--sock", "/home/me/.codex/app-server-control/app-server-control.sock"]
  }
}
```

Omit `--sock` to derive it from the child's `CODEX_HOME`. Hosts that append
their own arguments are fine: everything codex `app-server` accepts is parsed
and dropped — `app-server`, `--stdio`, `-c/--config k=v`, `--enable/--disable
<feature>`, `--profile/-p`, `--listen`, `--strict-config`, `--oss`,
`--local-provider`, `--cloud-skills-snapshot`, `--startup-client-info`,
`--code-mode-host`, `--ws-*` — so
`codex-stdio2ws --sock <path> app-server --enable goals` works. Unknown flags
from a newer codex are dropped too (`CODEX_STDIO2WS_DEBUG=1` logs them), because
failing the launch over an argument the daemon would ignore is worse than a note
on stderr. A *positional* other than `app-server` (`exec`, `proxy`, `login`) is
still refused: this bridge cannot stand in for those.

Those flags are fixed when the shared daemon starts, so a per-session `-c`
cannot take effect here. Dropped config keys are named on stderr — except
`thread_unload_delay_secs`, which the daemon settles on its own — because
silence would read as "the flag worked":

```sh
$ codex-stdio2ws app-server -c features.image_generation=true
codex-stdio2ws: dropping config overrides: features.image_generation,
  the shared daemon fixes its configuration at start: start it with the
  same flags, or override per thread on `thread/start`.
```

With a systemd-managed daemon, that means the unit's `ExecStart`, not the
provider configuration:

```ini
ExecStart=/home/me/.local/bin/codex app-server --listen unix:// \
  -c features.image_generation=true
```

```sh
systemctl --user daemon-reload && systemctl --user restart codex-app-server.service
```

Restarting the daemon ends every attached session, so change it when nothing is
running.

`--version` reports the codex version behind the daemon (read from the daemon's
`initialize` response) on stdout, in the exact `codex-cli <x.y.z>` form hosts
match, so version-gated features in the host keep working. When the daemon is
down it prints `$CODEX_STDIO2WS_VERSION` if set, else `codex-cli 0.0.0`, which
reads as "too old" rather than crashing the probe. Set
`CODEX_STDIO2WS_VERSION` when a host probes the version before it passes
`--sock`, since the probe then inherits only the server environment:

```sh
CODEX_STDIO2WS_SOCK=/home/me/.codex-axonhub/app-server-control/app-server-control.sock
CODEX_STDIO2WS_VERSION=0.172.0   # only needed if the socket cannot be found
```

### T3 Code

T3 Code spawns `<binaryPath> app-server -c thread_unload_delay_secs=0 <launchArgs>`
(`apps/server/src/provider/codexLaunchArgs.ts`), and its install probe runs
`<binaryPath> --version` and `<binaryPath> app-server --help` with **no**
launchArgs and the *server* environment, needing exit 0 plus
`^codex-cli (\d+\.\d+\.\d+)$` on stdout. Both shapes work here, so:

1. Put the socket pin in the T3 server's environment, not in launch arguments —
   the probe never sees those:

   ```sh
   systemctl --user set-environment \
     CODEX_STDIO2WS_SOCK=/home/me/.codex/app-server-control/app-server-control.sock
   ```

2. **Settings → Providers → Codex → Configure manually**: Binary path
   `/usr/local/bin/codex-stdio2ws`, and leave CODEX_HOME empty unless the daemon
   really runs under that home — T3 Code exports it into the child, which is how
   the default socket path goes wrong.

Launch arguments there (`-c features.image_generation=true`, `--profile work`)
are accepted and dropped, so ask for them on the daemon instead. T3 Code also
adds its own shadow-home `-c marketplaces.openai-bundled.source=...`; dropping it
only costs plugin discovery, not the session.

### Bridging semantics

- One line in, one WebSocket text frame out, and the reverse. Blank lines are
  skipped. Frames larger than 64 MiB are refused instead of allocated.
- Client frames are masked; server frames are expected unmasked. Ping is
  answered with Pong, Close is answered and then the process exits 0.
- `Sec-WebSocket-Extensions` is deliberately not sent. The control socket does
  not support permessage-deflate, and advertising it makes the server drop the
  connection — a plain WebSocket client that negotiates extensions by default
  will fail here.
- stdin EOF sends a Close frame and exits immediately; that is what a parent
  terminating the child expects.
- The daemon is not owned by this process. There is no refcounting, no idle
  shutdown and no restart logic: `codex app-server daemon` already starts
  idempotently, unloads threads that have no subscribers, and owns its own
  lifecycle. Losing the connection ends this process, and the parent decides
  what to do about it.

## Limits

- No permessage-deflate or subprotocol negotiation. Text and binary messages
  are reassembled from continuation frames; the 64 MiB limit applies to each
  frame, not the total reassembled message.
- Per-connection configuration is not a thing here and cannot be: `-c`,
  `--enable` and `--profile` are daemon-start inputs in Codex, not properties of
  a WebSocket client. Per-thread `config` overrides on `thread/start`,
  `thread/resume` and `thread/fork` are the supported substitute.
