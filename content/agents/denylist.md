+++
title = "Denylist"
weight = 200
template = "agent.html"
path = "denylist"
description = "Block requests by client IP or CIDR range, path prefix or User-Agent, with an IP allowlist that overrides IP rules."

[extra]
name = "denylist"
repository = "zentinelproxy/zentinel-agent-denylist"
binary_name = "zentinel-denylist-agent"
install_cmd = "zentinel bundle install denylist"
protocol_version = "v2"
description = "Block requests by client IP or CIDR range, path prefix or User-Agent, with an IP allowlist that overrides IP rules."
author = "Zentinel Core Team"
license = "Apache-2.0"
status = "stable"
category = "core"
tags = ["security", "filtering", "core"]
min_zentinel_version = "26.01.0"
official = true
author_url = "https://github.com/zentinelproxy"
homepage = "https://zentinelproxy.io/agents/denylist/"
bundle_group = "Core agents"
language = "Rust"
+++

## Protocol v2 Features

As of v0.2.0, the Denylist agent supports protocol v2 with:

- **Capability negotiation**: Reports supported features during handshake
- **Health reporting**: Exposes health status for monitoring
- **Metrics export**: Counter metrics for requests processed and blocked
- **gRPC transport**: Optional high-performance gRPC transport via `--grpc-address`
- **Lifecycle hooks**: Graceful shutdown and drain handling

## Overview

The Denylist agent blocks requests based on the client IP address or CIDR range, the request path, or the User-Agent. Use it to shut out known-bad clients, paths or tools without writing a WAF rule.

## Features

- **IP Blocking**: Block individual IPs or CIDR ranges, IPv4 and IPv6
- **Allowlist**: Allowed IPs and ranges take precedence over IP blocks, for default-deny setups
- **User-Agent Blocking**: Block known bad bots, scrapers, and scanners by User-Agent substring
- **Path Blocking**: Block requests by path prefix
- **Proxy-side configuration**: Set the lists in the agent's `config { }` block
- **Metrics**: Count requests processed and blocked

## Installation

### Using Bundle (Recommended)

The easiest way to install this agent is via the Zentinel bundle command:

```bash
zentinel bundle install denylist
```

The bundle command downloads the correct binary for your platform and installs it to `~/.local/bin`, with its configuration in `~/.config/zentinel/agents/`. Run as root, or with a writable `/usr/local/bin` and `/etc`, it installs system-wide instead.

### From Source

`zentinel-agent-denylist` is not published on crates.io, so `cargo install
zentinel-agent-denylist` does not work. Install from the repository instead:

```bash
cargo install --git https://github.com/zentinelproxy/zentinel-agent-denylist
```


### Using Docker

```bash
docker pull ghcr.io/zentinelproxy/zentinel-agent-denylist:latest
```

### Docker Compose

```yaml
services:
  denylist-agent:
    image: ghcr.io/zentinelproxy/zentinel-agent-denylist:latest
    volumes:
      - /var/run/zentinel:/var/run/zentinel
    command:
      - --socket=/var/run/zentinel/denylist.sock
      - --block-paths=/admin,/.env
```

## Configuration

The agent reads no config file. Its rules come from command-line flags and, in Zentinel 26.10_8 and later, from the agent's `config { }` block in the proxy configuration. Attach the agent to routes through an agent filter:

```kdl
agents {
    agent "denylist" type="custom" {
        unix-socket "/var/run/zentinel/denylist.sock"
        events "request_headers"
        timeout-ms 50

        config {
            block-ips "192.0.2.10" "198.51.100.0/24"
            block-paths "/admin" "/.env" "/.git"
            block-user-agents "sqlmap" "nikto"
        }
    }
}

filters {
    filter "denylist" {
        type "agent"
        agent "denylist"
        failure-mode "closed"
    }
}

routes {
    route "default" {
        matches { path-prefix "/" }
        upstream "backend"
        filters "denylist"
    }
}
```

With `failure-mode "closed"` the filter rejects requests while the agent is unreachable; `"open"` forwards them unchecked.

### Configuration Options

