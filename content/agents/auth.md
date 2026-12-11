+++
title = "Auth"
weight = 30
template = "agent.html"
path = "auth"
description = "Authentication and authorization agent supporting JWT, OIDC, API keys, Basic auth, SAML SSO and Cedar policies."

[extra]
name = "auth"
repository = "zentinelproxy/zentinel-agent-auth"
binary_name = "zentinel-auth-agent"
install_cmd = "cargo install --git https://github.com/zentinelproxy/zentinel-agent-auth"
protocol_version = "v2"
description = "Authentication and authorization agent supporting JWT, OIDC, API keys, Basic auth, SAML SSO and Cedar policies."
author = "Zentinel Core Team"
license = "Apache-2.0"
status = "stable"
category = "identity"
tags = ["auth", "jwt", "oauth", "rbac", "api-key", "identity"]
min_zentinel_version = "26.01.0"
official = true
author_url = "https://github.com/zentinelproxy"
homepage = "https://zentinelproxy.io/agents/auth/"
bundle_group = "Identity agents"
language = "Rust"
+++

## Overview

The Auth agent provides comprehensive authentication and authorization for your services. It supports JWT, OIDC/OAuth 2.0, API keys, Basic auth and SAML SSO. Authorization is powered by the Cedar policy engine for fine-grained access control. mTLS client certificates and token exchange are not available: a configuration that enables either is refused (see below).

## Features

### Authentication (AuthN)
- **JWT Validation**: Verify JWTs with HS256, RS256, ES256 algorithms
- **OIDC/OAuth 2.0**: OpenID Connect with automatic JWKS key rotation
- **API Keys**: Simple header-based authentication
- **Basic Auth**: Username/password authentication (RFC 7617)
- **SAML SSO**: Enterprise single sign-on with SP-initiated flow
- **mTLS Client Certificates**: present in the code but refused when enabled (see below)

### Authorization (AuthZ)
- **Cedar Policy Engine**: Policy-as-code authorization (principal, action, resource evaluation)

### Token Services
- **Token Exchange (RFC 8693)**: present in the code but refused when enabled (see below)

### General
- **Session Persistence**: Built-in session store using embedded database
- **Claims Forwarding**: Pass validated claims/attributes to upstream services
- **Fail-Open Mode**: Graceful degradation for non-critical paths

### Protocol v2
- **gRPC Transport**: High-performance gRPC transport for production deployments
- **Health Reporting**: Automatic health status reporting to proxy
- **Metrics Export**: Built-in metrics (auth success/failure rates, request counts)
- **Capability Negotiation**: Dynamic feature discovery during handshake
- **Graceful Lifecycle**: Proper drain and shutdown handling

## Installation

### Using Bundle

**Not available for this agent.** It is not part of the distribution bundle, so `zentinel bundle install` cannot fetch it. Build it from source as below.

### From Source

`zentinel-agent-auth` is not published on crates.io, so `cargo install
zentinel-agent-auth` does not work. Install from the repository instead:

```bash
cargo install --git https://github.com/zentinelproxy/zentinel-agent-auth
```


## Quick Start

### Command Line

```bash
# UDS transport (default)
zentinel-auth-agent \
  --socket /var/run/zentinel/auth.sock \
  --jwt-secret "your-secret-key-at-least-32-characters"

# gRPC transport (v2 protocol)
zentinel-auth-agent \
  --grpc-address "[::1]:50051" \
  --jwt-secret "your-secret-key-at-least-32-characters"

# With API keys
zentinel-auth-agent \
  --socket /var/run/zentinel/auth.sock \
  --api-keys "sk_live_abc123:production,sk_test_xyz:development"

# With Basic auth (user:bcrypt-hash pairs, e.g. from `htpasswd -nbB user password`)
zentinel-auth-agent \
  --socket /var/run/zentinel/auth.sock \
  --basic-auth-users 'admin:$2y$05$Cqx2TDOpYlUfFzE9E4wzIeRphTG.VlpbCuHZhjw5wfD5TQbEstx5i'
```

### Environment Variables

```bash
export AGENT_SOCKET="/var/run/zentinel/auth.sock"
export JWT_SECRET="your-secret-key-at-least-32-characters"
export JWT_ALGORITHM="HS256"
export JWT_ISSUER="https://auth.example.com"
export API_KEYS="sk_live_abc123:production"
```

## Configuration

### Zentinel Proxy Configuration

