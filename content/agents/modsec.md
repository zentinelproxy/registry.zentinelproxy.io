+++
title = "ModSecurity"
weight = 190
template = "agent.html"
path = "modsec"
description = "Full OWASP Core Rule Set (CRS) support via libmodsecurity with 800+ detection rules."

[extra]
name = "modsec"
repository = "zentinelproxy/zentinel-agent-modsec"
binary_name = "zentinel-modsec-agent"
install_cmd = "zentinel bundle install modsec"
protocol_version = "v2"
description = "Full OWASP Core Rule Set (CRS) support via libmodsecurity with 800+ detection rules."
author = "Zentinel Core Team"
license = "Apache-2.0"
status = "stable"
category = "security"
tags = ["security", "waf", "modsecurity", "owasp", "crs"]
min_zentinel_version = "26.01.0"
official = true
author_url = "https://github.com/zentinelproxy"
homepage = "https://zentinelproxy.io/agents/modsec/"
bundle_group = "Security agents"
language = "Rust"
+++

## Overview

This agent hands each request to [libmodsecurity](https://github.com/owasp-modsecurity/ModSecurity) 3, the reference implementation of SecLang, and blocks with the status the rules ask for. Use it when you need the reference engine or already run ModSecurity rule sets. It links against the C library, so the library has to be installed wherever the agent runs.

**Which ModSecurity agent?** This one wraps the C library. Its sibling [ZentinelSec](/zentinelsec/) runs the same rule language on [zentinel-modsec](https://github.com/zentinelproxy/zentinel-modsec), a pure-Rust engine with no C dependency whose CRS conformance is measured against the upstream regression suite. Choose this agent for the reference behavior, ZentinelSec for a single static binary.

## Known limitations

- A body larger than `--max-body-size` is passed on uninspected.
- `--response-inspection` is accepted but response bodies are not inspected.

## Installation

The agent needs libmodsecurity 3.0.13 or newer, both to build and to run (the binary links it dynamically): `brew install modsecurity` on macOS, or your distribution's `libmodsecurity3` if it is new enough. The [README](https://github.com/zentinelproxy/zentinel-agent-modsec#install) shows how to build it from source on Linux.

```bash
zentinel bundle install modsec
```

Release binaries for Linux (x86_64, aarch64) and macOS (aarch64) are on the [releases page](https://github.com/zentinelproxy/zentinel-agent-modsec/releases); each has passed a smoke test with stock CRS behind a real Zentinel before it was published. From source (needs `protoc`, `pkg-config` and the libmodsecurity headers):

```bash
cargo install --git https://github.com/zentinelproxy/zentinel-agent-modsec
```

## Quick start

```bash
# The OWASP CRS
sudo git clone https://github.com/coreruleset/coreruleset /etc/modsecurity/crs
sudo cp /etc/modsecurity/crs/crs-setup.conf.example /etc/modsecurity/crs/crs-setup.conf

# Run the agent with the CRS setup file and every rule file
zentinel-modsec-agent \
  --socket /var/run/zentinel/modsec.sock \
  --rules /etc/modsecurity/crs/crs-setup.conf \
  --rules "/etc/modsecurity/crs/rules/*.conf"
```

Then point Zentinel at the socket:

```kdl
agents {
    agent "modsec" type="waf" {
        unix-socket "/var/run/zentinel/modsec.sock"
        events "request_headers" "request_body"
        timeout-ms 200
    }
}

filters {
    filter "modsec" {
        type "agent"
        agent "modsec"
        failure-mode "closed"
    }
}

routes {
    route "default" {
        matches {
            path-prefix "/"
        }
        upstream "backend"
        filters "modsec"
    }
}
```

`failure-mode "closed"` on the filter rejects requests while the agent is unreachable; `"open"` forwards them uninspected instead.

## Configuration

| Option | Environment | Default | Meaning |
|---|---|---|---|
| `--socket` | `AGENT_SOCKET` | `/tmp/zentinel-modsec.sock` | Unix socket to listen on |
| `--grpc-address` | `AGENT_GRPC_ADDRESS` | unset | Listen on gRPC at this address (e.g. `127.0.0.1:50051`) instead of the socket |
| `--rules` | `MODSEC_RULES` | none | Rule file or glob; repeat the flag or comma-separate. Loaded in order, so put `crs-setup.conf` first |
| `--block-mode` | `MODSEC_BLOCK_MODE` | `true` | Block on an intervention; `false` is detect-only |
| `--exclude-paths` | `MODSEC_EXCLUDE_PATHS` | none | Comma-separated path prefixes that skip inspection |
| `--body-inspection` | `MODSEC_BODY_INSPECTION` | `true` | Inspect request bodies |
| `--max-body-size` | `MODSEC_MAX_BODY_SIZE` | `1048576` | Largest body inspected, in bytes; larger bodies pass uninspected |
| `--response-inspection` | `MODSEC_RESPONSE_INSPECTION` | `false` | Accepted, not implemented |
| `-v`, `--verbose` | `MODSEC_VERBOSE` | `false` | Debug logging |

The same settings can come from a `config { }` block on the proxy's agent definition. Paranoia level, anomaly thresholds and exclusions are set in the rules themselves (`crs-setup.conf`), as with any ModSecurity deployment.

## How it works

On request headers the agent runs a ModSecurity transaction on the URI, query string and headers, through phases 1 and 2 with an empty body. If that passes and body inspection is on, it buffers the body and runs the transaction again with it when the last chunk arrives. At most 100,000 requests are held at once, each until its body ends, its response starts, or 120 s pass without a chunk.

| Outcome | What the agent returns |
|---|---|
| Intervention, block mode | The rule's status, body `Forbidden`, and `X-WAF-Blocked`, `X-WAF-Message` response headers |
| Intervention, detect-only | Allow, with `X-WAF-Detected` added to the request sent upstream |
| Engine error | Allow, logged as a warning |
| A body it cannot inspect, or the pending-request limit reached, block mode | `403` (fail-closed); detect-only allows and logs a warning |

A blocked request is logged with the triggering rule id, every rule that matched and the triggering rule's `msg`; rule ids are never sent to the client. See the [README](https://github.com/zentinelproxy/zentinel-agent-modsec#readme) for the `config { }` block, logging and development notes.
