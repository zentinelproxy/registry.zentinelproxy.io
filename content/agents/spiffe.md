+++
title = "SPIFFE"
weight = 180
template = "agent.html"
path = "spiffe"
description = "SPIFFE/SPIRE workload identity authentication agent for zero-trust service-to-service communication."

[extra]
name = "spiffe"
repository = "zentinelproxy/zentinel-agent-spiffe"
binary_name = "zentinel-spiffe-agent"
install_cmd = "zentinel bundle install spiffe"
protocol_version = "v2"
description = "SPIFFE/SPIRE workload identity authentication agent for zero-trust service-to-service communication."
author = "Zentinel Core Team"
license = "Apache-2.0"
status = "stable"
category = "identity"
tags = ["security", "auth", "zero-trust", "spiffe", "mtls", "identity"]
min_zentinel_version = "26.12_15"
official = true
author_url = "https://github.com/zentinelproxy"
homepage = "https://zentinelproxy.io/agents/spiffe/"
bundle_group = "Identity agents"
language = "Rust"
+++

## Protocol v2 Features

As of v0.2.0, the SPIFFE agent supports protocol v2 with:

- **Capability negotiation**: Reports supported features during handshake
- **Health reporting**: Exposes health status with SPIRE connectivity awareness
- **Metrics export**: Counter metrics for authentications succeeded/failed
- **gRPC transport**: Optional high-performance gRPC transport via `--grpc-address`
- **Lifecycle hooks**: Graceful shutdown and drain handling

## Overview

The SPIFFE agent provides zero-trust workload identity authentication using SPIFFE (Secure Production Identity Framework for Everyone) and SPIRE (SPIFFE Runtime Environment). It validates incoming requests by extracting and verifying X.509 SVIDs (SPIFFE Verifiable Identity Documents) from client certificates.

## Features

### Authentication
- **X.509 SVID Validation**: Verify SPIFFE identity from client certificates
- **Trust Bundle Verification**: Validate certificates against SPIRE trust bundles
- **Certificate Expiry Checking**: Reject expired SVIDs

### Allowlist Matching
- **Exact Match**: Allow specific SPIFFE IDs
- **Prefix Match**: Allow SPIFFE IDs starting with a pattern
- **Trust Domain Match**: Allow all workloads from a trust domain
- **Regex Match**: Flexible pattern matching for complex policies

### Identity Propagation
- **Header Injection**: Pass verified identity to upstream services
- **Audit Logging**: Log authentication decisions with SPIFFE context

### Failure Handling
- **Fail-Closed**: Reject requests when identity cannot be verified (default)
- **Fail-Open**: Allow requests when SPIRE is unavailable
- **Cache Mode**: Accepted, currently the same as fail-closed

## Installation

### Using Bundle (Recommended)

The easiest way to install this agent is via the Zentinel bundle command:

```bash
zentinel bundle install spiffe
```

The bundle command downloads the correct binary for your platform and installs it to `~/.local/bin`, with its configuration in `~/.config/zentinel/agents/`. Run as root, or with a writable `/usr/local/bin` and `/etc`, it installs system-wide instead.

### From Source

`zentinel-agent-spiffe` is not published on crates.io, so `cargo install
zentinel-agent-spiffe` does not work. Install from the repository instead:

```bash
cargo install --git https://github.com/zentinelproxy/zentinel-agent-spiffe
```


## Quick Start

### Command Line

```bash
# Basic usage with SPIRE agent
zentinel-spiffe-agent \
  --socket /var/run/zentinel/spiffe.sock \
  --spire-socket /run/spire/sockets/agent.sock

# With verbose logging
zentinel-spiffe-agent \
  --socket /var/run/zentinel/spiffe.sock \
  --spire-socket /run/spire/sockets/agent.sock \
  --verbose
```

### Environment Variables

```bash
export AGENT_SOCKET="/var/run/zentinel/spiffe.sock"
export SPIRE_AGENT_SOCKET="/run/spire/sockets/agent.sock"
export SPIFFE_VERBOSE="true"
```

## Configuration

### Zentinel Proxy Configuration