The agent block's `config { }` is sent to the agent on every connection and
applied over its command-line flags. `api-keys` and `basic-auth-users` are
lists: give one argument per entry (a single argument arrives as a string,
which the agent rejects). A configuration the agent rejects makes the proxy
stop using it, and the filter's `failure-mode` applies.

```kdl
agents {
    // UDS transport
    agent "auth" type="auth" {
        unix-socket "/var/run/zentinel/auth.sock"
        events "request_headers"
        timeout-ms 100

        config {
            // JWT configuration
            jwt-secret "your-secret-key-at-least-32-characters"
            jwt-algorithm "HS256"
            jwt-issuer "https://auth.example.com"
            jwt-audience "my-api"

            // API keys (key:name pairs, one argument each)
            api-keys "sk_live_abc123:production" "sk_test_xyz:staging"
            api-key-header "X-API-Key"

            // Basic auth (user:bcrypt-hash pairs, one argument each)
            basic-auth-users "admin:$2y$05$Cqx2TDOpYlUfFzE9E4wzIeRphTG.VlpbCuHZhjw5wfD5TQbEstx5i" "readonly:$2y$05$nM6ZInHwf/jWy4a0ceKMc.xR87p3alOnGlMbJz95pacGhX.vdTA9u"

            // Headers added on successful auth
            user-id-header "X-User-Id"
            auth-method-header "X-Auth-Method"

            // Behavior
            fail-open #false
        }
    }
}

filters {
    filter "auth" {
        type "agent"
        agent "auth"
        failure-mode "closed"
    }
}

routes {
    route "api" {
        matches { path-prefix "/api" }
        upstream "backend"
        filters "auth"
    }
}
```

#### gRPC Transport (v2)

```kdl
agents {
    agent "auth" type="auth" {
        grpc "127.0.0.1:50051"
        events "request_headers"
        timeout-ms 100
    }
}
```

### Command Line Options

| Option | Environment | Description | Default |
|--------|-------------|-------------|---------|
| `--socket` | `AGENT_SOCKET` | Unix socket path | `/tmp/zentinel-auth.sock` |
| `--grpc-address` | `GRPC_ADDRESS` | gRPC listen address (v2 protocol) | - |
| `--jwt-secret` | `JWT_SECRET` | JWT secret key (HS256) | - |
| `--jwt-public-key` | `JWT_PUBLIC_KEY` | JWT public key file (RS256/ES256) | - |
| `--jwt-algorithm` | `JWT_ALGORITHM` | Algorithm: HS256, HS384, HS512, RS256, RS384, RS512, ES256, ES384 | `HS256` |
| `--jwt-issuer` | `JWT_ISSUER` | Required issuer claim | - |
| `--jwt-audience` | `JWT_AUDIENCE` | Required audience claim | - |
| `--api-keys` | `API_KEYS` | API keys as `key:name,key:name` | - |
| `--api-key-header` | `API_KEY_HEADER` | API key header name | `X-API-Key` |
| `--basic-auth-users` | `BASIC_AUTH_USERS` | Users as `user:hash,user:hash` (bcrypt hashes) | - |
| `--basic-auth-allow-plaintext` | `BASIC_AUTH_ALLOW_PLAINTEXT` | Accept plain-text passwords in `--basic-auth-users` (not recommended) | `false` |
| `--user-id-header` | `USER_ID_HEADER` | Header for user ID | `X-User-Id` |
| `--auth-method-header` | `AUTH_METHOD_HEADER` | Header for auth method | `X-Auth-Method` |
| `--fail-open` | `FAIL_OPEN` | Allow on auth failure | `false` |

## Authentication Methods

### JWT/Bearer Token

```bash
# Configure with HS256 secret
zentinel-auth-agent --jwt-secret "your-32-char-minimum-secret-key"

# Configure with RS256 public key
zentinel-auth-agent --jwt-algorithm RS256 --jwt-public-key /path/to/public.pem

# With issuer and audience validation
zentinel-auth-agent \
  --jwt-secret "secret" \
  --jwt-issuer "https://auth.example.com" \
  --jwt-audience "my-api"
```

Client request:
```bash
curl -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..." http://localhost:8080/api
```

### API Key

```bash
zentinel-auth-agent --api-keys "sk_live_abc123:production,sk_test_xyz:development"
```

Client request:
```bash
curl -H "X-API-Key: sk_live_abc123" http://localhost:8080/api
```

### Basic Auth

