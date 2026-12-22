# System Design: Identity and Access Management (IAM) System

## 1. Problem Understanding

### Problem Statement
Design a comprehensive Identity and Access Management (IAM) system that provides authentication, authorization, and identity governance for enterprise applications. The system must support user lifecycle management, role-based access control (RBAC), attribute-based access control (ABAC), single sign-on (SSO), multi-factor authentication (MFA), federation with external identity providers, token management, and comprehensive audit logging.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Scale**: How many users, applications, and requests? | 10M users, 500 applications, 100K auth requests/sec peak |
| **Identity sources**: Internal directory only, or external IdPs? | Both: internal user store + SAML/OIDC federation (Google, Microsoft, Okta, custom SAML) |
| **Authorization model**: RBAC, ABAC, or both? | Hybrid: RBAC for coarse-grained, ABAC for fine-grained policies |
| **Token format**: JWT, opaque tokens, or both? | Both: JWT for stateless verification, opaque for high-security revocation |
| **Session management**: Server-side sessions or client-side tokens? | Hybrid: short-lived JWT access tokens (5 min) + refresh tokens (server-side) |
| **Compliance requirements**: SOC2, GDPR, HIPAA? | SOC2 Type II, GDPR (right to erasure), audit retention 7 years |
| **Multi-tenancy**: Single tenant or multi-tenant SaaS? | Multi-tenant with strict data isolation |
| **Disaster recovery**: RTO/RPO targets? | RTO: 15 min, RPO: 1 min (active-active multi-region) |

### Scope & Assumptions
**In Scope:**
- User provisioning/deprovisioning (SCIM 2.0)
- Authentication: username/password, MFA (TOTP, WebAuthn, push), passwordless
- Authorization: RBAC + ABAC policy engine
- Token management: OAuth 2.0 / OIDC flows, JWT + opaque tokens
- Federation: SAML 2.0, OIDC, WS-Federation
- SSO across applications
- Audit logging for all authz/authz decisions
- Admin console for policy management

**Out of Scope:**
- User-facing registration UI (handled by applications)
- Password reset email/SMS delivery (uses notification service)
- Application-level business logic authorization
- Identity proofing / KYC verification
- Legacy protocol support (Kerberos, LDAP bind)

### Actors / User Roles
| Actor | Description |
|-------|-------------|
| **End User** | Authenticates to access applications; manages MFA, sessions |
| **Application/Service** | Validates tokens, requests authorization decisions |
| **Identity Admin** | Manages users, groups, roles, policies, IdP connections |
| **Security Admin** | Configures MFA policies, session policies, risk rules |
| **Audit/Compliance** | Reviews audit logs, generates compliance reports |
| **External IdP** | SAML/OIDC identity providers (Google, Microsoft, Okta, ADFS) |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-01 | User authentication via username/password with bcrypt/Argon2 hashing | P0 |
| FR-02 | Multi-factor authentication: TOTP, WebAuthn/FIDO2, push notifications | P0 |
| FR-03 | Passwordless authentication: magic links, WebAuthn, email OTP | P1 |
| FR-04 | OAuth 2.0 flows: Authorization Code + PKCE, Client Credentials, Device Code | P0 |
| FR-05 | OpenID Connect: ID tokens, UserInfo endpoint, discovery, JWKS | P0 |
| FR-06 | SAML 2.0 SP-initiated and IdP-initiated SSO, SLO | P1 |
| FR-07 | RBAC: roles, permissions, role hierarchies, group membership | P0 |
| FR-08 | ABAC: policies with subject/resource/action/environment attributes | P1 |
| FR-09 | Token management: access tokens (JWT), refresh tokens (opaque), revocation | P0 |
| FR-10 | Token introspection and JWKS endpoint for public key distribution | P0 |
| FR-11 | User provisioning via SCIM 2.0 (create, read, update, delete, list) | P1 |
| FR-12 | Federation: inbound (external IdP → us) and outbound (us → external SP) | P1 |
| FR-13 | Session management: list, revoke, concurrent session limits | P1 |
| FR-14 | Risk-based authentication: impossible travel, new device, IP reputation | P2 |
| FR-15 | Admin API for users, groups, roles, policies, IdP connections | P0 |
| FR-16 | Comprehensive audit logging for all authN/authZ decisions | P0 |
| FR-17 | Consent management for OAuth/OIDC scopes | P1 |
| FR-18 | Custom claims mapping from user attributes to tokens | P1 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR-01 | **Availability** | 99.99% (52.6 min/year downtime) |
| NFR-02 | **AuthN latency (p99)** | < 100 ms (token validation), < 500 ms (full login) |
| NFR-03 | **AuthZ latency (p99)** | < 50 ms (policy decision) |
| NFR-04 | **Throughput** | 100K authN req/sec, 500K authZ req/sec |
| NFR-05 | **Consistency** | Strong for user/role writes; eventual for token validation caches |
| NFR-06 | **Durability** | Zero data loss for audit logs; RPO < 1 min |
| NFR-07 | **Scalability** | Horizontal scaling to 1M req/sec |
| NFR-08 | **Multi-region** | Active-active in 3 regions (us-east, eu-west, ap-southeast) |
| NFR-09 | **Encryption** | TLS 1.3 in transit; AES-256 at rest; KMS-managed keys |
| NFR-10 | **Audit retention** | 7 years immutable storage |
| NFR-11 | **Recovery** | RTO 15 min, RPO 1 min |

