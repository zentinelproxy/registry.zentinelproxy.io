+++
title = "ZentinelSec"
weight = 60
template = "agent.html"
path = "zentinelsec"
description = "Runs ModSecurity rules, including the stock OWASP Core Rule Set, with a pure-Rust engine and no C dependencies."

[extra]
name = "zentinelsec"
repository = "zentinelproxy/zentinel-agent-zentinelsec"
binary_name = "zentinel-zentinelsec-agent"
install_cmd = "zentinel bundle install zentinelsec"
protocol_version = "v2"
description = "Runs ModSecurity rules, including the stock OWASP Core Rule Set, with a pure-Rust engine and no C dependencies."
author = "Zentinel Core Team"
license = "Apache-2.0"
status = "stable"
category = "security"
tags = ["security", "waf", "modsecurity", "owasp", "crs", "pure-rust"]
min_zentinel_version = "26.01.0"
official = true
author_url = "https://github.com/zentinelproxy"
homepage = "https://zentinelproxy.io/agents/zentinelsec/"
bundle_group = "Security agents"
language = "Rust"
+++

## Overview

ZentinelSec evaluates SecLang rules with [zentinel-modsec](https://github.com/zentinelproxy/zentinel-modsec), a pure-Rust reimplementation of libmodsecurity, and blocks with the status the rules ask for. It loads the stock OWASP CRS unchanged and ships as a single binary with nothing to install beside it.

**Which ModSecurity agent?** This one uses the Rust engine. Its sibling [ModSecurity](/modsec/) wraps the C libmodsecurity, the reference implementation, and needs that library installed wherever it runs. Because this engine is a reimplementation, its CRS behavior is measured rather than assumed (see [CRS conformance](#crs-conformance)); choose ModSecurity when you need the reference behavior.

## Known limitations

- A body larger than `--max-body-size` is passed on uninspected.
- `--response-inspection` is accepted but response bodies are not inspected.
- The agent listens on gRPC only; there is no Unix-socket mode.

## Installation

```bash
zentinel bundle install zentinelsec
```

Or from source:

```bash
cargo install --git https://github.com/zentinelproxy/zentinel-agent-zentinelsec
```

Release binaries for Linux (x86_64, aarch64) and macOS (aarch64) are on the [releases page](https://github.com/zentinelproxy/zentinel-agent-zentinelsec/releases).

## Quick start

```bash
# The OWASP CRS
sudo git clone https://github.com/coreruleset/coreruleset /etc/modsecurity/crs
sudo cp /etc/modsecurity/crs/crs-setup.conf.example /etc/modsecurity/crs/crs-setup.conf

# Run the agent (crs-setup.conf first)
zentinel-zentinelsec-agent \
  --grpc-address 127.0.0.1:50051 \
  --rules /etc/modsecurity/crs/crs-setup.conf \
  --rules "/etc/modsecurity/crs/rules/*.conf"
```

Then point Zentinel at it:

```kdl
agents {
    agent "zentinelsec" type="waf" {
        grpc "http://127.0.0.1:50051"
        events "request_headers" "request_body"
        timeout-ms 200
    }
}

filters {
    filter "zentinelsec" {
        type "agent"
        agent "zentinelsec"
        failure-mode "closed"
    }
}

routes {
    route "default" {
        matches {
            path-prefix "/"
        }
        upstream "backend"
        filters "zentinelsec"
    }
}
```

`failure-mode "closed"` on the filter rejects requests while the agent is unreachable; `"open"` forwards them uninspected instead. Request bodies reach the agent because it subscribes to `request_body`; `waf { body-inspection { max-inspection-bytes } }` sets how much of a body the proxy sends.

```bash
curl -i -d "id=1' OR '1'='1" http://127.0.0.1:8080/   # 403 with CRS loaded
```

## Configuration

| Option | Environment | Default | Meaning |
|---|---|---|---|
| `--grpc-address` | `AGENT_GRPC_ADDRESS` | `0.0.0.0:50051` | gRPC listen address; bind `127.0.0.1` when the proxy is local |
| `--rules` | `ZENTINELSEC_RULES` | none | Rule file or glob; repeat the flag or comma-separate. Loaded in order, so put `crs-setup.conf` first |
| `--block-mode` | `ZENTINELSEC_BLOCK_MODE` | `true` | Block on an intervention; `false` is detect-only |
| `--exclude-paths` | `ZENTINELSEC_EXCLUDE_PATHS` | none | Comma-separated path prefixes that skip inspection |
| `--body-inspection` | `ZENTINELSEC_BODY_INSPECTION` | `true` | Inspect request bodies |
| `--max-body-size` | `ZENTINELSEC_MAX_BODY_SIZE` | `1048576` | Largest body inspected, in bytes; larger bodies pass uninspected |
| `--response-inspection` | `ZENTINELSEC_RESPONSE_INSPECTION` | `false` | Accepted, not implemented |
| `-v`, `--verbose` | `ZENTINELSEC_VERBOSE` | `false` | Debug logging |

The same settings can come from a `config { }` block on the proxy's agent definition (`rules-paths`, `block-mode`, `exclude-paths`, `max-body-size`, ...). The block is merged over the flags, and a block the agent cannot apply (an unknown key, rules that match no file or do not parse) is refused, so the agent never runs with zero rules. Paranoia level, anomaly thresholds and exclusions are set in the rules themselves (`crs-setup.conf`), as with any ModSecurity deployment.

## CRS conformance

zentinel-modsec runs the OWASP CRS regression suite on every push: 4,979 of 5,184 runnable cases pass with zentinel-modsec 0.13.1. The corpus runs in detection-only mode at paranoia level 4, so it measures whether rules **match**, not whether requests are **blocked**. Blocking with stock CRS is tested in the agent against a real CRS checkout: attacks are blocked at every paranoia level, and ordinary traffic, crawlers and XML posts are not.

## How it works

On request headers the agent runs phases 1 and 2 on the URI, query string and headers, with an empty body. If that passes and body inspection is on, it buffers the body and runs the rules again with it when the last chunk arrives. At most 100,000 requests are held at once, each until its body ends, its response starts, or 120 s pass without a chunk.

| Outcome | What the agent returns |
|---|---|
| Intervention, block mode | The rule's status, body `Forbidden`, and `X-WAF-Blocked`, `X-WAF-Rule`, `X-WAF-Message` response headers |
| Intervention, detect-only | Allow, with `X-WAF-Detected` added to the request sent upstream |
| Engine error | Allow, logged as a warning |
| A body it cannot inspect, or the pending-request limit reached, block mode | `403` (fail-closed); detect-only allows and logs a warning |

See the [README](https://github.com/zentinelproxy/zentinel-agent-zentinelsec#readme) for logging, the full `config { }` rules and development notes.