The agent's settings are read only from the agent block's `config { }`, which the proxy sends on every connection; without one the agent runs with its defaults (mTLS not required, an empty allowlist that allows every SPIFFE ID). The lists under `allowlist` take one argument per entry, and a single argument arrives as a string, which the agent rejects. A configuration the agent rejects makes the proxy stop using it, and the filter's `failure-mode` applies.

> **Note:** From 0.5.0 the agent takes the client's identity only from the certificate chain Zentinel verified on a listener with `client-auth`, which Zentinel 26.12_15 and later pass to agents. It never reads a request header such as `X-Forwarded-Client-Cert` as a certificate, because the client sets it ([#5](https://github.com/zentinelproxy/zentinel-agent-spiffe/issues/5)). On a listener without `client-auth`, requests carry no identity and, with `require-mtls #true`, get 401. `tls { trust-forwarded-client-cert #true }` is refused.

The listener verifies the client against the SPIRE trust bundle:

```kdl
listeners {
    listener "mtls" {
        address "0.0.0.0:8443"
        protocol "https"
        tls {
            cert-file "/etc/zentinel/certs/server.crt"
            key-file "/etc/zentinel/certs/server.key"
            ca-file "/etc/zentinel/spire/bundle.pem"
            client-auth #true
        }
    }
}
```

```kdl
agents {
    agent "spiffe" type="auth" {
        unix-socket "/var/run/zentinel/spiffe.sock"
        events "request_headers"
        timeout-ms 100

        config {
            // SPIRE Workload API configuration
            spire {
                socket "/run/spire/sockets/agent.sock"
                bundle-refresh-interval 300
                api-timeout-ms 5000
            }

            // TLS settings
            tls {
                require-mtls #true
            }

            // SPIFFE ID allowlist
            allowlist {
                // Exact SPIFFE IDs
                exact "spiffe://example.org/frontend" "spiffe://example.org/api-gateway"

                // Prefix matching
                prefix "spiffe://example.org/services/" "spiffe://example.org/jobs/"

                // Allow entire trust domains
                trust-domains "example.org" "staging.example.org"

                // Regex patterns
                patterns "spiffe://example\\.org/team-[a-z]+/.*" "spiffe://.*\\.example\\.org/backend/.*"
            }

            // Failure handling
            failure {
                spire-unavailable "fail_closed"  // fail_closed, fail_open, cache
                validation-failure "reject"      // reject, log_and_allow
            }

            // Headers to inject on successful auth
            headers {
                spiffe-id "X-SPIFFE-Id"
                trust-domain "X-SPIFFE-Trust-Domain"
                workload-id "X-SPIFFE-Workload-Id"
                auth-method "X-Auth-Method"
                auth-timestamp "X-Auth-Timestamp"
            }

            // Audit logging
            audit {
                log-success #true
            }
        }
    }
}

filters {
    filter "spiffe" {
        type "agent"
        agent "spiffe"
        failure-mode "closed"
    }
}

routes {
    route "api" {
        matches { path-prefix "/api" }
        upstream "backend"
        filters "spiffe"
    }
}
```

`spire.svid-rotation-margin`, `failure.cache-ttl`, `audit.log-failures` and `audit.include-spiffe-id` are accepted but not used.

### Command Line Options

| Option | Environment | Description | Default |
|--------|-------------|-------------|---------|
| `--socket` | `AGENT_SOCKET` | Unix socket path | `/tmp/zentinel-spiffe.sock` |
| `--grpc-address` | `AGENT_GRPC_ADDRESS` | gRPC listen address (e.g., `0.0.0.0:50051`) | - |
| `--spire-socket` | `SPIRE_AGENT_SOCKET` | SPIRE agent socket | `/run/spire/sockets/agent.sock` |
| `--verbose` | `SPIFFE_VERBOSE` | Enable debug logging | `false` |

## How It Works

### Authentication Flow