### Out of Scope
- Identity verification / KYC / document verification
- Legacy protocol gateways (Kerberos, RADIUS, LDAP)
- User-facing registration/self-service UI
- Email/SMS delivery infrastructure (integrates with notification service)
- Application-specific business logic authorization
- SIEM integration (exports logs; doesn't build SIEM)

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Calculation |
|--------|-------|-------------|
| **Total Users** | 10M | Given |
| **Active Applications** | 500 | Given |
| **DAU** | 3M | 30% of total |
| **MAU** | 7M | 70% of total |
| **Peak AuthN Requests/sec** | 100K | Login: 3M DAU × 0.5 login/day ÷ 86400s × 10 (peak factor) |
| **Peak AuthZ Requests/sec** | 500K | API calls: 3M DAU × 50 calls/day ÷ 86400s × 10 (peak) |
| **Token Validations/sec** | 1M | Includes authZ + gateway validations |
| **MFA Challenges/sec** | 5K | 5% of logins |
| **Admin Operations/sec** | 100 | Low volume |

### Read / Write Ratio
| Operation | Ratio | Notes |
|-----------|-------|-------|
| **Token Validation (Read)** | 95% | JWT verification (local), cache lookups |
| **Policy Evaluation (Read)** | 4% | ABAC/PDP decisions |
| **User/Role/Policy Writes** | 0.5% | Admin operations, provisioning |
| **Audit Log Writes** | 0.5% | Append-only, high volume |
| **Session/Token Writes** | <0.1% | Refresh token rotation, revocation |

### Storage Estimation
| Entity | Count | Size/Record | Daily Growth | Total (7 Years) |
|--------|-------|-------------|--------------|-----------------|
| **Users** | 10M | 2 KB | 50 MB | 140 GB |
| **Groups** | 1M | 1 KB | 10 MB | 28 GB |
| **Roles** | 100K | 2 KB | 1 MB | 2.8 GB |
| **Policies (ABAC)** | 50K | 5 KB | 1 MB | 2.8 GB |
| **Refresh Tokens** | 50M active | 500 B | 25 GB | 70 TB |
| **Audit Logs** | 10B events | 1 KB | 100 GB | 2.5 PB |
| **Sessions** | 20M active | 1 KB | 20 MB | 56 GB |
| **IdP Connections** | 10K | 5 KB | Negligible | < 1 GB |
| **Consent Records** | 100M | 500 B | 50 MB | 140 GB |

**Total Hot Storage (SSD):** ~200 GB (users, roles, policies, active tokens, sessions)
**Total Warm Storage (Object):** ~70 TB (refresh token history, consent)
**Total Cold Storage (Archive):** ~2.5 PB (audit logs, compressed)

### Bandwidth Estimation
| Direction | Volume | Calculation |
|-----------|--------|-------------|
| **Ingress (AuthN/AuthZ requests)** | 50 MB/s | 600K req/s × 80 bytes avg |
| **Egress (Tokens, decisions, JWKS)** | 200 MB/s | 600K resp/s × 300 bytes avg |
| **Inter-service (Cache sync, replication)** | 100 MB/s | Cross-region replication |
| **Audit Log Ingestion** | 100 MB/s | 100K events/s × 1 KB |

### Key Observations
1. **Token validation is the hottest path** — must be sub-10ms, favors JWT with local verification + cached JWKS
2. **Audit logs are write-heavy, append-only** — use Kafka + S3/Glacier, not primary DB
3. **Refresh tokens require strong consistency** — revocation must be immediate; use Redis + DynamoDB
4. **Policy evaluation latency budget: 50ms** — cache compiled policies in Redis; PDP stateless
5. **Multi-region active-active** — user data replicated synchronously (RDS Aurora Global); tokens eventually consistent
6. **JWKS rotation** — keys rotated every 90 days; cache TTL 1 hour with stale-while-revalidate

---

## 4. API Design

### Authentication Endpoints
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/oauth2/authorize` | OIDC/OAuth authorization endpoint (user login, consent) |
| `POST` | `/oauth2/token` | Token endpoint: exchange code, refresh token, client credentials |
| `POST` | `/oauth2/device_authorize` | Device authorization grant (RFC 8628) |
| `POST` | `/oauth2/introspect` | Token introspection (RFC 7662) |
| `POST` | `/oauth2/revoke` | Token revocation (RFC 7009) |
| `GET` | `/oauth2/userinfo` | OIDC UserInfo endpoint |
| `GET` | `/.well-known/openid-configuration` | OIDC Discovery |
| `GET` | `/.well-known/jwks.json` | JWKS public keys |

### Authentication Flows
**Authorization Code + PKCE (SPA/Mobile):**
```
Request:  POST /oauth2/authorize?response_type=code&client_id=...&redirect_uri=...&scope=openid profile&code_challenge=...&code_challenge_method=S256
Response: 302 Redirect to login → consent → redirect_uri?code=...
Request:  POST /oauth2/token {grant_type=authorization_code, code, code_verifier, client_id}
Response: {access_token, id_token, refresh_token, expires_in, token_type=Bearer}
```

**Client Credentials (Service-to-Service):**
```
Request:  POST /oauth2/token {grant_type=client_credentials, scope=api.read, client_assertion=JWT}
Response: {access_token, expires_in, token_type=Bearer}
```

**Refresh Token:**
```
Request:  POST /oauth2/token {grant_type=refresh_token, refresh_token=..., client_id=...}
Response: {access_token, id_token, refresh_token (rotated), expires_in}
```

### Authorization Endpoints
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/authorize` | Policy decision: {subject, resource, action, context} → {allow, deny, obligations} |
| `POST` | `/v1/authorize/batch` | Batch authorization decisions |
| `GET` | `/v1/policies` | List policies (admin) |
| `POST` | `/v1/policies` | Create policy (admin) |
| `PUT` | `/v1/policies/{id}` | Update policy (admin) |
| `DELETE` | `/v1/policies/{id}` | Delete policy (admin) |
| `POST` | `/v1/policies/evaluate` | Dry-run policy evaluation |

### User & Group Management (SCIM 2.0 + Extensions)
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/scim/v2/Users` | Create user |
| `GET` | `/scim/v2/Users/{id}` | Get user |
| `PATCH` | `/scim/v2/Users/{id}` | Update user (partial) |
| `DELETE` | `/scim/v2/Users/{id}` | Delete user (soft delete) |
| `GET` | `/scim/v2/Users` | List users (filter, pagination) |
| `POST` | `/scim/v2/Groups` | Create group |
| `GET` | `/scim/v2/Groups/{id}` | Get group |
| `PATCH` | `/scim/v2/Groups/{id}` | Update group membership |
| `POST` | `/v1/users/{id}/mfa` | Enroll MFA factor |
| `DELETE` | `/v1/users/{id}/mfa/{factorId}` | Remove MFA factor |
| `POST` | `/v1/users/{id}/sessions/revoke` | Revoke all sessions |

### Role & Permission Management
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/roles` | Create role |
| `GET` | `/v1/roles/{id}` | Get role with permissions |
| `PUT` | `/v1/roles/{id}` | Update role |
| `DELETE` | `/v1/roles/{id}` | Delete role |
| `POST` | `/v1/roles/{id}/permissions` | Assign permissions to role |
| `DELETE` | `/v1/roles/{id}/permissions/{permId}` | Remove permission |
| `GET` | `/v1/permissions` | List all permissions |

### Federation (IdP Connections)
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/idp/connections` | Create SAML/OIDC IdP connection |
| `GET` | `/v1/idp/connections/{id}` | Get connection config |
| `PUT` | `/v1/idp/connections/{id}` | Update connection |
| `DELETE` | `/v1/idp/connections/{id}` | Delete connection |
| `GET` | `/v1/idp/connections/{id}/metadata` | SAML metadata XML |
| `POST` | `/v1/idp/connections/{id}/test` | Test connection |

### Audit & Monitoring
| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/audit/logs` | Query audit logs (filter: user, action, time, result) |
| `GET` | `/v1/audit/logs/export` | Export logs (CSV/JSON, async job) |
| `GET` | `/v1/metrics/summary` | AuthN/AuthZ metrics summary |

### Request/Response Examples

**Authorization Decision Request:**
```json
POST /v1/authorize
{
  "subject": { "type": "user", "id": "usr_abc123", "attributes": { "department": "engineering", "location": "us-east" }},
  "resource": { "type": "document", "id": "doc_xyz789", "attributes": { "owner": "usr_abc123", "classification": "confidential" }},
  "action": "read",
  "context": { "ip": "10.0.0.1", "device_fingerprint": "fp_123", "time": "2024-01-15T10:30:00Z" }
}
```

**Authorization Decision Response:**
```json
{
  "decision": "allow",
  "obligations": [{ "type": "log", "detail": "accessed confidential doc" }],
  "advice": { "mask_fields": ["ssn", "salary"] },
  "evaluation_id": "eval_abc123",
  "latency_ms": 12
}
```

**Token Introspection Response:**
```json
{
  "active": true,
  "scope": "openid profile email",
  "client_id": "app_123",
  "username": "john.doe",
  "sub": "usr_abc123",
  "exp": 1705312200,
  "iat": 1705308600,
  "token_type": "Bearer",
  "permissions": ["read:documents", "write:documents"]
}
```

### Authentication / Authorization
- **API Authentication**: mTLS for service-to-service; OAuth 2.0 client credentials for admin APIs
- **Authorization**: Admin APIs use RBAC (roles: `iam:admin`, `iam:security-admin`, `iam:auditor`)
- **Rate Limiting**: Per-client (API key) token bucket: 1000 req/min burst, 100 req/sec sustained
- **Idempotency**: Admin write endpoints accept `Idempotency-Key` header (24hr retention)
- **Pagination**: Cursor-based (`after`/`before` tokens), max 100 items/page
- **Error Handling**: RFC 9457 Problem Details; retryable: 429, 503, 504; non-retryable: 400, 401, 403, 404

---

## 5. Data Model & Database Design

### Core Entities & Relationships
```
User 1──* UserMFAFactor
User *──* Group (membership)
Group *──* Role (assignment)
Role *──* Permission
Policy 1──* PolicyRule (ABAC)
User *──* RefreshToken
User *──* Session
User *──* ConsentRecord
IdPConnection 1──* User (federated identity mapping)
AuditLog (append-only, partitioned by time)
```

### Database Selection & Justification

| Data Type | Store | Justification |
|-----------|-------|---------------|
| **Users, Groups, Roles, Permissions, Policies, IdP Connections** | **PostgreSQL (Aurora Global)** | Relational, complex queries, ACID for admin writes, foreign keys, JSONB for flexible attributes |
| **Refresh Tokens, Sessions, MFA Challenges, Rate Limit Counters** | **Redis Cluster (ElastiCache)** | Sub-ms latency, TTL-based expiry, atomic operations (Lua), pub/sub for cache invalidation |
| **Compiled ABAC Policies, JWKS, User Attribute Cache** | **Redis Cluster** | Fast reads, TTL, distributed cache |
| **Audit Logs** | **Kafka → S3 (Parquet) → Athena/ClickHouse** | Append-only, high throughput, immutable, cost-effective analytics |
| **Federated Identity Mappings, Consent Records** | **DynamoDB** | Key-value access patterns, single-digit ms, global tables for multi-region |
| **Secrets (Keys, Certificates, Client Secrets)** | **AWS KMS + Secrets Manager** | FIPS 140-2, automatic rotation, audit trail |

### Schema Design (PostgreSQL)

```sql
-- Users table
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    username        VARCHAR(255) NOT NULL,
    email           VARCHAR(255) NOT NULL,
    email_verified  BOOLEAN DEFAULT FALSE,
    password_hash   VARCHAR(255),  -- NULL for passwordless/federated users
    password_algo   VARCHAR(50),   -- 'argon2id', 'bcrypt'
    status          VARCHAR(20) DEFAULT 'active', -- active, suspended, deleted
    attributes      JSONB DEFAULT '{}', -- custom attributes for ABAC
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ,
    UNIQUE (tenant_id, username),
    UNIQUE (tenant_id, email)
);
CREATE INDEX idx_users_tenant_status ON users(tenant_id, status);
CREATE INDEX idx_users_email ON users(tenant_id, email) WHERE email_verified;

-- Groups
CREATE TABLE groups (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id   UUID NOT NULL REFERENCES tenants(id),
    name        VARCHAR(255) NOT NULL,
    description TEXT,
    type        VARCHAR(20) DEFAULT 'security', -- security, distribution
    attributes  JSONB DEFAULT '{}',
    created_at  TIMESTAMPTZ DEFAULT NOW(),
    updated_at  TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE (tenant_id, name)
);

-- Group memberships
CREATE TABLE group_members (
    group_id    UUID NOT NULL REFERENCES groups(id) ON DELETE CASCADE,
    user_id     UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    added_at    TIMESTAMPTZ DEFAULT NOW(),
    added_by    UUID REFERENCES users(id),
    PRIMARY KEY (group_id, user_id)
);
CREATE INDEX idx_group_members_user ON group_members(user_id);

-- Roles
CREATE TABLE roles (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id   UUID NOT NULL REFERENCES tenants(id),
    name        VARCHAR(100) NOT NULL,
    description TEXT,
    is_system   BOOLEAN DEFAULT FALSE, -- protected roles
    created_at  TIMESTAMPTZ DEFAULT NOW(),
    updated_at  TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE (tenant_id, name)
);

-- Permissions (fine-grained)
CREATE TABLE permissions (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id   UUID NOT NULL REFERENCES tenants(id),
    resource    VARCHAR(100) NOT NULL, -- e.g., 'document', 'api'
    action      VARCHAR(50) NOT NULL,  -- e.g., 'read', 'write', 'delete'
    description TEXT,
    UNIQUE (tenant_id, resource, action)
);

-- Role-Permission mapping
CREATE TABLE role_permissions (
    role_id       UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    permission_id UUID NOT NULL REFERENCES permissions(id) ON DELETE CASCADE,
    granted_at    TIMESTAMPTZ DEFAULT NOW(),
    granted_by    UUID REFERENCES users(id),
    PRIMARY KEY (role_id, permission_id)
);

-- User-Role assignments (direct + via groups)
CREATE TABLE user_roles (
    user_id    UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role_id    UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    scope_type VARCHAR(20), -- 'tenant', 'resource', 'resource_group'
    scope_id   UUID,        -- resource ID for scoped roles
    assigned_at TIMESTAMPTZ DEFAULT NOW(),
    assigned_by UUID REFERENCES users(id),
    expires_at TIMESTAMPTZ, -- temporary role assignment
    PRIMARY KEY (user_id, role_id, scope_type, scope_id)
);

-- ABAC Policies (Cedar/OPA-style)
CREATE TABLE policies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    policy_json     JSONB NOT NULL, -- Cedar policy or Rego
    version         INT DEFAULT 1,
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW(),
    created_by      UUID REFERENCES users(id)
);
CREATE INDEX idx_policies_tenant_active ON policies(tenant_id, is_active);

-- IdP Connections (Federation)
CREATE TABLE idp_connections (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id           UUID NOT NULL REFERENCES tenants(id),
    name                VARCHAR(255) NOT NULL,
    protocol            VARCHAR(20) NOT NULL, -- 'saml', 'oidc'
    config_json         JSONB NOT NULL,       -- entity_id, metadata_url, certs, attribute mapping
    attribute_mapping   JSONB NOT NULL,       -- maps IdP claims → local user attributes
    provisioning        VARCHAR(20) DEFAULT 'jit', -- 'jit', 'scim', 'manual'
    is_active           BOOLEAN DEFAULT TRUE,
    created_at          TIMESTAMPTZ DEFAULT NOW(),
    updated_at          TIMESTAMPTZ DEFAULT NOW()
);

-- Federated Identity Mapping
CREATE TABLE federated_identities (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    idp_connection_id UUID NOT NULL REFERENCES idp_connections(id),
    external_id     VARCHAR(255) NOT NULL, -- NameID, sub, etc.
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE (idp_connection_id, external_id)
);

-- Consent Records
CREATE TABLE consent_records (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    client_id       UUID NOT NULL REFERENCES oauth_clients(id),
    scopes          TEXT[] NOT NULL,
    granted_at      TIMESTAMPTZ DEFAULT NOW(),
    revoked_at      TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ
);
CREATE INDEX idx_consent_user_client ON consent_records(user_id, client_id);

-- OAuth Clients
CREATE TABLE oauth_clients (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id           UUID NOT NULL REFERENCES tenants(id),
    client_id           VARCHAR(100) NOT NULL UNIQUE,
    client_name         VARCHAR(255) NOT NULL,
    client_secret_hash  VARCHAR(255), -- NULL for public clients
    redirect_uris       TEXT[] NOT NULL,
    grant_types         TEXT[] NOT NULL,
    response_types      TEXT[] NOT NULL,
    scopes              TEXT[] NOT NULL,
    token_endpoint_auth_method VARCHAR(20) DEFAULT 'client_secret_basic',
    is_confidential     BOOLEAN DEFAULT TRUE,
    created_at          TIMESTAMPTZ DEFAULT NOW(),
    updated_at          TIMESTAMPTZ DEFAULT NOW()
);
```

### Redis Data Structures

```redis
# Refresh Token (opaque, revocable)
# Key: rt:{token_hash} → TTL: 30 days
{
  "user_id": "usr_abc123",
  "client_id": "app_123",
  "scopes": ["openid", "profile", "email"],
  "created_at": 1705308600,
  "rotated_from": "prev_token_hash", -- for rotation detection
  "device_fingerprint": "fp_123"
}

# Session (for concurrent session limits, revocation)
# Key: sess:{session_id} → TTL: 24 hours (idle timeout)
{
  "user_id": "usr_abc123",
  "client_id": "app_123",
  "ip": "10.0.0.1",
  "user_agent": "Mozilla/5.0...",
  "created_at": 1705308600,
  "last_activity": 1705309000,
  "mfa_verified": true
}

# User Sessions Index (for listing/revoking)
# Key: user_sessions:{user_id} → SET of session_ids

# Compiled Policy Cache
# Key: policy:{tenant_id}:{policy_version} → TTL: 1 hour
# Value: Serialized Cedar/OPA policy bundle

# JWKS Cache
# Key: jwks:{kid} → TTL: 1 hour (stale-while-revalidate 24h)
# Value: JWK public key

# Rate Limit Counters
# Key: rl:{client_id}:{window} → INCR with TTL

# MFA Challenge State
# Key: mfa_challenge:{challenge_id} → TTL: 5 min
{
  "user_id": "usr_abc123",
  "factor_type": "totp",
  "attempts": 0
}
```

### DynamoDB Tables

```json
// FederatedIdentityMappings (Global Table for multi-region)
{
  "TableName": "FederatedIdentityMappings",
  "KeySchema": [
    {"AttributeName": "idp_connection_id", "KeyType": "HASH"},
    {"AttributeName": "external_id", "KeyType": "RANGE"}
  ],
  "AttributeDefinitions": [
    {"AttributeName": "idp_connection_id", "AttributeType": "S"},
    {"AttributeName": "external_id", "AttributeType": "S"},
    {"AttributeName": "user_id", "AttributeType": "S"}
  ],
  "GlobalSecondaryIndexes": [{
    "IndexName": "UserIdIndex",
    "KeySchema": [{"AttributeName": "user_id", "KeyType": "HASH"}],
    "Projection": {"ProjectionType": "ALL"}
  }],
  "BillingMode": "PAY_PER_REQUEST",
  "Replicas": [{"RegionName": "us-east-1"}, {"RegionName": "eu-west-1"}, {"RegionName": "ap-southeast-2"}]
}

// ConsentRecords
{
  "TableName": "ConsentRecords",
  "KeySchema": [
    {"AttributeName": "user_id", "KeyType": "HASH"},
    {"AttributeName": "client_id", "KeyType": "RANGE"}
  ],
  "TTL": {"AttributeName": "expires_at", "Enabled": true}
}
```

### Indexing Strategy
| Table | Index | Purpose |
|-------|-------|---------|
| `users` | `(tenant_id, status)` | List active users per tenant |
| `users` | `(tenant_id, email) WHERE email_verified` | Login by email |
| `group_members` | `(user_id)` | Get user's groups (for role resolution) |
| `user_roles` | `(user_id, scope_type, scope_id)` | Get user's effective roles |
| `policies` | `(tenant_id, is_active)` | List active policies for PDP |
| `federated_identities` | `(idp_connection_id, external_id)` | JIT provisioning lookup |
| `consent_records` | `(user_id, client_id)` | Consent check during authorization |
| `audit_logs` (ClickHouse) | `(tenant_id, timestamp, event_type)` | Time-range queries per tenant |

### Partitioning / Sharding
- **PostgreSQL (Aurora Global):** Partition by `tenant_id` (logical); Aurora handles physical sharding across instances. Top 10 tenants get dedicated writer instances.
- **Redis Cluster:** Hash slots on `tenant_id` for user-scoped keys; `client_id` for rate limits.
- **DynamoDB:** Global tables with `idp_connection_id` as partition key (natural federation boundary).
- **Kafka:** Topics partitioned by `tenant_id` for audit logs; 100 partitions for parallelism.

### Data Lifecycle
| Data | Retention | Archival | Deletion |
|------|-----------|----------|----------|
| **Users (soft deleted)** | 90 days | Anonymize → cold storage | GDPR: 30 days after request |
| **Refresh Tokens** | 30 days inactive | N/A | Auto-expire (TTL) |
| **Sessions** | 24 hours idle | N/A | Auto-expire (TTL) |
| **Audit Logs** | 7 years (compliance) | S3 Glacier Deep Archive (after 1 year) | Never (legal hold) |
| **Consent Records** | 2 years after revocation | N/A | Auto-expire (TTL) |
| **MFA Challenges** | 5 minutes | N/A | Auto-expire (TTL) |
| **Policy Versions** | Indefinite | N/A | Manual (audit trail) |

---

## 6. High-Level Architecture

### Generic Architecture Diagram
```mermaid
graph TB
    subgraph Client["Clients"]
        Browser[Browser / SPA]
        Mobile[Mobile App]
        Service[Backend Service]
        CLI[CLI / Daemon]
    end

    subgraph Edge["Edge Layer"]
        DNS[DNS / Route53]
        CDN[CDN / CloudFront]
        WAF[WAF]
        LB[L4/L7 Load Balancer]
    end

    subgraph Gateway["API Gateway Layer"]
        APIGW[API Gateway\n(Kong / AWS API GW)]
        AuthN[Authentication Service]
        AuthZ[Authorization Service\n(PDP)]
        RateLimit[Rate Limiter]
    end

    subgraph Core["Core Identity Services"]
        UserSvc[User Management Service]
        GroupSvc[Group Service]
        RoleSvc[Role/Permission Service]
        PolicySvc[Policy Service\n(Cedar/OPA)]
        TokenSvc[Token Service]
        SessionSvc[Session Service]
        MFASvc[MFA Service]
        FederationSvc[Federation Service\n(SAML/OIDC)]
        ProvisioningSvc[Provisioning Service\n(SCIM)]
        ConsentSvc[Consent Service]
        AdminSvc[Admin API Service]
    end

    subgraph Data["Data Layer"]
        PG[(PostgreSQL\nAurora Global)]
        Redis[(Redis Cluster\nElastiCache)]
        Dynamo[(DynamoDB\nGlobal Tables)]
        Kafka[Kafka / MSK]
        S3[(S3 / Glacier)]
        KMS[KMS / Secrets Manager]
    end

    subgraph Async["Async Processing"]
        AuditWorker[Audit Log Worker]
        EmailWorker[Email/Notification Worker]
        ProvisionWorker[Provisioning Worker]
        PolicyCompiler[Policy Compiler]
        KeyRotation[Key Rotation Worker]
    end

    subgraph Observability["Observability"]
        Metrics[Metrics / Prometheus]
        Logs[Structured Logs / Loki]
        Traces[Distributed Traces / X-Ray]
        Alerts[Alerting / PagerDuty]
    end

    %% Flows
    Browser --> DNS
    Mobile --> DNS
    Service --> DNS
    CLI --> DNS
    
    DNS --> CDN
    CDN --> WAF
    WAF --> LB
    LB --> APIGW
    
    APIGW --> RateLimit
    APIGW --> AuthN
    APIGW --> AuthZ
    
    AuthN --> UserSvc
    AuthN --> MFASvc
    AuthN --> FederationSvc
    AuthN --> TokenSvc
    AuthN --> SessionSvc
    
    AuthZ --> PolicySvc
    AuthZ --> RoleSvc
    AuthZ --> UserSvc
    
    UserSvc --> PG
    UserSvc --> Redis
    UserSvc --> Kafka
    
    GroupSvc --> PG
    RoleSvc --> PG
    PolicySvc --> PG
    PolicySvc --> Redis
    TokenSvc --> Redis
    TokenSvc --> KMS
    SessionSvc --> Redis
    MFASvc --> Redis
    MFASvc --> PG
    FederationSvc --> PG
    FederationSvc --> Dynamo
    ProvisioningSvc --> PG
    ProvisioningSvc --> Kafka
    ConsentSvc --> Dynamo
    AdminSvc --> PG
    
    Kafka --> AuditWorker
    Kafka --> EmailWorker
    Kafka --> ProvisionWorker
    
    AuditWorker --> S3
    PolicyCompiler --> Redis
    KeyRotation --> KMS
    KeyRotation --> PG
    
    AuthN --> Metrics
    AuthZ --> Metrics
    TokenSvc --> Metrics
    AllServices -.-> Logs
    AllServices -.-> Traces
    Metrics --> Alerts
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| **API Gateway** | TLS termination, routing, rate limiting, request validation, authN/authZ enforcement | Kong / AWS API Gateway |
| **Authentication Service** | Credential verification, MFA orchestration, federation login, token issuance | Go/Rust, stateless |
| **Authorization Service (PDP)** | Policy decision point: evaluates ABAC/RBAC policies | Cedar/OPA, stateless |
| **Token Service** | JWT signing/verification, JWKS rotation, token introspection, revocation | Go, KMS-backed keys |
| **User Management Service** | CRUD users, credentials, attributes, status; SCIM endpoint | Go, PostgreSQL |
| **Group Service** | Group CRUD, membership, nested groups | Go, PostgreSQL |
| **Role/Permission Service** | Role hierarchy, permission assignments, scoped roles | Go, PostgreSQL |
| **Policy Service** | Policy authoring, compilation, versioning, dry-run evaluation | Cedar/OPA, PostgreSQL + Redis |
| **Session Service** | Session tracking, concurrent limits, revocation, device fingerprinting | Go, Redis |
| **MFA Service** | TOTP, WebAuthn/FIDO2, push, email OTP, backup codes | Go, Redis (challenges), PostgreSQL (factors) |
| **Federation Service** | SAML 2.0 / OIDC inbound/outbound, JIT provisioning, attribute mapping | Go, XML/JSON, DynamoDB |
| **Provisioning Service** | SCIM 2.0 server, outbound provisioning to apps | Go, Kafka |
| **Consent Service** | OAuth/OIDC consent recording, revocation, expiry | Go, DynamoDB |
| **Admin API Service** | Unified admin operations, RBAC for admin actions | Go, PostgreSQL |
| **Policy Compiler** | Background: compiles Cedar/Rego → optimized bytecode, pushes to Redis | Python/Go, Kafka consumer |
| **Audit Log Worker** | Consumes Kafka → batches → writes Parquet to S3 → loads to ClickHouse | Flink/Spark, S3, ClickHouse |
| **Key Rotation Worker** | Rotates JWT signing keys every 90 days, updates JWKS, revokes old | Go, KMS, Cron |

### Communication Patterns

| Interaction | Pattern | Protocol | Reason |
|-------------|---------|----------|--------|
| Client → Gateway | Synchronous | HTTPS/HTTP2 | Low latency, standard |
| Gateway → AuthN/AuthZ | Synchronous (internal) | gRPC | Low latency, contract-first |
| AuthN → User/MFA/Federation | Synchronous | gRPC | Consistency required |
| AuthZ → Policy/Role/User | Synchronous | gRPC | <50ms budget |
| Services → PostgreSQL | Synchronous | pgx/pgpool | ACID transactions |
| Services → Redis | Synchronous | Redis Cluster | Sub-ms latency |
| Services → Kafka | Asynchronous | Kafka Producer | Decouple, durability |
| Workers → S3/ClickHouse | Asynchronous | Batch | Throughput, cost |
| Cross-region replication | Asynchronous | Aurora Global / DynamoDB Global / MSK MirrorMaker | Multi-region HA |

### Request / Data Flows

#### Flow 1: User Login (Authorization Code + PKCE + MFA)
```mermaid
sequenceDiagram
    participant User
    participant Browser
    participant APIGW as API Gateway
    participant AuthN as AuthN Service
    participant UserSvc as User Service
    participant MFASvc as MFA Service
    participant TokenSvc as Token Service
    participant Redis
    participant PG as PostgreSQL
    participant Kafka

    Browser->>APIGW: GET /authorize?client_id=...&code_challenge=...
    APIGW->>AuthN: Start login flow
    AuthN->>Browser: Redirect to login page
    Browser->>APIGW: POST /login {username, password}
    APIGW->>AuthN: Verify credentials
    AuthN->>UserSvc: Get user by username
    UserSvc->>PG: SELECT * FROM users WHERE username=?
    PG-->>UserSvc: User record
    UserSvc-->>AuthN: User + password_hash
    AuthN->>AuthN: Argon2id verify(password, hash)
    alt MFA Required
        AuthN->>MFASvc: Create challenge (TOTP/WebAuthn/Push)
        MFASvc->>Redis: Store challenge (TTL 5min)
        MFASvc-->>AuthN: Challenge ID
        AuthN-->>Browser: MFA challenge page
        Browser->>APIGW: POST /mfa/verify {challenge_id, code}
        APIGW->>AuthN: Verify MFA
        AuthN->>MFASvc: Validate code
        MFASvc->>Redis: GET challenge, check attempts
        MFASvc-->>AuthN: Success
    end
    AuthN->>TokenSvc: Issue tokens (access, refresh, ID)
    TokenSvc->>KMS: Sign JWT (RS256)
    TokenSvc->>Redis: Store refresh token (opaque, TTL 30d)
    TokenSvc->>Redis: Store session (TTL 24h)
    TokenSvc-->>AuthN: Tokens
    AuthN->>Kafka: Publish AuthNSuccess event
    AuthN-->>Browser: Redirect to redirect_uri?code=...
    Browser->>APIGW: POST /token {code, code_verifier}
    APIGW->>TokenSvc: Exchange code for tokens
    TokenSvc->>Redis: Validate code, store refresh token
    TokenSvc-->>Browser: {access_token, id_token, refresh_token}
```

#### Flow 2: Token Validation (API Gateway → AuthZ)
```mermaid
sequenceDiagram
    participant Client
    participant APIGW as API Gateway
    participant AuthZ as AuthZ Service
    participant PolicySvc as Policy Service
    participant Redis
    participant Kafka

    Client->>APIGW: GET /api/resource Authorization: Bearer <JWT>
    APIGW->>APIGW: Extract JWT, check local JWKS cache
    alt JWKS Miss / Key Rotated
        APIGW->>TokenSvc: Fetch JWKS
        TokenSvc->>Redis: GET jwks:{kid}
        Redis-->>TokenSvc: Public key
        TokenSvc-->>APIGW: JWKS
        APIGW->>APIGW: Cache JWKS (1hr)
    end
    APIGW->>APIGW: Verify JWT signature, exp, aud, iss
    alt Token Valid
        APIGW->>AuthZ: gRPC Authorize({subject, resource, action, context})
        AuthZ->>Redis: GET policy:{tenant}:{version}
        Redis-->>AuthZ: Compiled policy bundle
        AuthZ->>PolicySvc: Evaluate (if cache miss or complex)
        PolicySvc->>Redis: GET user_roles, user_attributes
        Redis-->>PolicySvc: Roles + attributes
        PolicySvc-->>AuthZ: Decision {allow, obligations, advice}
        AuthZ-->>APIGW: Decision
        APIGW->>Kafka: Publish AuthZDecision event (async)
        APIGW->>Client: Forward request to backend + auth headers
    else Token Invalid/Expired
        APIGW-->>Client: 401 Unauthorized
    end
```

#### Flow 3: Admin Creates ABAC Policy
```mermaid
sequenceDiagram
    participant Admin
    participant APIGW
    participant AdminSvc
    participant PolicySvc
    participant PG
    participant Kafka
    participant PolicyCompiler
    participant Redis

    Admin->>APIGW: POST /v1/policies {name, policy_json}
    APIGW->>AdminSvc: Create policy (authZ: iam:admin)
    AdminSvc->>PolicySvc: Validate syntax, compile dry-run
    PolicySvc->>PolicySvc: Parse Cedar/Rego, type-check
    PolicySvc-->>AdminSvc: Valid
    AdminSvc->>PG: INSERT INTO policies ... RETURNING id, version
    PG-->>AdminSvc: Policy record
    AdminSvc->>Kafka: Publish PolicyCreated event
    AdminSvc-->>Admin: 201 Created {policy_id, version}
    
    Note over Kafka,PolicyCompiler: Async compilation
    Kafka->>PolicyCompiler: Consume PolicyCreated
    PolicyCompiler->>PolicyCompiler: Compile to bytecode (Cedar/OPA)
    PolicyCompiler->>Redis: SET policy:{tenant}:{version} = bytecode (TTL 1hr)
    PolicyCompiler->>Kafka: Publish PolicyCompiled
```

### Technology Choices Justification

| Choice | Alternatives Considered | Rationale |
|--------|------------------------|-----------|
| **PostgreSQL (Aurora Global)** | MySQL, CockroachDB, Spanner | Mature, JSONB for attributes, Aurora Global for multi-region active-active, strong ecosystem |
| **Redis Cluster (ElastiCache)** | Memcached, Dragonfly, KeyDB | Rich data structures, Lua scripting, pub/sub, TTL, Cluster mode, AWS managed |
| **DynamoDB Global Tables** | Cassandra, CosmosDB | Serverless, multi-region active-active, single-digit ms, pay-per-request |
| **Kafka (MSK)** | Kinesis, Pulsar, EventBridge | High throughput, replay, exactly-once, ecosystem, MSK managed |
| **Cedar (AWS) / OPA (Rego)** | XACML, custom DSL | Cedar: purpose-built for IAM, human-readable, fast; OPA: mature, Kubernetes-native |
| **Kong / AWS API Gateway** | Envoy, Traefik, NGINX | Plugin ecosystem, rate limiting, auth plugins, managed option |
| **Go/Rust for Services** | Java, Node.js, Python | Performance, concurrency, small footprint, security |
| **ClickHouse for Audit Analytics** | Athena, BigQuery, Elasticsearch | Columnar, compression, fast aggregations, cost-effective for logs |

---

## 7. Deep Dives & Critical Workflows

### 7.1 Core Workflow: Authentication with Risk-Based MFA

**Step-by-step:**
1. **Credential Collection**: User submits username/password via `/login` endpoint (rate limited: 5/min/IP, 20/min/user)
2. **Credential Verification**: 
   - Fetch user from PostgreSQL (cached in Redis for 5 min)
   - Verify Argon2id hash (memory-hard, 64MB, 3 iterations, ~100ms)
   - Check account status (active, not locked, not expired)
3. **Risk Assessment** (parallel, async, non-blocking):
   - **Impossible Travel**: Compare current login location (GeoIP) with last successful login; flag if distance/time impossible
   - **New Device**: Check device fingerprint against known devices (stored in Redis, TTL 90 days)
   - **IP Reputation**: Check IP against threat intel feeds (cached in Redis, updated daily)
   - **Behavioral Anomaly**: ML model scores login (time, location, device, velocity)
4. **Risk Decision**:
   - **Low Risk**: Proceed to MFA if enrolled, else issue tokens
   - **Medium Risk**: Require MFA (even if not enrolled → enroll now)
   - **High Risk**: Block + alert security team; send user notification
5. **MFA Challenge** (if required):
   - **TOTP**: Verify HMAC-SHA1(time/30s, secret) ±1 window
   - **WebAuthn/FIDO2**: Verify assertion (challenge, origin, credential ID, signature)
   - **Push**: Send push via notification service; poll for approval (timeout 60s)
   - **Email OTP**: Send 6-digit code (rate limited: 3/hr)
6. **Token Issuance**:
   - Generate `access_token` (JWT, 5 min, RS256, claims: sub, tenant, roles, permissions, scopes)
   - Generate `id_token` (JWT, OIDC, 5 min, includes profile claims)
   - Generate `refresh_token` (opaque, 256-bit random, stored in Redis with hash, TTL 30 days)
   - Store session in Redis (device, IP, user agent, MFA verified timestamp)
7. **Audit Log**: Publish `AuthNSuccess` or `AuthNFailure` to Kafka (async)
8. **Response**: Redirect with authorization code (PKCE) or return tokens directly

**Concurrency Handling:**
- **Login Rate Limiting**: Redis sliding window counter per IP + per user (Lua script atomic)
- **Account Lockout**: After 5 failed attempts, lock for 15 min (Redis key `lockout:{user_id}`)
- **MFA Challenge**: Single-use challenge ID in Redis with 5-min TTL; atomic compare-and-delete on verify
- **Refresh Token Rotation**: On refresh, old token revoked (Redis DEL), new token stored atomically (Lua)

### 7.2 Authorization: Hybrid RBAC + ABAC Evaluation

**Policy Model (Cedar):**
```cedar
// Role-based permission
permit(
  principal in Role::"document_admin",
  action in Action::"document_write",
  resource in Document
);

// ABAC: owner can read/write own documents
permit(
  principal,
  action in [Action::"document_read", Action::"document_write"],
  resource
) when {
  principal.id == resource.owner_id
};

// ABAC: department-based access with time restriction
permit(
  principal,
  action == Action::"document_read",
  resource
) when {
  principal.department == resource.department &&
  context.current_time >= resource.created_at &&
  context.ip in Network::"corporate"
};

// Deny by default (implicit)
```

**Evaluation Algorithm:**
1. **Fast Path (RBAC)**: Check user's effective roles (cached in Redis, TTL 5 min) against resource permissions
   - If explicit `permit` → allow
   - If explicit `deny` → deny
2. **ABAC Evaluation** (if RBAC inconclusive):
   - Fetch compiled policy bundle from Redis (`policy:{tenant}:{version}`)
   - Resolve attributes: user (from Redis cache), resource (from resource service or context), context (IP, time, device)
   - Evaluate Cedar policies in order; first `permit` wins unless `deny` exists
3. **Obligations/Advice**: Return masking requirements, logging directives, step-up auth triggers

**Caching Strategy:**
| Cache | Key | TTL | Invalidation |
|-------|-----|-----|--------------|
| **User Roles** | `user_roles:{tenant}:{user_id}` | 5 min | On role assignment change (pub/sub) |
| **User Attributes** | `user_attrs:{tenant}:{user_id}` | 5 min | On user update |
| **Compiled Policies** | `policy:{tenant}:{version}` | 1 hr | On policy publish (version increment) |
| **Resource Attributes** | `resource_attrs:{type}:{id}` | 10 min | On resource update (external) |
| **JWKS** | `jwks:{kid}` | 1 hr (stale-while-revalidate 24h) | On key rotation |

**Cache Invalidation:**
- Redis pub/sub channel `cache_invalidate:{tenant}`
- Services publish: `USER_ROLES_CHANGED {user_id}`, `POLICY_PUBLISHED {version}`
- All PDP instances subscribe and evict relevant keys

### 7.3 Token Management: JWT + Opaque Refresh Tokens

**Access Token (JWT):**
```json
{
  "header": { "alg": "RS256", "kid": "key_2024_01", "typ": "JWT" },
  "payload": {
    "iss": "https://iam.example.com",
    "sub": "usr_abc123",
    "aud": ["api.example.com", "client_app_123"],
    "exp": 1705312200,
    "iat": 1705308600,
    "jti": "tok_xyz789",
    "tenant_id": "ten_123",
    "roles": ["document_viewer", "project_member"],
    "permissions": ["read:documents", "write:projects"],
    "scopes": ["openid", "profile", "email", "api.read"],
    "mfa_verified": true,
    "auth_time": 1705308600,
    "acr": "urn:ietf:params:acr:classes:mfa"
  }
}
```

**Refresh Token (Opaque):**
- 256-bit cryptographically random (base64url encoded)
- Stored in Redis: `rt:{sha256(token)}` → `{user_id, client_id, scopes, created_at, rotated_from, device_fp}`
- **Rotation**: On every use, old token deleted, new token issued (prevents replay)
- **Revocation**: Immediate (Redis DEL); cascades to access tokens via short expiry (5 min)
- **Token Binding**: Optional TLS certificate binding (RFC 8471) for high-security clients

**JWKS Rotation:**
- Keys generated in KMS (RSA-2048 or EC-P256)
- Active key + 1 previous key + 1 next key (pre-published)
- Rotation every 90 days via KeyRotationWorker
- JWKS endpoint returns all non-revoked keys
- Gateway caches JWKS with `stale-while-revalidate: 86400`

### 7.4 Federation: SAML 2.0 + OIDC Inbound

**SAML SP-Initiated Flow:**
1. User accesses app → app redirects to IAM `/saml/login?idp=corp_okta`
2. IAM generates `AuthnRequest` (signed), redirects to IdP
3. IdP authenticates user → returns `Response` with `Assertion` (signed, encrypted)
4. IAM validates signature, decrypts, extracts `NameID` + attributes
5. **JIT Provisioning**: Lookup `federated_identities` by `(idp_connection_id, NameID)`
   - Exists → link to local user, update attributes
   - New → create user (if provisioning=jit), create mapping, assign default roles
6. Issue tokens (same as password login)

**Attribute Mapping (configurable per IdP):**
```json
{
  "user_id": "NameID",
  "email": "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress",
  "first_name": "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/givenname",
  "last_name": "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/surname",
  "department": "https://example.com/claims/department",
  "groups": "http://schemas.xmlsoap.org/claims/Group"
}
```

**Outbound Federation (IAM as IdP):**
- Applications configure IAM as SAML/OIDC IdP
- IAM publishes metadata at `/saml/metadata/{connection_id}` and `/.well-known/openid-configuration`
- Supports `NameIDFormat: persistent, transient, email`

### 7.5 Asynchronous Processing: Audit Log Pipeline

```mermaid
flowchart LR
    Services[AuthN/AuthZ/Admin Services] -->|Produce| Kafka[Kafka Topic: iam.audit]
    Kafka -->|Consume| Flink[Flink Job: Batch + Enrich]
    Flink -->|Write Parquet| S3[S3: s3://iam-audit/tenant={id}/year=.../month=.../day=.../]
    S3 -->|Load| ClickHouse[ClickHouse: audit_logs]
    ClickHouse -->|Query| AdminUI[Admin Console / Compliance Reports]
    S3 -->|Archive| Glacier[S3 Glacier Deep Archive: 7yr retention]
```

**Audit Event Schema (Avro):**
```json
{
  "type": "record",
  "name": "AuditEvent",
  "fields": [
    {"name": "event_id", "type": "string"},
    {"name": "timestamp", "type": {"type": "long", "logicalType": "timestamp-millis"}},
    {"name": "tenant_id", "type": "string"},
    {"name": "event_type", "type": {"type": "enum", "name": "EventType", "symbols": ["AUTHN_SUCCESS", "AUTHN_FAILURE", "AUTHZ_ALLOW", "AUTHZ_DENY", "TOKEN_ISSUE", "TOKEN_REFRESH", "TOKEN_REVOKE", "USER_CREATE", "USER_UPDATE", "USER_DELETE", "ROLE_ASSIGN", "POLICY_CREATE", "POLICY_UPDATE", "MFA_ENROLL", "MFA_VERIFY", "CONSENT_GRANT", "CONSENT_REVOKE"]}},
    {"name": "actor", "type": {"type": "record", "name": "Actor", "fields": [{"name": "type", "type": "string"}, {"name": "id", "type": "string"}, {"name": "ip", "type": ["null", "string"]}]}},
    {"name": "target", "type": {"type": "record", "name": "Target", "fields": [{"name": "type", "type": "string"}, {"name": "id", "type": "string"}]}},
    {"name": "result", "type": {"type": "enum", "name": "Result", "symbols": ["SUCCESS", "FAILURE", "PARTIAL"]}},
    {"name": "details", "type": {"type": "map", "values": "string"}},
    {"name": "risk_score", "type": ["null", "float"]}
  ]
}
```

**Failure Scenarios & Recovery:**
| Scenario | Detection | Recovery |
|----------|-----------|----------|
| **Kafka broker down** | Producer ack=all fails | Retry with backoff; buffer in memory (max 10k events) |
| **Flink job fails** | Checkpoint lag > 5 min | Restart from last checkpoint; exactly-once |
| **S3 write fails** | Flink sink error | Retry; dead letter queue to Kafka `iam.audit.dlq` |
| **ClickHouse load fails** | Load job error | Retry; manual re-load from S3 Parquet |
| **Cross-region replication lag** | CloudWatch metric > 1 min | Alert; failover read traffic to primary region |

### 7.6 Bottleneck Analysis

| Bottleneck | Cause | Mitigation |
|------------|-------|------------|
| **Password hashing (Argon2id)** | CPU-intensive (~100ms) | Offload to dedicated worker pool; async verification; cache verified hashes for 1 min (controversial, opt-in) |
| **JWT verification at gateway** | RSA signature verify ~1ms | Cache JWKS; use EC-P256 (faster); hardware acceleration (AWS Nitro) |
| **Policy evaluation** | Complex ABAC rules | Compile to bytecode; cache compiled policies; limit policy depth; async for non-critical |
| **Redis hot keys** | Popular tenant/user keys | Redis Cluster sharding; local cache (Caffeine) for top 1% keys; read replicas |
| **PostgreSQL write contention** | Admin operations on same tenant | Partition by tenant; optimistic locking; batch admin writes |
| **Audit log ingestion** | Burst traffic | Kafka buffering; Flink batching (1000 events or 5s); backpressure to services |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Strategy |
|-------|------------------|
| **API Gateway** | Stateless fleet behind L4 LB; auto-scale on CPU > 60% or latency p99 > 50ms; 75 instances at peak |
| **AuthN/AuthZ Services** | Stateless gRPC services; Kubernetes HPA on request latency + queue depth; 50 pods each |
| **Policy Service (PDP)** | Stateless; cache compiled policies locally + Redis; scale on evaluation latency |
| **PostgreSQL (Aurora Global)** | Writer: 1 primary per region (promotable); Readers: 5 per region; auto-scale storage |
| **Redis Cluster** | 90 shards (3 nodes each = 270 nodes); hash slots on `tenant_id`; read replicas for hot tenants |
| **DynamoDB** | On-demand capacity; global tables auto-scale |
| **Kafka (MSK)** | 100 partitions; add brokers for throughput; tiered storage for retention |
| **Flink/ClickHouse** | Flink: parallelism = partitions; ClickHouse: 3 shards × 3 replicas |

### Load Balancing
- **External**: Route53 latency-based routing → CloudFront → ALB (cross-zone enabled)
- **Internal**: gRPC with client-side load balancing (Envoy sidecar) + service discovery (Cloud Map)
- **Gateway → Services**: Least-request algorithm; circuit breaker per upstream

### Fault Tolerance

| Component | Redundancy | Failover | Graceful Degradation |
|-----------|------------|----------|---------------------|
| **API Gateway** | 3 AZs, 25 instances/AZ | ALB health checks (5s interval) | N/A (entry point) |
| **AuthN Service** | 3 AZs, min 10 pods/AZ | k8s reschedule (<30s) | Cache last known good user record (5 min) |
| **AuthZ Service** | 3 AZs, min 10 pods/AZ | k8s reschedule | Allow on cache hit; deny on cache miss (fail closed) |
| **PostgreSQL** | Aurora Global: 1 writer + 5 readers/region | Promote reader in <30s | Read-only mode for authZ (cached policies) |
| **Redis** | Cluster: 3-node replica per shard | Automatic failover (<5s) | Local cache fallback (Caffeine, 10k entries) |
| **DynamoDB** | Global tables: 3 regions | Automatic | Regional endpoint fallback |
| **Kafka** | MSK: 3 AZs, replication factor 3 | ISR reassignment | Buffer in producer (10k events) |
| **KMS** | Regional, multi-AZ | Automatic | Cache keys locally (1hr) |

### Availability & Disaster Recovery

| Metric | Target | Implementation |
|--------|--------|----------------|
| **RTO** | 15 min | Multi-region active-active; automated failover (Route53 health checks + Lambda) |
| **RPO** | 1 min | Aurora Global (async replication <1s); DynamoDB Global (async <1s); Kafka MirrorMaker |
| **Backup** | Daily snapshots | Aurora automated backups (35 days); DynamoDB PITR (35 days); S3 versioning |
| **Chaos Engineering** | Monthly | Simulate AZ loss, Redis failover, DB failover, network partition |

**Multi-Region Architecture:**
```
us-east-1 (Primary)          eu-west-1 (Secondary)          ap-southeast-2 (Tertiary)
┌─────────────────────┐      ┌─────────────────────┐      ┌─────────────────────┐
│ Route53 (Latency)   │      │ Route53 (Latency)   │      │ Route53 (Latency)   │
│ CloudFront          │      │ CloudFront          │      │ CloudFront          │
│ ALB                 │      │ ALB                 │      │ ALB                 │
│ Gateway Fleet       │      │ Gateway Fleet       │      │ Gateway Fleet       │
│ AuthN/AuthZ Pods    │      │ AuthN/AuthZ Pods    │      │ AuthN/AuthZ Pods    │
│ Aurora Writer       │◄────►│ Aurora Reader       │◄────►│ Aurora Reader       │
│ (Promotable)        │      │ (Promotable)        │      │ (Promotable)        │
│ Redis Cluster       │      │ Redis Cluster       │      │ Redis Cluster       │
│ DynamoDB Global     │◄────►│ DynamoDB Global     │◄────►│ DynamoDB Global     │
│ MSK                 │◄────►│ MSK MirrorMaker     │◄────►│ MSK MirrorMaker     │
└─────────────────────┘      └─────────────────────┘      └─────────────────────┘
```

### Performance Optimization

| Optimization | Impact |
|--------------|--------|
| **JWKS caching at gateway** | Eliminates 99% of key fetch calls; 1ms → 0.01ms |
| **Compiled policy bytecode in Redis** | ABAC eval 50ms → 5ms |
| **User roles/attributes in Redis** | AuthZ avoids PG round-trip; 10ms → 0.5ms |
| **Connection pooling (PgBouncer, Redis)** | Reduces connection overhead; supports 10K concurrent |
| **gRPC with keepalive** | Eliminates TCP/TLS handshake per request |
| **Async audit logging** | Removes 5-10ms from authN/authZ critical path |
| **Read replicas for PG** | Scales read throughput 5x for user/group/role queries |
| **Local Caffeine cache (top 1% keys)** | Sub-µs for hottest tenant/user data |

---

## 9. Security & Data Protection

### Authentication
- **Passwords**: Argon2id (memory=64MB, iterations=3, parallelism=4); never log; constant-time compare
- **MFA**: 
  - TOTP: RFC 6238, SHA-1, 30s window, ±1 skew
  - WebAuthn/FIDO2: CTAP2, attestation verification, resident keys
  - Push: Encrypted payload via notification service; user approval required
  - Backup codes: 10 codes, SHA-256 hashed, single-use
- **Passwordless**: Magic links (JWT, 10 min TTL, single-use); Email OTP (6 digits, 5 min, rate limited)
- **Session**: HttpOnly, Secure, SameSite=Strict cookies; 24hr idle timeout; concurrent limit (default 5)
- **Brute Force Protection**: Per-IP (5/min), per-user (10/hr), per-account lockout (5 failures → 15 min)

### Authorization
- **RBAC**: Role hierarchy (inheritance), scoped roles (tenant, resource, resource-group), time-bound assignments
- **ABAC**: Cedar policies (AWS) or Rego (OPA); deny-by-default; obligations for masking/logging
- **Policy Decision Point**: Stateless, cache-compiled policies, <50ms p99
- **Admin RBAC**: `iam:admin` (full), `iam:security-admin` (MFA, risk, policies), `iam:auditor` (read-only), `iam:user-admin` (users/groups only)

### Data Encryption
| State | Mechanism | Key Management |
|-------|-----------|----------------|
| **In Transit** | TLS 1.3 (all internal + external) | ACM for public; mTLS (SPIFFE) for service mesh |
| **At Rest (PG)** | AES-256 (Aurora encryption) | AWS KMS (customer-managed CMK, auto-rotation yearly) |
| **At Rest (Redis)** | AES-256 (ElastiCache encryption) | AWS KMS |
| **At Rest (DynamoDB)** | AES-256 | AWS KMS |
| **At Rest (S3)** | SSE-KMS (audit logs) | AWS KMS (separate CMK) |
| **Secrets** | KMS envelope encryption | KMS + Secrets Manager (auto-rotation 30 days) |
| **JWT Signing** | RS256 / ES256 | KMS asymmetric keys (never leave KMS) |

### PII / Sensitive Data Handling
- **Minimization**: Only collect required attributes (email, name, department); no SSN, salary in IAM
- **Masking**: Audit logs mask `password_hash`, `mfa_secret`, `client_secret`; email partially masked in logs (`j***@example.com`)
- **Access Control**: 
  - DB: Column-level grants (only `user_service` reads `password_hash`)
  - API: Field-level permissions (admin sees all; user sees own)
- **Retention**: GDPR Art. 17 - delete user data within 30 days of request (soft delete → anonymize → purge)
- **Data Residency**: Tenant data pinned to region via Aurora Global / DynamoDB Global configuration

### Abuse Prevention
- **Rate Limiting**: 
  - AuthN: 5 req/min/IP, 20 req/min/user (sliding window, Redis Lua)
  - Token: 100 req/sec/client (token bucket)
  - Admin: 100 req/min/user
- **WAF**: AWS WAF managed rules (OWASP Top 10) + custom rules (block known bad IPs, SQLi patterns)
- **Bot Detection**: CloudFront Bot Control + device fingerprinting (JA3, canvas)
- **Credential Stuffing**: Detect via failed login velocity; challenge with CAPTCHA/hCaptcha
- **Token Theft Detection**: 
  - Refresh token rotation (reuse detection → revoke all user tokens)
  - Device fingerprint binding (optional)
  - Impossible travel detection on token use

### Audit Logging
- **Immutable**: Kafka → S3 (Object Lock compliance mode) → Glacier Vault Lock
- **Comprehensive**: Every authN attempt, authZ decision, token op, admin action, policy change
- **Tamper-Evident**: Hash chain per tenant (each event includes `prev_event_hash`)
- **Queryable**: ClickHouse for recent (1 year); Athena for archive (7 years)
- **Alerting**: Real-time alerts on: mass failures, privilege escalation, policy deletion, bulk user deletion

---

## 10. Observability & Operations

### Metrics (Prometheus + Grafana)

| Category | Key Metrics | Alert Threshold |
|----------|-------------|-----------------|
| **AuthN** | `iam_authn_requests_total{result="success|failure"}`, `iam_authn_latency_seconds{p50,p95,p99}`, `iam_mfa_challenge_total{type,result}`, `iam_account_lockout_total` | p99 > 500ms; failure rate > 5% |
| **AuthZ** | `iam_authz_requests_total{decision="allow|deny"}`, `iam_authz_latency_seconds{p50,p95,p99}`, `iam_policy_eval_duration_seconds` | p99 > 50ms; deny rate spike > 3σ |
| **Tokens** | `iam_token_issued_total{type="access|refresh|id"}`, `iam_token_refresh_total`, `iam_token_revoked_total`, `iam_jwks_fetch_total` | Refresh failure rate > 1% |
| **Infrastructure** | `iam_redis_memory_usage_bytes`, `iam_redis_connected_clients`, `iam_pg_connections_active`, `iam_kafka_consumer_lag` | Redis memory > 80%; PG connections > 80%; Kafka lag > 10k |
| **Business** | `iam_active_users_daily`, `iam_active_tenants`, `iam_policy_count`, `iam_federated_logins_total` | DAU drop > 20% WoW |

### Logging
- **Format**: JSON, structured, correlation IDs (`x-request-id` propagated via gRPC metadata)
- **Levels**: ERROR (failures), WARN (degraded), INFO (key lifecycle events), DEBUG (dev only)
- **Key Fields**: `timestamp`, `level`, `service`, `trace_id`, `span_id`, `tenant_id`, `user_id`, `event_type`, `message`, `context`
- **Sampling**: 100% ERROR/WARN; 10% INFO (tail-based sampling for traces)
- **Storage**: Loki (30 days hot), S3 (1 year warm), Glacier (7 years cold)

### Distributed Tracing (AWS X-Ray / OpenTelemetry)
- **Propagation**: W3C TraceContext headers (`traceparent`, `tracestate`)
- **Instrumentation**: All gRPC services, Kafka producers/consumers, DB queries, Redis ops, HTTP clients
- **Key Spans**: 
  - `authn.login` (credential verify → MFA → token issue)
  - `authz.evaluate` (policy fetch → attribute resolve → decision)
  - `token.validate` (JWKS fetch → signature verify → claims check)
  - `admin.policy.create` (validate → persist → compile → cache)
- **Sampling**: 100% errors; 1% success; adaptive for high-throughput

### Alerting (PagerDuty + Slack)
| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| **AuthN High Latency** | p99 > 500ms for 5min | P1 | Check PG/Redis health; scale gateway |
| **AuthZ High Latency** | p99 > 50ms for 5min | P1 | Check policy cache hit rate; scale PDP |
| **AuthN Failure Spike** | Failure rate > 5% for 2min | P1 | Check credential service; WAF blocks |
| **Redis Memory Pressure** | Used > 80% maxmemory | P2 | Evict cold keys; scale cluster |
| **PG Replication Lag** | > 30s for 5min | P2 | Check writer load; promote reader |
| **Kafka Consumer Lag** | > 10k for 10min | P2 | Scale Flink; check backpressure |
| **Key Rotation Failed** | Job fails 2x | P3 | Manual rotation; check KMS |
| **Audit Pipeline Lag** | S3 → ClickHouse > 1hr | P3 | Check Flink job; reload from S3 |

### Operational Recovery

| Incident | Diagnosis | Recovery |
|----------|-----------|----------|
| **AuthN unavailable** | Check gateway → AuthN pods → PG/Redis | Failover to standby region (Route53); scale pods |
| **AuthZ denying all** | Check PDP logs; policy cache empty? | Recompile policies; warm cache; fail open for cached decisions |
| **Refresh tokens not working** | Check Redis connectivity; token format | Verify Redis cluster; check key rotation; manual token revoke |
| **Policy changes not propagating** | Check Kafka → PolicyCompiler → Redis | Restart compiler; manual cache push; check version |
| **Cross-region replication lag** | CloudWatch metrics; Aurora/DynamoDB status | Pause writes to lagging region; investigate network |
| **Audit data loss** | Check Kafka → Flink → S3 → ClickHouse | Replay from Kafka (retention 7 days); reload from S3 Parquet |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Rationale | Alternatives Rejected |
|----------|-----------|----------------------|
| **Hybrid RBAC + ABAC (Cedar)** | RBAC for coarse-grained (fast, familiar); ABAC for fine-grained (context-aware). Cedar: purpose-built for IAM, fast eval, human-readable. | Pure RBAC (insufficient for context); Pure ABAC (complex, slower); XACML (verbose, slow); Custom DSL (maintenance burden) |
| **JWT Access + Opaque Refresh** | JWT: stateless validation, scales to 1M+ validations/sec. Opaque refresh: immediate revocation, rotation detection, no payload exposure. | All JWT (revocation requires deny list = lookup); All opaque (validation requires lookup = latency) |
| **Aurora Global for User Data** | PostgreSQL compatibility, JSONB for attributes, active-active multi-region, managed, strong consistency for writes. | CockroachDB (less mature PG compat); DynamoDB (no complex queries/joins); Spanner (cost, vendor lock-in) |
| **Redis for Sessions/Tokens/Cache** | Sub-ms latency, rich structures, Lua atomicity, TTL, pub/sub, Cluster mode. | Memcached (no persistence, no structures); DynamoDB (higher latency, cost); Etcd (not for high-throughput cache) |
| **Kafka for Audit Logs** | High throughput, replay, exactly-once, retention, ecosystem. | Kinesis (less tooling, no replay); EventBridge (cost at scale); Direct to S3 (no buffering/ordering) |
| **Cedar for Policies** | AWS-native, designed for IAM, fast (Rust), type-safe, GitOps-friendly. | OPA/Rego (general-purpose, slower for IAM); XACML (XML, complex); Custom (reinventing wheel) |
| **Argon2id for Passwords** | Memory-hard, GPU/ASIC resistant, winner of PHC. | bcrypt (less memory-hard); PBKDF2 (not memory-hard); scrypt (less adopted) |
| **Multi-Region Active-Active** | RTO 15 min, RPO 1 min, latency-based routing, disaster survival. | Active-passive (higher RTO); Single-region (no DR) |
| **Async Audit Pipeline** | Removes I/O from critical path; handles bursts; durable. | Sync DB write (latency, contention); Fire-and-forget UDP (loss) |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **Aurora Global write latency** | Cross-region writes ~50-100ms | Route writes to local region writer; async replication for reads |
| **Redis Cluster resharding** | Brief unavailability during scaling | Pre-provision shards (90); scale vertically first |
| **Policy compilation latency** | Complex policies take seconds to compile | Async compilation; versioned cache; incremental compilation |
| **JWT revocation delay** | Up to 5 min (access token TTL) | Short TTL (5 min); refresh token rotation; deny list for critical revocations |
| **Federation JIT race conditions** | Concurrent logins create duplicate users | DynamoDB conditional write (`attribute_not_exists`) |
| **Audit log query latency** | ClickHouse fast for recent; Athena slow for archive | Tiered storage; pre-aggregated dashboards; materialized views |

### Future Improvements

| Improvement | Effort | Value |
|-------------|--------|-------|
| **Continuous Access Evaluation (CAEP)** | Medium | Real-time token revocation via event stream (Shared Signals Framework) |
| **Fine-Grained Authorization (FGA) as a Service** | High | Decoupled authZ for applications (Google Zanzibar style) |
| **ML-Based Risk Scoring** | High | Adaptive MFA, anomaly detection, compromised credential detection |
| **Passwordless by Default** | Medium | WebAuthn as primary; passwords deprecated |
| **Verifiable Credentials / DID** | High | Decentralized identity, interoperability |
| **Policy Testing Framework** | Medium | Unit tests for Cedar policies; CI/CD integration |
| **Cost Optimization** | Ongoing | Graviton for compute; S3 Intelligent Tiering; Redis tiered memory |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Hybrid RBAC + ABAC with Cedar**: Coarse-grained roles for simplicity + fine-grained policies for context-aware decisions. Cedar chosen for IAM-specific design, performance, and AWS integration.
2. **JWT Access Tokens + Opaque Refresh Tokens**: Stateless validation for high-throughput token checks (1M/sec) with immediate revocation via opaque refresh tokens stored in Redis.
3. **Multi-Region Active-Active (Aurora Global + DynamoDB Global + MSK)**: Meets RTO 15min / RPO 1min; latency-based routing; automatic failover.
4. **Async Audit Pipeline (Kafka → Flink → S3/ClickHouse)**: Decouples audit logging from critical auth path; handles bursts; provides 7-year immutable retention.
5. **Risk-Based Authentication with Adaptive MFA**: Impossible travel, new device, IP reputation, behavioral ML — step-up only when needed, reducing friction.

### Biggest Technical Challenges
1. **Sub-50ms AuthZ at Scale**: Solved by compiled policy bytecode in Redis, local attribute caches, stateless PDP horizontal scaling.
2. **Immediate Revocation with Stateless Tokens**: Solved by short-lived JWT (5 min) + opaque refresh tokens with rotation + Redis-backed deny list for critical revocations.
3. **Multi-Region Consistency for User Writes**: Aurora Global provides <1s replication; writes routed to local writer; reads from local readers with staleness awareness.
4. **Policy Change Propagation**: Versioned policy cache + Redis pub/sub invalidation + async compilation ensures <1s propagation to all PDP instances.
5. **Audit Log Durability + Queryability**: Kafka buffering + Flink exactly-once + Parquet on S3 + ClickHouse for recent + Athena for archive.

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Consistency vs Latency (AuthZ)** | Eventual consistency for policy cache (1s) | Strong consistency on every decision |
| **Revocation vs Stateless** | Short JWT + opaque refresh | Pure stateless (no revocation) or pure stateful (lookup per request) |
| **Multi-Region Active-Active vs Cost** | 3 regions active | 2-3x infrastructure cost vs single-region |
| **ABAC Flexibility vs Complexity** | Cedar policies | Simpler but less expressive RBAC-only |
| **Async Audit vs Real-time** | 1-5 min pipeline latency | Immediate audit visibility |

### Potential Follow-up Questions
1. **How do you handle "zombie" access tokens after revocation?** → Short TTL (5 min), refresh token rotation, critical revocation deny list pushed to gateways.
2. **What if Cedar policy evaluation exceeds 50ms?** → Timeout fallback (deny), async evaluation for non-critical, policy complexity limits, compiled bytecode caching.
3. **How do you prevent token replay attacks?** → Refresh token rotation (reuse detection revokes all), JWT `jti` + short expiry, optional TLS token binding.
4. **How does JIT provisioning handle concurrent first logins?** → DynamoDB conditional write on `federated_identities`; loser reads existing mapping.
5. **What happens during Aurora Global failover?** → Route53 health check fails → promotes reader in target region (30s) → DNS updates (60s TTL) → clients reconnect.
6. **How do you test ABAC policies?** → Policy testing framework: unit tests with fixture data, dry-run API, CI/CD gate on policy changes.
7. **How do you migrate from legacy IAM?** → Strangler fig: proxy legacy → new; SCIM sync; dual-write during transition; gradual cutover.
8. **What's the blast radius of a Redis failure?** → Local Caffeine cache (10k hot keys) serves 90% of reads for 5 min; PDP fails closed; sessions lost (users re-login).
9. **How do you handle schema evolution for user attributes?** → JSONB in PostgreSQL; Cedar policies use optional chaining; versioned attribute contracts.
10. **How do you enforce least privilege for service accounts?** → Client credentials flow; short-lived tokens; scoped permissions; audit all service-to-service calls.