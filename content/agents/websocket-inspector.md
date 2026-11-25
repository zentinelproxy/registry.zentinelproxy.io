+++
title = "WebSocket Inspector"
weight = 70
template = "agent.html"
path = "websocket-inspector"
description = "Security analysis for WebSocket frames: content filtering, schema validation, and attack detection for real-time connections."

[extra]
name = "websocket-inspector"
repository = "zentinelproxy/zentinel-agent-websocket-inspector"
binary_name = "zentinel-websocket-inspector-agent"
install_cmd = "zentinel bundle install websocket-inspector"
protocol_version = "v2"
description = "Security analysis for WebSocket frames: content filtering, schema validation, and attack detection for real-time connections."
author = "Zentinel Core Team"
license = "Apache-2.0"
status = "stable"
category = "protocol"
tags = ["websocket", "security", "real-time", "inspection"]
min_zentinel_version = "26.01.0"
official = true
author_url = "https://github.com/zentinelproxy"
homepage = "https://zentinelproxy.io/agents/websocket-inspector/"
bundle_group = "Protocol agents"
language = "Rust"
+++

## Protocol v2 Features

As of v0.2.0, the WebSocket Inspector agent supports protocol v2 with:

- **Capability negotiation**: Reports supported features during handshake
- **Health reporting**: Exposes health status for monitoring
- **Metrics export**: Counter metrics for frames processed/blocked/dropped
- **gRPC transport**: Optional high-performance gRPC transport via `--grpc-address`
- **Lifecycle hooks**: Graceful shutdown and drain handling

## Overview

WebSocket Inspector provides **content-level security analysis** for WebSocket connections. This agent processes individual frames sent by Zentinel's native WebSocket support, enabling deep inspection of real-time bidirectional traffic.

<div class="info-notice">

### How It Works with Zentinel

