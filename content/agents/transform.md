+++
title = "Transform"
weight = 110
template = "agent.html"
path = "transform"
description = "Advanced request and response transformation with URL rewriting, header manipulation, and JSON body transforms."

[extra]
name = "transform"
repository = "zentinelproxy/zentinel-agent-transform"
binary_name = "zentinel-transform-agent"
install_cmd = "zentinel bundle install transform"
protocol_version = "v2"
description = "Advanced request and response transformation with URL rewriting, header manipulation, and JSON body transforms."
author = "Zentinel Core Team"
license = "Apache-2.0"
status = "stable"
category = "utility"
tags = ["transformation", "rewriting", "core"]
min_zentinel_version = "26.01.0"
official = true
author_url = "https://github.com/zentinelproxy"
homepage = "https://zentinelproxy.io/agents/transform/"
bundle_group = "Utility agents"
language = "Rust"
+++

## Overview

The Transform agent sets and removes request and response headers from a YAML or JSON file of rules. On each request it takes the first enabled rule (highest `priority` first) whose matchers all pass, sets and removes request headers, and remembers the rule so the same rule's response section can set and remove response headers. A rule that fails to apply lets the request through unchanged; if the agent is unreachable, the filter's `failure-mode` decides.

What works today, checked end to end against Zentinel: request and response header `set` / `add` / `remove`, all matchers except `body`, interpolation, and the debug headers. URL rewriting, body transformation, method and status overrides and response-only rules do **not** work yet; see [Limitations](#limitations).

## Installation

### Using Bundle (Recommended)

```bash
zentinel bundle install transform
```

Release binaries for `linux-x86_64`, `linux-aarch64` and `darwin-aarch64` are on the [releases page](https://github.com/zentinelproxy/zentinel-agent-transform/releases).

### From Source

The crate is not on crates.io. Install from the repository:

```bash
cargo install --git https://github.com/zentinelproxy/zentinel-agent-transform
```

## Configuration

### Command Line

```bash
zentinel-transform-agent --config transform.yaml --validate
zentinel-transform-agent --config transform.yaml --socket /tmp/zentinel-transform.sock
```

| Option | Env var | Default | Meaning |
|--------|---------|---------|---------|
| `--config`, `-c` | | none (no rules) | Rules file; `.yaml`/`.yml` is read as YAML, anything else as JSON |
| `--socket`, `-s` | `TRANSFORM_SOCKET` | `/tmp/zentinel-transform.sock` | Unix socket to serve agent protocol v2 on |
| `--grpc-address` | `TRANSFORM_GRPC_ADDRESS` | unset | Serve gRPC on this address instead of the Unix socket |
| `--validate` | | | Parse the file, compile the patterns and exit |
| `--example-config` | | | Print an example file and exit |
| `--log-level` | | `info` | Log level (`RUST_LOG` takes precedence) |
| `--json-logs` | | `false` | JSON log output |

The file is read once at startup. Zentinel 26.10_8 and later send the agent block's `config { }` on every connection; this agent acknowledges it without applying it, so use the file.

### Zentinel Configuration

```kdl
agents {
    agent "transform" type="custom" {
        unix-socket "/tmp/zentinel-transform.sock"
        events "request_headers" "response_headers"
        timeout-ms 100
    }
}

filters {
    filter "transform" {
        type "agent"
        agent "transform"
        failure-mode "closed"
    }
}

routes {
    route "api" {
        matches {
            path-prefix "/api/"
        }
        upstream "backend"
        filters "transform"
    }
}
```

### Rules File

```yaml
version: "1"
settings:
  debug_headers: false

rules:
  - name: api-headers
    priority: 100
    match:
      path:
        pattern: "^/api/(?P<resource>[^/]+)"
        type: regex
      methods: [GET, POST]
    request:
      headers:
        set:
          - name: X-Resource
            value: "${resource}"
          - name: X-Client-IP
            value: "${request.client_ip}"
        remove:
          - X-Debug
    response:
      headers:
        set:
          - name: X-Content-Type-Options
            value: nosniff
        remove:
          - Server
          - X-Powered-By
```

| Key | Default | Meaning |
|-----|---------|---------|
| `name` | required | Rule name, used in logs and `X-Transform-Rule` |
| `enabled` | `true` | Skip the rule when `false` |
| `priority` | `50` | Higher is tried first; the first matching rule wins |
| `match.path` | any | `pattern` plus `type`: `regex` (default; numbered and named captures), `exact` or `glob` (Rust `glob` syntax, `*` also matches `/`) |
| `match.methods` | any | List of methods |
| `match.headers` | any | List of `name` plus one of `equals`, `contains`, `matches` (regex), `present: true`, `absent: true` |
| `match.query` | any | List of `name` plus `equals`, `contains` or `present: true` |
| `request.headers` | none | `set` / `add` (both overwrite) as lists of `name`/`value`, `remove` as a list of names |
| `response.headers` | none | The same, applied to the response |
| `settings.debug_headers` | `false` | Add `X-Transform-Rule` and `X-Transform-Time` to the response |
| `settings.max_body_size` | `10485760` | Body size the agent advertises to the proxy |
| `settings.timeout_ms` | `100` | Processing time the agent advertises to the proxy |

### Interpolation

Header values are interpolated: `${1}` or `${name}` for path captures, `${request.method}`, `${request.path}`, `${request.query}`, `${request.client_ip}`, `${request.header.<name>}`, `${request.query_param.<name>}`, `${response.status}`, `${response.header.<name>}`, `${correlation_id}` and `${now}` (RFC 3339). An unknown variable becomes an empty string.

## Limitations

These keys parse and pass `--validate`, but have no effect on the request:

- `request.url` (`rewrite`, `add_query`, `remove_query`): the path is not rewritten. The agent sends the rewritten URL upstream in an `X-Original-Path` request header and the proxy routes the original path.
- `request.body` and `response.body` (`json` operations, `convert`, `clear`, `replace`): the new body is computed and discarded. `match.body` is only evaluated in that discarded body phase.
- `request.method`, `response.status`, `response.template`.
- A rule with only a `response` section never fires: the response phase runs only for requests where a rule with a `request` section matched.

Full reference: [README](https://github.com/zentinelproxy/zentinel-agent-transform#readme).
