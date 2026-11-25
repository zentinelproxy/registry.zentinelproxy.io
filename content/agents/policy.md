+++
title = "Policy"
weight = 10
template = "agent.html"
path = "policy"
description = "Multi-language policy evaluation agent supporting Cedar and Rego/OPA for fine-grained authorization decisions."

[extra]
name = "policy"
version = "0.1.0"
repository = "zentinelproxy/zentinel-agent-policy"
binary_name = "zentinel-policy-agent"
protocol_version = "v2"
description = "Multi-language policy evaluation agent supporting Cedar and Rego/OPA for fine-grained authorization decisions."
author = "Zentinel Core Team"
license = "Apache-2.0"
status = "experimental"
category = "identity"
tags = ["policy", "access-control", "haskell", "dsl", "authorization"]
min_zentinel_version = "26.01.0"
official = true
author_url = "https://github.com/zentinelproxy"
homepage = "https://zentinelproxy.io/agents/policy/"
bundle_group = "Identity agents"
language = "Haskell"
+++

> **Experimental. It does not work with the Zentinel proxy today.** The agent uses its own socket framing, so it cannot complete an agent protocol v2 handshake with the proxy (see [Zentinel Proxy Configuration](#zentinel-proxy-configuration) below and the [README](https://github.com/zentinelproxy/zentinel-agent-policy#readme)).

## Overview

The Policy agent provides flexible authorization decisions using multiple policy languages. It supports both **Cedar** (AWS's policy language) and **Rego** (Open Policy Agent's language), allowing you to choose the policy engine that best fits your needs or use both together.

Written in Haskell for correctness and reliability, this agent evaluates policies by shelling out to the `cedar` and `opa` CLI tools, making it easy to use existing policies and benefit from the official policy engine implementations.

## Features

### Policy Languages

- **Cedar**: AWS's policy language for fine-grained access control
  - Intuitive permit/forbid syntax
  - Entity-based authorization model
  - Principal, action, resource, and context evaluation

- **Rego/OPA**: Open Policy Agent's declarative policy language
  - General-purpose policy language
  - Rich built-in functions
  - Package-based policy organization

### Core Features

- **Multi-Engine Support**: Use Cedar, Rego, or both simultaneously
- **Auto-Detection**: Automatically detect policy language from file extension
- **Decision Caching**: LRU cache with configurable TTL for fast repeated decisions
- **Input Mapping**: Flexible mapping from HTTP requests to policy inputs
- **Audit Logging**: Track all authorization decisions

### Protocol v2

- **Unix Domain Socket**: High-performance UDS transport
- **Health Reporting**: Automatic health status reporting to proxy
- **Metrics Export**: Built-in metrics (evaluations, allows, denies, cache hits)
- **Graceful Lifecycle**: Proper startup and shutdown handling

## Requirements

This agent requires external CLI tools for policy evaluation:

- **For Cedar policies**: Install the [cedar CLI](https://github.com/cedar-policy/cedar)
- **For Rego policies**: Install the [opa CLI](https://www.openpolicyagent.org/docs/latest/#running-opa)

```bash
# Install Cedar CLI (via cargo)
cargo install cedar-policy-cli

# Install OPA CLI (via homebrew on macOS)
brew install opa

# Or download OPA binary directly
curl -L -o opa https://openpolicyagent.org/downloads/latest/opa_linux_amd64_static
chmod +x opa && sudo mv opa /usr/local/bin/
```

## Installation

### Using Bundle

**Not available for this agent.** It is not part of the distribution bundle, so `zentinel bundle install` cannot fetch it. Build it from source as below.

### From Source

This agent is written in Haskell, not Rust. It is not published on Hackage, so
`cabal install zentinel-agent-policy` does not work — build it from a checkout:

```bash
git clone https://github.com/zentinelproxy/zentinel-agent-policy
cd zentinel-agent-policy
cabal build
```

## Quick Start

### Command Line

Policies are listed in the YAML configuration file (below); there is no flag for a policy file.

```bash
# Policies from policy.yaml, engine chosen from each file's extension
zentinel-policy-agent \
  --socket /var/run/zentinel/policy.sock \
  --config policy.yaml

# Force the Cedar engine
zentinel-policy-agent \
  --socket /var/run/zentinel/policy.sock \
  --engine cedar \
  --config policy.yaml
```

### Configuration File

Create a `policy.yaml` configuration file:

```yaml
engine: CedarEngine  # or RegoEngine, AutoEngine
policies:
  - type: file
    path: /etc/zentinel/policies/authz.cedar
default_decision: Deny
cache:
  enabled: true
  ttl_seconds: 60
  max_entries: 10000
socket: /var/run/zentinel/policy.sock
log_level: info
```

Then run:

```bash
zentinel-policy-agent --config policy.yaml
```

## Configuration

### Zentinel Proxy Configuration

> **Note:** The agent does not work with the Zentinel proxy today. It uses its own socket framing, so it cannot complete an agent protocol v2 handshake with the proxy. The configuration below is what the proxy expects once it does. The agent takes no settings from the proxy's `config { }` block; its settings come from its YAML file.

```kdl
agents {
    agent "policy" {
        unix-socket "/var/run/zentinel/policy.sock"
        events "request_headers"
        timeout-ms 100
    }
}

filters {
    filter "policy" {
        type "agent"
        agent "policy"
        failure-mode "closed"
    }
}

routes {
    route "api" {
        matches { path-prefix "/api" }
        upstream "backend"
        filters "policy"
    }
}
```

### Command Line Options

| Option | Environment | Description | Default |
|--------|-------------|-------------|---------|
| `-s`, `--socket` | `AGENT_SOCKET` | Unix socket path | `/tmp/zentinel-policy.sock` |
| `-c`, `--config` | `POLICY_CONFIG` | Path to YAML config file | - |
| `-e`, `--engine` | `POLICY_ENGINE` | Engine: `cedar`, `rego` (or `opa`), `auto` | `auto` |
| `-l`, `--log-level` | `LOG_LEVEL` | Log level: debug, info, warn, error | `info` |
| `-p`, `--policy-dir` | - | Parsed but not used | - |

### Configuration File Options

```yaml
# Policy engine: CedarEngine, RegoEngine, or AutoEngine (detect from file extension)
engine: AutoEngine

# Socket path for Zentinel proxy connection
socket: /var/run/zentinel/policy.sock

# Policy sources
policies:
  - type: file
    path: /etc/zentinel/policies/authz.cedar
  - type: file
    path: /etc/zentinel/policies/rbac.rego
  - type: inline
    content: |
      permit(principal, action, resource)
      when { resource.path like "/public/*" };

# Default decision when no policy matches or on error: Allow or Deny
default_decision: Deny

# Decision caching
cache:
  enabled: true
  ttl_seconds: 60
  max_entries: 10000

# Logging
log_level: info

# Audit logging
audit:
  enabled: true
  include_input: true
  include_policies: false
```

`input_mapping` is decoded with generic instances (Haskell field and constructor names). Without it, the principal comes from the `X-User-ID` header, the resource from the path pattern `/api/{resource_type}/{resource_id}`, and the action from the method (`GET` read, `POST` create, `PUT`/`PATCH` update, `DELETE` delete, otherwise access).

## Policy Examples

### Cedar Policy

```cedar
// Allow authenticated users to read any resource
permit(
    principal,
    action == Action::"read",
    resource
);

// Allow users to modify their own resources
permit(
    principal,
    action,
    resource
) when {
    resource.owner == principal
};

// Admins can do anything
permit(
    principal,
    action,
    resource
) when {
    principal.role == "admin"
};

// Deny access to admin paths for non-admins
forbid(
    principal,
    action,
    resource
) when {
    resource.path like "/admin/*" &&
    principal.role != "admin"
};
```

### Rego Policy

```rego
package zentinel.authz

import future.keywords.if
import future.keywords.in

default allow := false

# Allow authenticated users to read
allow if {
    input.action == "read"
    input.principal.id != "anonymous"
}

# Allow users to modify their own resources
allow if {
    input.resource.owner == input.principal.id
}

# Admins can do anything
allow if {
    "admin" in input.principal.roles
}

# Deny access to admin paths for non-admins
deny if {
    startswith(input.resource.path, "/admin/")
    not "admin" in input.principal.roles
}

# Final decision
decision := "allow" if {
    allow
    not deny
}

decision := "deny" if {
    not allow
}

decision := "deny" if {
    deny
}
```

## Input Format

The agent constructs a policy input from each HTTP request:

### Cedar Request Format

```json
{
  "principal": "User::\"user-123\"",
  "action": "Action::\"read\"",
  "resource": "Resource::\"/api/documents/456\"",
  "context": {
    "method": "GET",
    "path": "/api/documents/456",
    "headers": {
      "content-type": "application/json"
    }
  }
}
```

### Rego Input Format

```json
{
  "principal": {
    "id": "user-123",
    "type": "User",
    "attributes": {}
  },
  "action": "read",
  "method": "GET",
  "resource": {
    "id": "456",
    "type": "Document",
    "path": "/api/documents/456",
    "attributes": {}
  },
  "context": {
    "headers": {"content-type": "application/json"},
    "query": {}
  }
}
```

## Decision Caching

The agent caches policy decisions to improve performance for repeated requests:

- **Cache Key**: Hash of (principal, action, resource, relevant context)
- **TTL**: Configurable expiration time (default 60 seconds)
- **LRU Eviction**: Least-recently-used entries evicted when cache is full
- **Invalidation**: Cache clears on policy reload

Caching is important for performance since each uncached evaluation spawns a subprocess. The default TTL of 60 seconds and 10,000 max entries provide good coverage for most workloads.

```yaml
cache:
  enabled: true
  ttl_seconds: 60
  max_entries: 10000
```

## Metrics

The agent reports the following metrics:

| Metric | Type | Description |
|--------|------|-------------|
| `policy_evaluations_total` | Counter | Total policy evaluations |
| `policy_allow_total` | Counter | Total allow decisions |
| `policy_deny_total` | Counter | Total deny decisions |
| `policy_cache_hits_total` | Counter | Cache hits |
| `policy_cache_misses_total` | Counter | Cache misses |
| `policy_errors_total` | Counter | Evaluation errors |
| `policy_in_flight` | Gauge | Current in-flight evaluations |
| `policy_cache_entries` | Gauge | Current cache size |

## Response Codes

| Status | Condition |
|--------|-----------|
| 403 | Policy denied the request |
| (passthrough) | Policy allowed the request |

On denial, the agent returns:
```
403 Forbidden
Access denied by policy
```

## Health Status

The agent reports health status including:

- Current load (in-flight requests)
- Average evaluation latency
- Error rate
- Cache statistics

Health degrades to "degraded" when:
- Error rate exceeds 10% of total evaluations
- In-flight requests exceed 80

## Comparison with Auth Agent

| Feature | Policy Agent | Auth Agent |
|---------|--------------|------------|
| Focus | Authorization only | AuthN + AuthZ |
| Cedar Support | Full | Basic (embedded) |
| Rego/OPA Support | Full | No |
| Authentication | No | JWT, OIDC, SAML, mTLS, API keys |
| Session Management | No | Yes |
| Use Case | Dedicated policy evaluation | All-in-one auth |

**Use Policy Agent when:**
- You need advanced Cedar or Rego policies
- You have separate authentication (handled by Auth agent or upstream)
- You want dedicated policy evaluation with caching
- You're migrating existing OPA/Cedar policies

**Use [Auth Agent](/agents/auth/) when:**
- You need authentication AND authorization
- Basic Cedar policies are sufficient
- You want a single agent for all auth concerns

## Combining with Auth Agent

For complex setups, use both agents:

```kdl
agents {
    // Auth agent handles authentication
    agent "auth" type="auth" {
        unix-socket "/var/run/zentinel/auth.sock"
        events "request_headers"
        timeout-ms 100
    }

    // Policy agent handles fine-grained authorization
    agent "policy" {
        unix-socket "/var/run/zentinel/policy.sock"
        events "request_headers"
        timeout-ms 100
    }
}

filters {
    filter "auth" {
        type "agent"
        agent "auth"
        failure-mode "closed"
    }
    filter "policy" {
        type "agent"
        agent "policy"
        failure-mode "closed"
    }
}

routes {
    route "api" {
        matches { path-prefix "/api" }
        upstream "backend"
        // Auth runs first (authenticates), then policy (authorizes)
        filters "auth" "policy"
    }
}
```

The Auth agent authenticates the user and adds headers like `X-User-Id`, which the Policy agent then uses for authorization decisions.

## Related Agents

| Agent | Integration |
|-------|-------------|
| [Auth](/agents/auth/) | Authentication + basic authorization |
| [WAF](/agents/waf/) | Combine policy with attack detection |
| [Denylist](/agents/denylist/) | Block IPs before policy evaluation |

## Resources

- [GitHub Repository](https://github.com/zentinelproxy/zentinel-agent-policy)
- [Cedar Policy Language](https://www.cedarpolicy.com/)
- [Open Policy Agent](https://www.openpolicyagent.org/)
- [Rego Language Reference](https://www.openpolicyagent.org/docs/latest/policy-language/)