| Option | Type | Description |
|--------|------|-------------|
| `block-ips` | list of strings | IP addresses or CIDR ranges to block |
| `allow-ips` | list of strings | IP addresses or CIDR ranges never blocked by an IP rule; they take precedence over `block-ips` |
| `block-paths` | list of strings | Path prefixes to block (case-sensitive prefix match on the request URI, query string included) |
| `block-user-agents` | list of strings | Substrings to block in the `User-Agent` header (case-insensitive) |

A list the block sets replaces the flag of the same name; a list it leaves out keeps the flag's value. An unknown key, an invalid IP or CIDR entry, or an empty path or User-Agent entry rejects the whole block, and the agent keeps its current lists. A list with one entry may be written as a single string.

### Command Line Options

| Option | Description | Default |
|--------|-------------|---------|
| `--socket`, `-s` | Unix socket path | `/tmp/zentinel-denylist.sock` |
| `--grpc-address` | gRPC listen address (e.g., `0.0.0.0:50051`), used instead of the socket | - |
| `--block-ips` | Comma-separated IPs or CIDR ranges to block (invalid entries are skipped with a warning) | - |
| `--allow-ips` | Comma-separated IPs or CIDR ranges that IP rules never block | - |
| `--block-paths` | Comma-separated path prefixes to block | - |
| `--block-user-agents` | Comma-separated User-Agent substrings to block | - |
| `--verbose`, `-v` | Enable debug logging | `false` |

## How Requests Are Checked

For each request the agent checks, in order, and stops at the first match:

1. **Client IP.** Plain addresses (`192.0.2.10`, `2001:db8::1`) and CIDR ranges (`192.0.2.0/24`, `2001:db8::/32`). An `allow-ips` match wins over any `block-ips` match. `0.0.0.0/0` covers IPv4 only; add `::/0` for IPv6.
2. **Path.** The request URI starts with a `block-paths` entry. Entries are compared as given, without normalization or patterns.
3. **User-Agent.** The first `User-Agent` value contains a `block-user-agents` entry, ignoring case.

`allow-ips` exempts an address from IP rules only; path and User-Agent rules still apply to it. Rules are not reloaded from a file: change the `config { }` block (the proxy sends it again on every connection) or restart the agent with new flags.

## Response

A blocked request gets `403 Forbidden` with a plain-text body naming the rule, for example:

```http
HTTP/1.1 403 Forbidden

IP 192.0.2.10 is blocked
```

The reason is also attached as `deny_reason` routing metadata. The agent reports `denylist_requests_total` and `denylist_requests_blocked_total` through the protocol's metrics.

## Test Payloads

Start the agent with a few rules:

```bash
zentinel-denylist-agent --socket /var/run/zentinel/denylist.sock \
  --block-ips "127.0.0.2" \
  --block-paths "/.env" \
  --block-user-agents "sqlmap"
```

```bash
# Path rule (should be blocked)
curl -i http://localhost:8080/.env

# User-Agent rule (should be blocked)
curl -i -A "sqlmap/1.7" http://localhost:8080/api/test
```

## Examples

### Default Deny

Block every address and allow only known ranges:

```kdl
agents {
    agent "denylist" type="custom" {
        unix-socket "/var/run/zentinel/denylist.sock"
        events "request_headers"

        config {
            block-ips "0.0.0.0/0" "::/0"
            allow-ips "203.0.113.10" "198.51.100.0/24"
        }
    }
}
```

### Block Security Scanners and Sensitive Paths

```kdl
agents {
    agent "denylist" type="custom" {
        unix-socket "/var/run/zentinel/denylist.sock"
        events "request_headers"

        config {
            block-user-agents "sqlmap" "nikto" "nessus" "masscan" "zgrab" "gobuster"
            block-paths "/.env" "/.git" "/wp-config.php" "/actuator"
        }
    }
}
```

## Related Agents

| Agent | Integration |
|-------|-------------|
| **Auth** | Block IPs before auth processing |
| **WAF** | Combine with attack detection |
| **ModSecurity** | Full WAF with IP reputation |

> **Note:** For country-level blocking, use [Zentinel's built-in GeoIP filtering](https://docs.zentinelproxy.io/configuration/filters/#geoip-filter) instead.