Zentinel v26.01 includes [native WebSocket support](https://docs.zentinelproxy.io/features/#websocket) that handles:
- RFC 6455 compliant connection upgrades
- Frame parsing and encoding
- Frame masking/unmasking
- Connection management

When you enable WebSocket inspection, Zentinel routes each frame to this agent for security analysis:

```
Client ←→ Zentinel ←→ WebSocket Inspector ←→ Backend
              │                │
       Frame Routing    Content Analysis
              │                │
              └── Decision ────┘
                  (allow/block)
```

| Feature | Built-in | Agent |
|---------|----------|-------|
| HTTP 101 Upgrade handling | Yes | — |
| Frame parsing/encoding | Yes | — |
| Frame masking/unmasking | Yes | — |
| Max frame size limits | Yes | — |
| Per-route WebSocket enable | Yes | — |
| **XSS detection in frames** | — | Yes |
| **SQL injection detection** | — | Yes |
| **Command injection detection** | — | Yes |
| **JSON Schema validation** | — | Yes |
| **Per-connection rate limiting** | — | Yes |
| **Custom pattern matching** | — | Yes |

</div>

## Features

### Content Filtering

Detect and block malicious payloads in WebSocket messages:

- **XSS Detection**: Script tags, event handlers, javascript: URIs
- **SQL Injection**: UNION SELECT, tautologies, time-based injection
- **Command Injection**: Shell chaining, backticks, $() substitution
- **Custom Patterns**: User-defined regex patterns

### Schema Validation

Validate message structure:

- **JSON Schema**: Validate text frames against JSON Schema
- **MessagePack**: Decode and validate binary MessagePack messages

### Per-Connection Rate Limiting

Prevent abuse on individual connections:

- Messages per second
- Bytes per second
- Configurable burst allowance

### Size Limits

Prevent resource exhaustion:

- Maximum text frame size
- Maximum binary frame size

### Limitations

- **Per-frame inspection**: Content filtering operates on individual frames. Continuation frames are inspected independently, not reassembled into complete messages. Payloads deliberately fragmented across frames could bypass detection.
- **Text-only content filtering by default**: Binary frames are not inspected unless `--inspect-binary` is enabled.

## Use Cases

- **Chat Moderation**: Filter XSS and injection attacks in real-time messaging
- **Gaming Security**: Detect protocol manipulation in multiplayer games
- **Trading Platforms**: Validate message schemas for financial data streams
- **IoT Security**: Rate limit and filter device communication
- **API Gateway**: Apply security policies to WebSocket-based APIs

## Installation

### Using Bundle (Recommended)

The easiest way to install this agent is via the Zentinel bundle command:

```bash
zentinel bundle install websocket-inspector
```

The bundle command downloads the correct binary for your platform and installs it to `~/.local/bin`, with its configuration in `~/.config/zentinel/agents/`. Run as root, or with a writable `/usr/local/bin` and `/etc`, it installs system-wide instead.

### From Source

`zentinel-agent-websocket-inspector` is not published on crates.io, so `cargo install
zentinel-agent-websocket-inspector` does not work. Install from the repository instead:

```bash
cargo install --git https://github.com/zentinelproxy/zentinel-agent-websocket-inspector
```


## Quick Start

```bash
# Install
cargo install --git https://github.com/zentinelproxy/zentinel-agent-websocket-inspector

# Run with defaults (XSS, SQLi, command injection detection enabled)
zentinel-websocket-inspector-agent --socket /tmp/zentinel-ws.sock

# With rate limiting
zentinel-websocket-inspector-agent \
  --max-messages-per-sec 100 \
  --max-bytes-per-sec 1048576

# With JSON Schema validation
zentinel-websocket-inspector-agent --json-schema /path/to/schema.json
```

## Configuration Options

| Option | Env Var | Description | Default |
|--------|---------|-------------|---------|
| `--socket` | `AGENT_SOCKET` | Unix socket path | `/tmp/zentinel-ws.sock` |
| `--grpc-address` | `WS_GRPC_ADDRESS` | gRPC listen address (e.g., `0.0.0.0:50051`) | - |
| `--xss-detection` | `WS_XSS` | Enable XSS detection | `true` |
| `--sqli-detection` | `WS_SQLI` | Enable SQLi detection | `true` |
| `--command-injection` | `WS_CMD` | Enable command injection detection | `true` |
| `--custom-patterns` | `WS_PATTERNS` | Comma-separated regex patterns | - |
| `--json-schema` | `WS_JSON_SCHEMA` | Path to JSON Schema file | - |
| `--msgpack-validation` | `WS_MSGPACK` | Enable MessagePack validation | `false` |
| `--max-messages-per-sec` | `WS_RATE_MESSAGES` | Rate limit (messages/sec) | `0` (unlimited) |
| `--max-bytes-per-sec` | `WS_RATE_BYTES` | Rate limit (bytes/sec) | `0` (unlimited) |
| `--rate-limit-burst` | `WS_RATE_BURST` | Burst allowance | `10` |
| `--max-text-frame-size` | `WS_MAX_TEXT` | Max text frame size | `0` (unlimited) |
| `--max-binary-frame-size` | `WS_MAX_BINARY` | Max binary frame size | `0` (unlimited) |
| `--max-message-size` | `WS_MAX_MESSAGE` | Accepted but not enforced (messages are not reassembled) | `0` |
| `--block-mode` | `WS_BLOCK_MODE` | Block or detect-only | `true` |
| `--fail-open` | `WS_FAIL_OPEN` | Allow on errors | `false` |
| `--log-frames` | `WS_LOG_FRAMES` | Log all frames | `false` |
| `--inspect-binary` | `WS_INSPECT_BINARY` | Inspect binary frames | `false` |
| `--verbose`, `-v` | `VERBOSE` | Debug logging | `false` |

Boolean flags take no value: `--fail-open` turns an option on. Options that default to on can only be turned off through their environment variable, for example `WS_BLOCK_MODE=false` for detect-only mode (`--block-mode false` is rejected).

The same settings can be set in the agent's `config { }` block in the proxy configuration, with the flag names without `--` as keys (`custom-patterns` takes one string or a list). Keys in the block override the flags; keys it leaves out keep their value, and an unknown key rejects the block.

## Zentinel Configuration

Enable WebSocket support and frame inspection on a route, and attach the inspector agent through an agent filter. Frames go to the agents on the route's filter chain that subscribe to `websocket_frame`:

```kdl
agents {
    agent "websocket-inspector" type="custom" {
        unix-socket "/tmp/zentinel-ws.sock"
        events "websocket_frame"
        timeout-ms 50
    }
}

filters {
    filter "websocket-inspector" {
        type "agent"
        agent "websocket-inspector"
        failure-mode "open"
    }
}

routes {
    route "ws" {
        matches { path-prefix "/ws" }
        upstream "backend"
        websocket #true
        websocket-inspection #true
        websocket-max-frame-size 65536
        filters "websocket-inspector"
    }
}
```

The filter's `failure-mode` decides what happens to a frame when the agent cannot be reached: `"open"` forwards it uninspected, `"closed"` closes the connection. On a route with `websocket-inspection`, the proxy negotiates no WebSocket extension (such as `permessage-deflate`), and a frame larger than `websocket-max-frame-size` (default 1MB) closes the connection.

### Frame Inspection Events

When the agent subscribes to `websocket_frame` events, Zentinel sends it each frame on a route with `websocket-inspection #true`: the frame's opcode, its payload (base64), its direction (`client_to_server`), its index on the connection, whether it is the final fragment, and the route. The agent answers with one of three decisions:

| Decision | Effect |
|---|---|
| Allow | The frame is forwarded |
| Drop | The frame is not forwarded; the connection stays open |
| Close | The connection is closed with the given close code and reason (see [WebSocket Close Codes](#websocket-close-codes)) |

## Detection Patterns

### XSS Patterns
- `<script>`, `</script>` - Script tags
- `on*=` - Event handlers (onclick, onerror, etc.)
- `javascript:` - JavaScript URIs
- `<iframe>`, `<object>`, `<embed>` - Embedded content

### SQL Injection Patterns
- `UNION SELECT` - Union-based injection
- `OR 1=1`, `' OR '` - Tautology attacks
- `SLEEP()`, `WAITFOR DELAY` - Time-based injection
- `INFORMATION_SCHEMA` - Schema enumeration

### Command Injection Patterns
- `; cmd`, `| cmd` - Command chaining
- `` `cmd` ``, `$(cmd)` - Command substitution
- `/bin/sh -i` - Reverse shell patterns

## WebSocket Close Codes

When blocking, the agent uses RFC 6455 close codes:

| Code | Meaning | Use Case |
|------|---------|----------|
| 1008 | Policy Violation | Security violation, rate limit exceeded |
| 1009 | Message Too Big | Frame exceeds size limit |

## Audit Tags

Detections are logged with audit tags for analysis:

- `ws-xss` - XSS detection
- `ws-sqli` - SQL injection detection
- `ws-cmd-injection` - Command injection detection
- `ws-custom-pattern` - Custom pattern match
- `ws-schema-invalid` - Schema validation failure
- `ws-size-limit` - Size limit exceeded
- `ws-rate-limit` - Rate limit exceeded
- `detect-only` - Detection without blocking

## Example: Chat Application

The chat-specific settings go in the agent's `config { }` block:

```kdl
agents {
    agent "websocket-inspector" type="custom" {
        unix-socket "/tmp/chat-ws.sock"
        events "websocket_frame"
        timeout-ms 50

        config {
            xss-detection #true
            sqli-detection #true
            max-messages-per-sec 10
            rate-limit-burst 20
            max-text-frame-size 4096
        }
    }
}

filters {
    filter "websocket-inspector" {
        type "agent"
        agent "websocket-inspector"
    }
}

routes {
    route "chat" {
        matches { path-prefix "/chat" }
        upstream "chat-backend"
        websocket #true
        websocket-inspection #true
        websocket-max-frame-size 4096
        filters "websocket-inspector"
    }
}
```

Start the agent on the matching socket:

```bash
zentinel-websocket-inspector-agent --socket /tmp/chat-ws.sock
```

## Example: Schema-Validated API

For WebSocket APIs with strict message formats:

```bash
zentinel-websocket-inspector-agent \
  --socket /tmp/api-ws.sock \
  --json-schema /etc/zentinel/ws-api-schema.json
```

Example JSON Schema for a trading API:

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["action", "symbol"],
  "properties": {
    "action": { "enum": ["subscribe", "unsubscribe", "order"] },
    "symbol": { "type": "string", "pattern": "^[A-Z]{1,5}$" },
    "quantity": { "type": "integer", "minimum": 1 }
  }
}
```

## Related Agents

| Agent | Integration |
|-------|-------------|
| **WAF** | HTTP request/response protection |
| **Auth** | Authenticate WebSocket upgrade requests |