```bash
# admin:secretpass, hashed with `htpasswd -nbB admin secretpass`
zentinel-auth-agent --basic-auth-users 'admin:$2y$05$Cqx2TDOpYlUfFzE9E4wzIeRphTG.VlpbCuHZhjw5wfD5TQbEstx5i'
```

Client request:
```bash
curl -u "admin:secretpass" http://localhost:8080/api
```

### OIDC/OAuth 2.0

OIDC authentication with automatic JWKS key fetching and rotation:

```kdl
agents {
    agent "auth" type="auth" {
        unix-socket "/var/run/zentinel/auth.sock"
        events "request_headers"

        config {
            oidc {
                enabled #true
                issuer "https://auth.example.com"
                jwks-url "https://auth.example.com/.well-known/jwks.json"
                audience "my-api"
                required-scopes "read" "write"
                jwks-refresh-secs 3600
            }
        }
    }
}
```

Client request:
```bash
curl -H "Authorization: Bearer <oauth2-access-token>" http://localhost:8080/api
```

#### OIDC Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `enabled` | bool | `false` | Enable OIDC authentication |
| `issuer` | string | *required* | Expected token issuer |
| `jwks-url` | string | *required* | URL to fetch JWKS |
| `audience` | string | - | Expected audience claim |
| `required-scopes` | array | `[]` | Scopes that must be present; give two or more as separate arguments (a single scope arrives as a string, which the agent rejects) |
| `jwks-refresh-secs` | int | `3600` | JWKS cache refresh interval |
| `clock-skew-secs` | int | `30` | Clock tolerance |
| `user-id-claim` | string | `sub` | Claim used as the user ID |
| `scope-claim` | string | `scope` | Claim holding the scopes |
| `allowed-algorithms` | array | from the JWKS keys | Accepted token `alg` values; `none` and `HS*` are refused |
| `jwks-min-refetch-secs` | int | `60` | Shortest interval between refetches for an unknown `kid` |
| `jwks-fetch-timeout-ms` | int | `5000` | JWKS fetch timeout |

#### OIDC Provider Examples

Each `oidc` block below goes inside the agent's `config { }` block, as in the example above.

**Auth0:**
```fragment,kdl
oidc {
    enabled #true
    issuer "https://your-tenant.auth0.com/"
    jwks-url "https://your-tenant.auth0.com/.well-known/jwks.json"
    audience "https://your-api.example.com"
}
```

**Okta:**
```fragment,kdl
oidc {
    enabled #true
    issuer "https://your-org.okta.com/oauth2/default"
    jwks-url "https://your-org.okta.com/oauth2/default/v1/keys"
    audience "api://your-api"
}
```

**Azure AD:**
```fragment,kdl
oidc {
    enabled #true
    issuer "https://login.microsoftonline.com/{tenant-id}/v2.0"
    jwks-url "https://login.microsoftonline.com/{tenant-id}/discovery/v2.0/keys"
    audience "api://{client-id}"
}
```

### mTLS Client Certificates

