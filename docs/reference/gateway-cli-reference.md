---
title: "Gateway CLI reference"
description: "Common options for the Graftcode Gateway command-line interface."
---

# Gateway CLI reference

**Graftcode Gateway** is installed separately. The CLI executable is **`gg`** (`gg.exe` on Windows).
Download it from [Gateway releases](https://github.com/grft-dev/graftcode-gateway/releases) or follow
[Run Gateway locally](https://docs.graftcode.com/how-to-guides/run-gateway-locally#1-install-gateway).

Run `gg --help` for the installed release. Pass the built module as the
first positional argument:

```bash
gg ./path/to/module.dll
```

Without a module path, Gateway scans the current directory and attempts runtime detection. All
options below are optional.

| Option | Behavior |
| --- | --- |
| first positional argument | Main module path (preferred) |
| `--modules` | Comma-separated module paths (alternative to the positional argument) |
| `--runtime` | `auto`, `clr`, `netcore`, `java`, `jvm`, `python`, `python27`, `ruby`, `nodejs`, `php` |
| `--paymentConfig` | Path to an agent-payments JSON file, inline JSON, or the name of an environment variable. Payments stay off only when the option is omitted; an empty value fails startup |
| `--projectKey` | Project key as a bare JWT or in `env:jwt` form (for example `dev:eyJ...`); overridden by `GC_PROJECT_KEY` |
| `--gatewayName` | Stable gateway name sent to the Graftcode Engine. When set, later runs reuse that gateway; when omitted, the Engine assigns a new random name each run. Default empty |
| `--endpoint` | Graftcode Engine endpoint; default `https://grft.dev`, overridden by the legacy `GSMU_ENDPOINT` variable |
| `--webSocketServer` | Host the WebSocket server; default `true`. `--webSocketServer=0` turns port `80` off |
| `--port` | WebSocket port; default `80` |
| `--httpServer` | Host the HTTP server; default `true`. Port `81` needs both `--GV` and `--httpServer` |
| `--httpPort` | Vision HTTP port; default `81` |
| `--tcpServer` / `--tcpPort` | Enable TCP; default port `82` |
| `--http2Server` / `--http2Port` | Enable HTTP/2; default port `83` |
| `--GV` | Host Vision; default on |
| `--GMA` | Run the Graftcode Module Analyzer to build the Unified Graft Model; default `true`. `--GMA=0` skips analysis and also turns `--GSMU` off. Overridden by `GG_GMA` |
| `--GSMU` | Upload the Unified Graft Model to the Graftcode Engine and supply installation-command data; default `true`. `--GSMU=0` skips the upload; forced off when `--GMA` is off. Overridden by `GG_GSMU` |
| `--wsMaxInFlightPerConnection` | Maximum requests processed concurrently per WebSocket connection (1-1024); default `8`. Further requests queue in arrival order up to 1,024 frames or 16 MiB; exceeding either limit closes the connection. Responses keep request order |
| `--mcp` | Serve hosted methods as MCP tools at `/mcp`; default `true`. `--mcp=0` disables it |
| `--runEndpoint` | Enable the experimental `POST /run` endpoint; default `false` |
| `--singleRequest` | For hosts that embed Gateway only; default `false`. The `gg` executable rejects it |
| `--types` | Comma-separated hosted type names |
| `--methods` | Comma-separated hosted methods, as `Method` or `Type.Method`. `*` and `?` wildcards are supported; empty means all methods |
| `--graftOnly` | Publish the callable surface without starting runtime listeners (Gateway 1.3.x+). Requires `--GMA` to be enabled |
| `--runApp` | Run the application entry point |
| `--initMethod` | Static method to invoke after modules are loaded. Use `Class.Method` (C#, Java, Python, Node.js) or `Class::method` (Ruby, PHP); default empty |
| `--initMethodArgs` | Comma-separated arguments for `--initMethod`, passed as strings, numbers, or `true`/`false`; default empty |
| `--corsAllowedOrigins` | Comma-separated CORS origins or `*` |
| `--corsConfig` | CORS `key=value` file; file values can override CLI defaults |
| `--useContext` | **Deprecated.** Previously enabled Graftcode Context manually. Context is now detected automatically at startup when the hosted module provides it |
| `--noVersioning` | Disable hosted-module versioning |
| `--keepVersioning` | Enable versioning (default `true`; standalone disables unless set) |
| `--doNotExtractBinaries` | Use externally supplied binaries |
| `--doNotExtractGMA` | Do not extract the bundled Graftcode Module Analyzer; supply the `GMA` directory yourself |
| `--doNotExtractGVFE` | Do not extract the bundled Graftcode Vision frontend; supply the `GVFE` directory yourself |
| `--verbosity` | Console verbosity: `debug`, `info`, or `warning`; default `warning`. Overridden by `GG_VERBOSITY` |
| `--config` | External server-plugin configuration: a JSON file path or inline JSON; see [Transport plugins](transport-plugins.md) |

Gateway does not provide a `--health`, metrics, drain, reload, TLS-certificate, or global
invocation-timeout option.

## Next steps

- [Install Gateway](https://docs.graftcode.com/how-to-guides/run-gateway-locally#1-install-gateway)
- [Run Gateway locally](../how-to-guides/run-gateway-locally.md)
- [Deploy with Docker](../how-to-guides/deploy-gateway-with-docker.md)
- [Environment variables](environment-variable-reference.md)
- [Ports and protocols](ports-and-protocols-reference.md)