```
1. Client connects to Zentinel with mTLS
2. Zentinel verifies the client certificate in the TLS handshake (listener with client-auth)
3. Zentinel passes the agent the verified chain in the request metadata (client_cert_chain)
4. Agent parses SPIFFE ID from certificate SAN URIs
5. Agent validates certificate against trust bundles (if connected to SPIRE)
6. Agent checks SPIFFE ID against allowlist
7. On success: inject identity headers, forward request
8. On failure: return 401/403 based on failure type
```

### SPIFFE ID Structure

```
spiffe://trust-domain/workload-path

Examples:
- spiffe://example.org/frontend
- spiffe://prod.example.org/services/orders
- spiffe://example.org/k8s/ns/default/sa/api-server
```

## Allowlist Configuration

The allowlist goes in the agent's `config { }` block. Each list takes one argument per entry; when all lists are empty, every SPIFFE ID is allowed.

### Exact Match

Allow specific SPIFFE IDs:

```kdl
agents {
    agent "spiffe" type="auth" {
        unix-socket "/var/run/zentinel/spiffe.sock"
        events "request_headers"

        config {
            allowlist {
                exact "spiffe://example.org/frontend" "spiffe://example.org/backend"
            }
        }
    }
}
```

### Prefix Match

Allow SPIFFE IDs starting with a pattern:

```kdl
agents {
    agent "spiffe" type="auth" {
        unix-socket "/var/run/zentinel/spiffe.sock"
        events "request_headers"

        config {
            allowlist {
                prefix "spiffe://example.org/services/" "spiffe://example.org/jobs/"
            }
        }
    }
}
```

### Trust Domain Match

Allow all workloads from specific trust domains:

```kdl
agents {
    agent "spiffe" type="auth" {
        unix-socket "/var/run/zentinel/spiffe.sock"
        events "request_headers"

        config {
            allowlist {
                trust-domains "example.org" "staging.example.org"
            }
        }
    }
}
```

### Regex Match

Flexible pattern matching:

```kdl
agents {
    agent "spiffe" type="auth" {
        unix-socket "/var/run/zentinel/spiffe.sock"
        events "request_headers"

        config {
            allowlist {
                patterns "spiffe://example\\.org/team-[a-z]+/.*" "spiffe://.*\\.example\\.org/services/orders.*"
            }
        }
    }
}
```

## Failure Modes

These settings go in the `failure` table of the agent's `config { }` block.

### Fail-Closed (Default)

Reject requests when identity cannot be verified:

```kdl
agents {
    agent "spiffe" type="auth" {
        unix-socket "/var/run/zentinel/spiffe.sock"
        events "request_headers"

        config {
            failure {
                spire-unavailable "fail_closed"
            }
        }
    }
}
```

### Fail-Open

Allow requests whose certificate fails validation (use with caution); `fail_open` turns any validation failure into an allow:

```kdl
agents {
    agent "spiffe" type="auth" {
        unix-socket "/var/run/zentinel/spiffe.sock"
        events "request_headers"

        config {
            failure {
                spire-unavailable "fail_open"
            }
        }
    }
}
```

### Cache Mode

`spire-unavailable "cache"` is accepted but currently behaves like `fail_closed`; `cache-ttl` is not used.

## Headers Added

On successful authentication:

| Header | Description | Example |
|--------|-------------|---------|
| `X-SPIFFE-Id` | Full SPIFFE ID | `spiffe://example.org/frontend` |
| `X-SPIFFE-Trust-Domain` | Trust domain | `example.org` |
| `X-SPIFFE-Workload-Id` | Workload path | `/frontend` |
| `X-Auth-Method` | Authentication method | `spiffe` |
| `X-Auth-Timestamp` | Unix timestamp | `1704067200` |

## Response Codes

| Status | Condition |
|--------|-----------|
| 401 | No client certificate |
| 401 | Invalid certificate |
| 401 | No SPIFFE ID in certificate |
| 401 | Certificate expired |
| 403 | SPIFFE ID not in allowlist |
| (passthrough) | Valid identity, request forwarded |

## Kubernetes Deployment