The agent has an mTLS module, but a configuration that enables it (`mtls { enabled #true }` in `config { }`) is rejected whole: the module reads the client certificate from a request header and does not verify its chain, and the proxy neither sets nor strips that header, so any client could claim any certificate ([#6](https://github.com/zentinelproxy/zentinel-agent-auth/issues/6)). It stays refused until the agent protocol carries the certificate the proxy verified in the TLS handshake.

To require client certificates now, verify them in the proxy listener:

```kdl
listeners {
    listener "https" {
        address "0.0.0.0:443"
        protocol "https"
        tls {
            cert-file "/etc/zentinel/certs/server.crt"
            key-file "/etc/zentinel/certs/server.key"
            ca-file "/etc/ssl/ca.crt"
            client-auth #true
        }
    }
}
```

> **Note:** This KDL block configures the Zentinel proxy listener, not the auth agent. The verified certificate is not passed to the agent.

## SAML SSO

The agent supports SAML 2.0 SP-initiated SSO with built-in session persistence.

### SAML Configuration

The agent reads the IdP's SAML response from the request body at the ACS path, so the agent subscribes to `request_body` as well.

```kdl
agents {
    agent "auth" type="auth" {
        unix-socket "/var/run/zentinel/auth.sock"
        events "request_headers" "request_body"

        config {
            saml {
                enabled #true

                // Service Provider settings
                entity-id "https://app.example.com/sp"
                acs-url "https://app.example.com/saml/acs"
                acs-path "/saml/acs"

                // Identity Provider settings
                idp-sso-url "https://idp.example.com/sso"
                idp-entity-id "https://idp.example.com"
                // Every response must be signed with this certificate
                idp-certificate-pem """
                    -----BEGIN CERTIFICATE-----
                    MIIC...
                    -----END CERTIFICATE-----
                    """

                // Session settings
                session-ttl-secs 28800  // 8 hours
                session-store-path "/var/lib/zentinel-auth/sessions.redb"

                // Cookie settings
                session-cookie-name "zentinel_saml_session"
                cookie-secure #true
                cookie-http-only #true
                cookie-same-site "Lax"

                // Attribute mapping (SAML attribute -> HTTP header)
                attribute-mapping {
                    "email" "X-Auth-Email"
                    "groups" "X-Auth-Groups"
                    "department" "X-Auth-Department"
                }

                // Path protection
                protected-paths "/app" "/api" "/admin"
                excluded-paths "/health" "/metrics" "/public"
            }
        }
    }
}
```

### SAML Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `enabled` | bool | `false` | Enable SAML authentication |
| `entity-id` | string | *required* | SP entity ID |
| `acs-url` | string | *required* | Assertion Consumer Service URL |
| `acs-path` | string | `/saml/acs` | ACS path for matching |
| `idp-sso-url` | string | - | IdP SSO endpoint |
| `idp-entity-id` | string | - | IdP entity ID |
| `idp-certificate-pem` | string | - | IdP signing certificate (PEM); requires `idp-entity-id`. This or `idp-metadata-xml` is required |
| `idp-metadata-xml` | string | - | IdP metadata XML containing its signing certificate (alternative to `idp-certificate-pem`) |
| `protected-paths` | array | all paths | Path prefixes that require a SAML session |
| `excluded-paths` | array | `[]` | Path prefixes never protected |
| `session-ttl-secs` | int | `28800` | Session lifetime (8 hours) |
| `session-store-path` | string | `/var/lib/zentinel-auth/sessions.redb` | Session database path |
| `clock-skew-secs` | int | `300` | Clock tolerance (5 minutes) |
| `attribute-mapping` | object | `{}` | Map SAML attributes to headers |

`idp-metadata-url` is accepted but not fetched, so it does not supply the signing certificate; a configuration without `idp-certificate-pem` or `idp-metadata-xml` is rejected.

### SAML Authentication Flow

```
1. User visits protected resource without session
2. Agent redirects to IdP with SAML AuthnRequest and sets a signed request cookie
3. User authenticates at IdP
4. IdP posts SAML Response to ACS endpoint
5. Agent checks the response answers a request in that browser's cookie, validates the assertion, creates session
6. User redirected to original URL with session cookie
7. Subsequent requests validated via session
```

From 0.3.2, a SAML response is accepted only from the browser that started the login: the agent binds each AuthnRequest to a signed cookie (`<session-cookie-name>_request`, 10 minutes, `HttpOnly`, and `SameSite=None; Secure` with `cookie-secure`, because the IdP's response is a cross-site POST). Nothing is stored per redirect, so unauthenticated requests cannot push out real users' pending logins. The signing key lives in memory, so a login in progress when the agent restarts has to be retried.

### IdP Setup Examples

Each `saml` block below goes inside the agent's `config { }` block, as in the example above. Copy the IdP's signing certificate into `idp-certificate-pem`.

#### Okta

```fragment,kdl
saml {
    enabled #true
    entity-id "https://app.example.com/sp"
    acs-url "https://app.example.com/saml/acs"
    idp-sso-url "https://your-org.okta.com/app/your-app/exk.../sso/saml"
    idp-entity-id "http://www.okta.com/exk..."
    idp-certificate-pem "-----BEGIN CERTIFICATE-----\nMIIC...\n-----END CERTIFICATE-----"
}
```

#### Azure AD

```fragment,kdl
saml {
    enabled #true
    entity-id "https://app.example.com/sp"
    acs-url "https://app.example.com/saml/acs"
    idp-sso-url "https://login.microsoftonline.com/{tenant}/saml2"
    idp-entity-id "https://sts.windows.net/{tenant}/"
    idp-certificate-pem "-----BEGIN CERTIFICATE-----\nMIIC...\n-----END CERTIFICATE-----"
    attribute-mapping {
        "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress" "X-Auth-Email"
    }
}
```

#### Keycloak

```fragment,kdl
saml {
    enabled #true
    entity-id "https://app.example.com/sp"
    acs-url "https://app.example.com/saml/acs"
    idp-sso-url "https://keycloak.example.com/realms/myrealm/protocol/saml"
    idp-entity-id "https://keycloak.example.com/realms/myrealm"
    idp-certificate-pem "-----BEGIN CERTIFICATE-----\nMIIC...\n-----END CERTIFICATE-----"
}
```

## Session Management

SAML sessions are persisted using an embedded database (redb), allowing sessions to survive agent restarts.

### Session Features

- **Persistence**: Sessions stored in embedded database
- **Caching**: In-memory cache for hot sessions
- **Replay Prevention**: Assertion IDs tracked to prevent replay attacks
- **Background Cleanup**: Expired sessions automatically evicted

### Session Configuration

| Option | Default | Description |
|--------|---------|-------------|
| `session-store-path` | `/var/lib/zentinel-auth/sessions.redb` | Database file path |
| `session-ttl-secs` | `28800` | Session lifetime (8 hours) |
| (not configurable) | `300` | Cleanup task interval (5 min) |

## Authorization (Cedar Policy Engine)

After authentication, the Cedar policy engine evaluates whether the request is authorized.

### Authorization Configuration

```kdl
agents {
    agent "auth" type="auth" {
        unix-socket "/var/run/zentinel/auth.sock"
        events "request_headers"

        config {
            authz {
                enabled #true
                policy-file "/etc/zentinel/policies/auth.cedar"
                default-decision "deny"
                principal-claim "sub"
                roles-claim "roles"
            }
        }
    }
}
```

### Authorization Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `enabled` | bool | `false` | Enable authorization |
| `policy-file` | string | - | Path to Cedar policy file |
| `policy-inline` | string | - | Inline Cedar policy text |
| `default-decision` | string | `deny` | Decision when no policy matches |
| `principal-claim` | string | `sub` | JWT claim for principal ID |
| `roles-claim` | string | - | JWT claim containing roles |
| `log-decisions` | bool | - | Log each authorization decision |

### Cedar Policy Example

```cedar
// Allow authenticated users to read public API
permit(
    principal,
    action == Action::"GET",
    resource
) when {
    resource.path like "/api/public/*"
};

// Allow admins full access
permit(
    principal,
    action,
    resource
) when {
    context.roles.contains("admin")
};

// Users can only access their own resources
permit(
    principal,
    action,
    resource
) when {
    resource.path like "/api/users/*" &&
    resource.path.endsWith(principal.id)
};

// Deny access to admin endpoints for non-admins
forbid(
    principal,
    action,
    resource
) when {
    resource.path like "/admin/*" &&
    !context.roles.contains("admin")
};
```

### Cedar Request Context

The agent builds Cedar requests with:

| Entity | Source | Example |
|--------|--------|---------|
| Principal | User ID | `User::"john@example.com"` |
| Action | HTTP method | `Action::"GET"` |
| Resource | Request path | `Resource::"/api/users/123"` |
| Context | Claims, roles | `{"roles": ["admin"], "claims": {...}}` |

> **Note:** The current Cedar integration evaluates principal, action, and resource. Entity hierarchies and complex context attributes are not yet supported. For advanced Cedar policies with entity relationships, use the dedicated [Policy agent](/agents/policy/).

## Token Exchange (RFC 8693)

The agent has a token exchange module, but a configuration that enables it (`token-exchange { enabled #true }` in `config { }`) is rejected whole: it issues tokens with whatever scope and audience the caller asks for, and `allowed-exchanges` is not checked ([#6](https://github.com/zentinelproxy/zentinel-agent-auth/issues/6)). It stays refused until that check exists.

## Headers Added

On successful authentication, the agent adds headers to the request:

| Header | Description | Auth Methods |
|--------|-------------|--------------|
| `X-User-Id` | Authenticated user identifier | All |
| `X-Auth-Method` | Method used: `jwt`, `oidc`, `mtls`, `api_key`, `basic`, `saml` | All |
| `X-Auth-Claim-{name}` | Token claims (flattened) | JWT, OIDC |
| Custom headers | Via `attribute-mapping` | SAML |

### JWT Claims Example

```
JWT payload: {"sub": "user123", "role": "admin", "org_id": "acme"}

Headers added:
X-User-Id: user123
X-Auth-Method: jwt
X-Auth-Claim-sub: user123
X-Auth-Claim-role: admin
X-Auth-Claim-org_id: acme
```

## Response Codes

| Status | Condition |
|--------|-----------|
| 401 | Missing or invalid credentials |
| 401 | Expired token |
| 403 | Authorization denied (Cedar policy) |
| 302 | SAML redirect to IdP |
| (passthrough) | Valid credentials and authorized, request forwarded |

The agent adds `WWW-Authenticate: Bearer realm="zentinel"` header on 401 responses.

## Authentication Precedence

When multiple auth methods are configured, they are checked in order:

1. **Session cookie** (SAML) - if SAML is enabled for the path and the cookie is valid
2. **Authorization: Bearer** (OIDC) - if OIDC configured and header present
3. **Authorization: Bearer** (JWT) - if JWT configured and header present
4. **Authorization: Basic** - if header present
5. **API Key header** - if configured header present

The first successful authentication wins. After authentication, if authorization is enabled, the Cedar policy engine evaluates the request.

## Examples

### Multi-Method Authentication

```kdl
agents {
    agent "auth" type="auth" {
        unix-socket "/var/run/zentinel/auth.sock"
        events "request_headers" "request_body"

        config {
            // JWT for API clients
            jwt-secret "your-secret-key-at-least-32-characters"
            jwt-issuer "https://auth.example.com"

            // API keys for service-to-service
            api-keys "svc_orders:orders-service" "svc_users:users-service"

            // SAML for browser users
            saml {
                enabled #true
                entity-id "https://app.example.com/sp"
                acs-url "https://app.example.com/saml/acs"
                idp-sso-url "https://idp.example.com/sso"
                idp-entity-id "https://idp.example.com"
                idp-certificate-pem "-----BEGIN CERTIFICATE-----\nMIIC...\n-----END CERTIFICATE-----"
                protected-paths "/app" "/dashboard"
                excluded-paths "/api"  // API uses JWT/API keys
            }
        }
    }
}
```

### Production Kubernetes Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: zentinel-auth-agent
spec:
  template:
    spec:
      containers:
        - name: auth-agent
          image: ghcr.io/zentinelproxy/zentinel-agent-auth:latest
          env:
            - name: AGENT_SOCKET
              value: /var/run/zentinel/auth.sock
            - name: JWT_SECRET
              valueFrom:
                secretKeyRef:
                  name: auth-secrets
                  key: jwt-secret
            - name: JWT_ISSUER
              value: https://auth.example.com
          volumeMounts:
            - name: socket
              mountPath: /var/run/zentinel
            - name: sessions
              mountPath: /var/lib/zentinel-auth
      volumes:
        - name: socket
          emptyDir: {}
        - name: sessions
          persistentVolumeClaim:
            claimName: auth-sessions
```

## Security Recommendations

1. **Use environment variables** for secrets, not command-line args
2. **Use RS256/ES256** for JWT in production (asymmetric keys)
3. **Keep `fail-open #false`** (the default) for security-critical routes
4. **Use HTTPS** for all SAML and OIDC endpoints (required by spec)
5. **Rotate secrets** regularly (JWT secrets, API keys, signing keys)
6. **Limit session TTL** based on security requirements
7. **Secure session store** file permissions (0600)
8. **Use default deny** for Cedar authorization policies
9. **Validate JWKS sources** - only configure trusted issuer URLs
10. **Verify client certificates in the proxy listener** (`client-auth #true`) rather than in the agent

## Related Agents

| Agent | Integration |
|-------|-------------|
| [Policy](/agents/policy/) | Advanced Cedar/Rego policy evaluation |
| [WAF](/agents/waf/) | Combine auth with attack detection |
| [Denylist](/agents/denylist/) | Block IPs before auth processing |

## Resources

- [GitHub Repository](https://github.com/zentinelproxy/zentinel-agent-auth)
- [Configuration Reference](https://github.com/zentinelproxy/zentinel-agent-auth/blob/main/docs/configuration.md)
- [SAML Setup Guide](https://github.com/zentinelproxy/zentinel-agent-auth/blob/main/docs/saml.md)
- [OIDC Authentication](https://github.com/zentinelproxy/zentinel-agent-auth/blob/main/docs/oidc.md)
- [mTLS Authentication](https://github.com/zentinelproxy/zentinel-agent-auth/blob/main/docs/mtls.md)
- [Authorization (Cedar)](https://github.com/zentinelproxy/zentinel-agent-auth/blob/main/docs/authorization.md)
- [Token Exchange](https://github.com/zentinelproxy/zentinel-agent-auth/blob/main/docs/token-exchange.md)
- [Session Management](https://github.com/zentinelproxy/zentinel-agent-auth/blob/main/docs/session-management.md)
