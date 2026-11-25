+++
title = "Rate Limiter"
weight = 10
template = "agent.html"
path = "ratelimit"
description = "Deprecated: rate limiting is built into Zentinel. This card is the migration guide from the old agent."

[extra]
name = "ratelimit"
version = "0.3.0"
repository = "zentinelproxy/zentinel-agent-ratelimit"
binary_name = "zentinel-ratelimit-agent"
protocol_version = "v2"
description = "Deprecated: rate limiting is built into Zentinel. This card is the migration guide from the old agent."
author = "Zentinel Core Team"
license = "Apache-2.0"
status = "deprecated"
category = "core"
tags = ["security", "traffic", "deprecated"]
min_zentinel_version = "26.01.0"
official = true
author_url = "https://github.com/zentinelproxy"
homepage = "https://zentinelproxy.io/agents/ratelimit/"
bundle_group = "Core agents"
language = "Rust"
+++

<div class="deprecation-notice">

## Deprecated

**This agent is deprecated as of Zentinel v26.01.** Rate limiting is now built into Zentinel core with more features and better performance.

Please use [Zentinel's built-in rate limiting](https://docs.zentinelproxy.io/configuration/limits/) instead.

</div>

## Migration Guide

Zentinel now includes comprehensive rate limiting natively. Here's how to migrate:

### Before (Agent)

This is the old agent configuration, shown for reference; its `config { }` keys are those of the agent, not of Zentinel's built-in rate limiting.

```fragment,kdl
agents {
    agent "ratelimit" type="rate_limit" {
        unix-socket "/var/run/zentinel/ratelimit.sock"
        events "request_headers"
        timeout-ms 100

        config {
            default { key "client_ip"; requests-per-second 100; burst 200 }
        }
    }
}

filters {
    filter "ratelimit" {
        type "agent"
        agent "ratelimit"
    }
}

routes {
    route "api" {
        matches { path-prefix "/api/" }
        upstream "backend"
        filters "ratelimit"
    }
}
```

### After (Built-in)

```kdl
filters {
    filter "api-limit" {
        type "rate-limit"
        max-rps 100
        burst 200
        key "client-ip"
        on-limit "reject"
    }
}

routes {
    route "api" {
        matches { path-prefix "/api/" }
        upstream "backend"
        filters "api-limit"
    }
}
```

| Agent setting | Built-in `rate-limit` filter |
|---------------|------------------------------|
| `requests-per-second` | `max-rps` |
| `burst` | `burst` |
| `key "client_ip"` | `key "client-ip"` |
| `key "path"` | `key "path"` |
| header key (`X-API-Key`) | `key "header:X-API-Key"` |
| `status-code` | `status-code` |

## Built-in Rate Limiting Features

Zentinel's native rate limiting offers more capabilities than this agent:

| Feature | Agent | Built-in |
|---------|-------|----------|
| Token bucket algorithm | Yes | Yes |
| Key types (IP, header, custom) | Yes | Yes |
| Per-route limits | Yes | Yes |
| Distributed (Redis) | No | Yes |
| Distributed (Memcached) | No | Yes |
| Delay action | No | Yes |
| Log-only action | No | Yes |
| Scope-aware (namespace/service) | No | Yes |
| Lock-free local limiting | No | Yes |

### Distributed Rate Limiting

The built-in rate limiter supports distributed backends for multi-instance deployments:

```kdl
filters {
    filter "global-api-limit" {
        type "rate-limit"
        max-rps 10000
        key "header:X-API-Key"
        on-limit "reject"

        backend "redis"
        redis-url "redis://localhost:6379"
        redis-prefix "zentinel:ratelimit:"
        redis-fallback-local #true
    }
}
```

### Multiple Actions

Built-in rate limiting supports actions beyond simple rejection (`on-limit` is `reject`, `delay` or `log-only`):

```kdl
filters {
    filter "login-limit" {
        type "rate-limit"
        max-rps 5
        key "client-ip"
        on-limit "log-only"  // Log the request instead of blocking it
    }

    filter "api-throttle" {
        type "rate-limit"
        max-rps 100
        key "client-ip"
        on-limit "delay"     // Slow down instead of rejecting
        max-delay-ms 100
    }
}
```

### Scope-Aware Limits

A `rate-limit` filter defined inside a namespace counts separately from filters of the same name in other namespaces:

```kdl
namespace "tenant-a" {
    filters {
        filter "tenant-limit" {
            type "rate-limit"
            max-rps 1000
            key "client-ip"
        }
    }
}
```

## Documentation

For complete documentation on built-in rate limiting, see:

- [Rate Limiting Configuration](https://docs.zentinelproxy.io/configuration/limits/)
- [Features: Rate Limiting](https://docs.zentinelproxy.io/features/#rate-limiting)

---

## Legacy Documentation

The following documentation is preserved for users still migrating from the agent.

### Protocol v2 Features

As of v0.2.0, the rate limiter agent supports protocol v2 with:

- **Capability negotiation**: Reports supported features during handshake
- **Health reporting**: Exposes health status with load metrics
- **Metrics export**: Counter and gauge metrics for monitoring
- **gRPC transport**: Optional high-performance gRPC transport
- **Lifecycle hooks**: Graceful shutdown and drain handling
- **Flow control**: Backpressure-aware request handling

### Overview

The Rate Limiter agent provides flexible traffic control using the token bucket algorithm. Protect your upstream services from traffic spikes and abuse.

### Features

- **Token Bucket Algorithm**: Industry-standard rate limiting with burst support
- **Multiple Key Types**: Limit by client IP, path, method, header value, a global key, or a composite of these
- **Graceful Handling**: Configurable behavior for limit exceeded scenarios

### Installation

#### Using Bundle (Recommended)

The easiest way to install this agent is via the Zentinel bundle command:

```bash
zentinel bundle install ratelimit
```

The bundle command downloads the correct binary for your platform and installs it to `~/.local/bin`, with its configuration in `~/.config/zentinel/agents/`. Run as root, or with a writable `/usr/local/bin` and `/etc`, it installs system-wide instead.

#### From Source

`zentinel-agent-ratelimit` is not published on crates.io, so `cargo install
zentinel-agent-ratelimit` does not work. Install from the repository instead:

```bash
cargo install --git https://github.com/zentinelproxy/zentinel-agent-ratelimit
```


#### Using Docker

```bash
docker pull ghcr.io/zentinelproxy/zentinel-agent-ratelimit:latest
```

### CLI Options

| Option | Env Var | Default | Description |
|--------|---------|---------|-------------|
| `--socket`, `-s` | `RATELIMIT_AGENT_SOCKET` | `/tmp/ratelimit-agent.sock` | UDS socket path |
| `--grpc-address` | `RATELIMIT_AGENT_GRPC_ADDRESS` | - | gRPC listen address (e.g., `0.0.0.0:50051`), used instead of the socket |
| `--config`, `-c` | `RATELIMIT_AGENT_CONFIG` | - | YAML rules file |
| `--default-rps` | `RATELIMIT_AGENT_DEFAULT_RPS` | `100` | Requests per second of the default rule (without `--config`) |
| `--default-burst` | `RATELIMIT_AGENT_DEFAULT_BURST` | `200` | Burst of the default rule |
| `--dry-run` | `RATELIMIT_AGENT_DRY_RUN` | `false` | Log instead of blocking |
| `--cleanup-interval` | `RATELIMIT_AGENT_CLEANUP_INTERVAL` | `60` | Seconds between sweeps of idle limiters |
| `--log-level`, `-l` | `RATELIMIT_AGENT_LOG_LEVEL` | `info` | Log level (`RUST_LOG` takes precedence) |

### Configuration

Add the agent to your Zentinel configuration and attach it to routes through an agent filter:

```kdl
agents {
    agent "ratelimit" type="rate_limit" {
        unix-socket "/var/run/zentinel/ratelimit.sock"
        events "request_headers"
        timeout-ms 100

        config {
            default { key "client_ip"; requests-per-second 100; burst 200 }
        }
    }
}

filters {
    filter "ratelimit" {
        type "agent"
        agent "ratelimit"
        failure-mode "closed"
    }
}
```

#### gRPC Transport (v2)

For higher throughput, use gRPC transport (start the agent with `--grpc-address`):

```kdl
agents {
    agent "ratelimit" type="rate_limit" {
        grpc "http://localhost:50051"
        events "request_headers"
        timeout-ms 100

        config {
            default { key "client_ip"; requests-per-second 100; burst 200 }
        }
    }
}
```

#### Configuration Options

The `config { }` block overlays the settings the agent was started with; a key it leaves out keeps its value, and an unknown key is rejected.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `default` | block | from `--default-rps` / `--default-burst` | The rule used when no other rule matches |
| `rules` | block | none | Named rules, each `key`, `requests-per-second`, `burst`, and optional `conditions`, `status-code`, `message` |
| `dry-run` | bool | `#false` | Log instead of blocking |

A rule's `key` is `client_ip`, `path`, `method` or `global` (header and composite keys are described in the agent's README); `conditions` holds `path-prefix`, `path`, `method` or `header`:

```kdl
agents {
    agent "ratelimit" type="rate_limit" {
        unix-socket "/var/run/zentinel/ratelimit.sock"
        events "request_headers"

        config {
            rules {
                uploads {
                    key "client_ip"
                    requests-per-second 10
                    burst 10
                    conditions { path-prefix "/api/v1/upload"; method "POST" }
                }
            }
        }
    }
}
```

### Response Headers

A request the agent blocks gets a 429 response (or the rule's `status-code`) with these headers:

| Header | Description |
|--------|-------------|
| `X-RateLimit-Limit` | The rule's requests per second |
| `X-RateLimit-Remaining` | Always `0` |
| `X-RateLimit-Reset` | Unix timestamp one second ahead |
| `Retry-After` | `1` |