### With SPIRE

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: zentinel-spiffe-agent
spec:
  template:
    spec:
      containers:
        - name: spiffe-agent
          image: ghcr.io/zentinelproxy/zentinel-agent-spiffe:latest
          env:
            - name: AGENT_SOCKET
              value: /var/run/zentinel/spiffe.sock
            - name: SPIRE_AGENT_SOCKET
              value: /run/spire/sockets/agent.sock
          volumeMounts:
            - name: zentinel-socket
              mountPath: /var/run/zentinel
            - name: spire-socket
              mountPath: /run/spire/sockets
              readOnly: true
      volumes:
        - name: zentinel-socket
          emptyDir: {}
        - name: spire-socket
          hostPath:
            path: /run/spire/sockets
            type: Directory
```

### SPIRE Registration

Register workloads with SPIRE:

```bash
# Register the frontend service
spire-server entry create \
  -spiffeID spiffe://example.org/frontend \
  -parentID spiffe://example.org/node \
  -selector k8s:ns:default \
  -selector k8s:sa:frontend

# Register the backend service
spire-server entry create \
  -spiffeID spiffe://example.org/backend \
  -parentID spiffe://example.org/node \
  -selector k8s:ns:default \
  -selector k8s:sa:backend
```

## Bare Metal Deployment

### Systemd Service

```ini
[Unit]
Description=Zentinel SPIFFE Agent
After=network.target spire-agent.service
Requires=spire-agent.service

[Service]
Type=simple
ExecStart=/usr/local/bin/zentinel-spiffe-agent \
  --socket /var/run/zentinel/spiffe.sock \
  --spire-socket /run/spire/sockets/agent.sock
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

## Integration with Zentinel Hub

The SPIFFE agent works with Zentinel Hub for centralized fleet management. Hub uses SPIFFE for agent-to-hub mTLS authentication:

```yaml
# Hub configuration
grpc:
  tls:
    enabled: true
    cert_file: "/etc/zentinel-hub/certs/server.crt"
    key_file: "/etc/zentinel-hub/certs/server.key"
    require_client_cert: true
    spiffe:
      enabled: true
      agent_socket: "/run/spire/sockets/agent.sock"
      allowed_trust_domains: ["prod.example.org"]
      allowed_patterns: ["spiffe://.*\\.example\\.org/zentinel-agent/.*"]
```

## Security Recommendations

1. **Use fail-closed mode** in production for security-critical paths
2. **Minimize trust domain scope** - only allow required trust domains
3. **Use specific allowlists** - prefer exact or prefix matches over wildcards
4. **Monitor SPIRE health** - set up alerts for SPIRE agent connectivity
5. **Rotate SVIDs regularly** - configure short SVID TTLs in SPIRE
6. **Audit authentication** - enable success/failure logging
7. **Use separate trust domains** for production vs staging
8. **Validate certificate chains** when possible

## Troubleshooting

### No SPIFFE ID in Certificate

Ensure the certificate has a SPIFFE ID in the SAN URI:

```bash
openssl x509 -in cert.pem -noout -text | grep URI
# Should show: URI:spiffe://example.org/workload
```

### SPIRE Agent Connection Failed

Check SPIRE agent socket permissions:

```bash
ls -la /run/spire/sockets/agent.sock
# Should be accessible by the zentinel-spiffe-agent process
```

### Certificate Validation Failed

Verify trust bundles are available:

```bash
# Check SPIRE agent is running
systemctl status spire-agent

# Fetch trust bundle manually
spire-agent api fetch -socketPath /run/spire/sockets/agent.sock
```

## Related Agents

| Agent | Integration |
|-------|-------------|
| **Auth** | Combine SPIFFE with JWT/OIDC for user authentication |
| **WAF** | Add attack detection after identity verification |
| **Audit Logger** | Enhanced logging with SPIFFE identity context |

## Resources

- [GitHub Repository](https://github.com/zentinelproxy/zentinel-agent-spiffe)
- [SPIFFE Specification](https://spiffe.io/docs/latest/spiffe-about/overview/)
- [SPIRE Documentation](https://spiffe.io/docs/latest/spire-about/)
- [Zero Trust Architecture](https://www.nist.gov/publications/zero-trust-architecture)
