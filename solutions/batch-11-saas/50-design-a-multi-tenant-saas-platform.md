# System Design: Multi-Tenant SaaS Platform

## 1. Problem Understanding

### Problem Statement
Design a multi-tenant SaaS platform that allows multiple independent customers (tenants) to share a single application instance while maintaining data isolation, customization, and operational independence. The platform must support tenant provisioning, configuration management, custom domain mapping, usage metering, billing, and seamless tenant migration between isolation tiers.

### Clarifying Questions
| Question | Resolution |
|----------|------------|
| **Isolation levels required?** | Three tiers: Shared Database (row-level security), Shared Schema (separate schemas per tenant), Dedicated Database (separate DB instance per tenant). Tenants can migrate between tiers. |
| **Customization scope?** | Per-tenant configuration (feature flags, UI themes, business rules), custom schema extensions (up to 50 custom fields per tenant), custom workflows via plugin system. |
| **Data residency requirements?** | Support for EU (GDPR), US, APAC regions. Tenant data must remain in selected region. Cross-region replication only for disaster recovery. |
| **Tenant scale?** | Target: 10,000 tenants, 1M total users. 90% small (<100 users), 9% medium (100-1000 users), 1% large (>1000 users). |
| **Migration requirements?** | Zero-downtime migration between isolation tiers. Schema changes must be backward compatible. |
| **Billing model?** | Usage-based (API calls, storage, active users) + tier-based (isolation level). Monthly invoicing with real-time usage tracking. |

### Scope & Assumptions
**In Scope:**
- Tenant lifecycle management (provision, configure, suspend, delete, migrate)
- Multi-tier isolation: Shared DB (RLS), Shared Schema, Dedicated DB
- Per-tenant configuration store with versioning and rollback
- Custom domain mapping with automated TLS certificate provisioning (ACME/Let's Encrypt)
- Usage metering, billing integration, invoice generation
- Cross-region deployment with data residency enforcement
- Admin portal for platform operators

**Out of Scope:**
- Application business logic (CRM, ERP, etc.) — platform provides foundation only
- Tenant-specific custom code execution (no FaaS for tenant code)
- Advanced ML/AI personalization per tenant
- White-label mobile app distribution

### Actors / User Roles
| Role | Description |
|------|-------------|
| **Platform Admin** | Manages platform, monitors health, handles tenant escalations, configures global defaults |
| **Tenant Admin** | Manages tenant users, configures tenant settings, views usage/billing, manages custom domains |
| **Tenant User** | Consumes the SaaS application (authenticated via tenant's IdP or platform auth) |
| **Billing System** | Consumes usage events, generates invoices, handles payments |
| **Migration Service** | Orchestrates zero-downtime tenant migrations between isolation tiers |

---

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | Provision new tenant with selected isolation tier and region in < 5 minutes | P0 |
| FR-2 | Support three isolation tiers: Shared DB (RLS), Shared Schema, Dedicated DB | P0 |
| FR-3 | Per-tenant configuration with versioning, rollout, and rollback | P0 |
| FR-4 | Custom domain mapping with automated TLS certificate provisioning (ACME/Let's Encrypt) | P0 |
| FR-5 | Real-time usage metering (API calls, storage, active users, compute) | P0 |
| FR-6 | Billing integration: usage aggregation, invoice generation, payment webhook handling | P0 |
| FR-7 | Zero-downtime tenant migration between isolation tiers | P0 |
| FR-8 | Data residency enforcement: tenant data never leaves selected region | P0 |
| FR-9 | Tenant suspension/deletion with data retention policy (30-day soft delete) | P1 |
| FR-10 | Platform admin dashboard: tenant health, usage, migration status, alerts | P1 |
| FR-11 | Tenant admin portal: configuration, users, domains, usage, billing history | P1 |
| FR-12 | Schema extension API: tenants can add up to 50 custom fields per entity | P2 |
| FR-13 | Feature flag system per tenant with gradual rollout support | P2 |
| FR-14 | Audit logging for all tenant admin and platform admin actions | P2 |

### Non-Functional Requirements (NFR)
| ID | Requirement | Target |
|----|-------------|--------|
| NFR-1 | **Availability** | 99.95% (platform), 99.9% (per tenant) |
| NFR-2 | **Latency (p99)** | < 200ms for API calls (excluding tenant app logic) |
| NFR-3 | **Provisioning time** | < 5 minutes for new tenant (shared tiers), < 30 minutes (dedicated DB) |
| NFR-4 | **Migration downtime** | < 30 seconds (read-only window) for tier migration |
| NFR-5 | **Data durability** | 99.999999999% (11 9's) — S3 + Aurora/DynamoDB replication |
| NFR-6 | **Scalability** | Support 10,000 tenants, 1M users, 100K RPS aggregate |
| NFR-7 | **Isolation** | No data leakage between tenants; noisy neighbor protection via quotas |
| NFR-8 | **Compliance** | GDPR (EU), SOC 2 Type II, ISO 27001 |
| NFR-9 | **Recovery** | RTO < 4 hours, RPO < 15 minutes (cross-region DR) |
| NFR-10 | **Security** | Encryption at rest (AES-256), in transit (TLS 1.3), tenant key management (KMS) |

### Out of Scope
- Tenant-specific custom code execution (serverless functions per tenant)
- Advanced ML-based personalization per tenant
- White-label mobile app build/distribution pipeline
- Tenant-managed infrastructure (no BYO cloud account)
- Real-time collaboration features (operational transformation/CRDTs)

---

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Calculation |
|--------|-------|-------------|
| Total Tenants | 10,000 | Target |
| Total Users | 1,000,000 | 100 users/tenant average |
| DAU (Daily Active Users) | 300,000 | 30% of total users |
| MAU (Monthly Active Users) | 700,000 | 70% of total users |
| Peak Concurrent Users | 50,000 | ~17% of DAU |
| **Aggregate RPS (Read)** | **50,000** | 50K concurrent × 1 req/sec avg |
| **Aggregate RPS (Write)** | **5,000** | 10:1 read:write ratio |
| Peak RPS (×3) | 150,000 read / 15,000 write | Black Friday / month-end |

### Per-Tenant Distribution (Pareto)
| Tier | % Tenants | Avg Users/Tenant | RPS/Tenant (Peak) | Isolation Tier |
|------|-----------|------------------|-------------------|----------------|
| Small | 90% (9,000) | 50 | 10 | Shared DB (RLS) |
| Medium | 9% (900) | 500 | 100 | Shared Schema |
| Large | 1% (100) | 5,000 | 1,000 | Dedicated DB |

### Read / Write Ratio
- **Platform APIs (provisioning, config, billing)**: 95% read / 5% write
- **Tenant Application APIs**: 90% read / 10% write (typical SaaS)
- **Usage Metering**: 100% write (ingestion), 5% read (dashboards)

### Storage Estimation
| Data Type | Per Tenant (Avg) | Total (10K Tenants) | Growth/Year |
|-----------|------------------|---------------------|-------------|
| Core relational data (PostgreSQL) | 500 MB | 5 TB | 2× |
| Custom schema extensions (JSONB) | 50 MB | 500 GB | 3× |
| Configuration store (Redis) | 1 MB | 10 GB | 1.5× |
| Usage events (Kafka/S3) | 100 MB/day | 1 TB/day | 2× |
| Audit logs (S3) | 10 MB/day | 100 GB/day | 2× |
| Backups (Aurora snapshots) | 2× primary | 10 TB | 2× |
| **Total (Year 1)** | ~600 MB | **~6 TB** | — |
| **Total (Year 3)** | ~2 GB | **~20 TB** | — |

### Bandwidth Estimation
| Direction | Calculation | Peak |
|-----------|-------------|------|
| **Ingress (API + Usage events)** | 150K RPS × 2 KB avg | 300 MB/s (2.4 Gbps) |
| **Egress (API responses + CDN)** | 150K RPS × 5 KB avg | 750 MB/s (6 Gbps) |
| **Inter-region replication** | 1 TB/day cross-region | 12 MB/s (100 Mbps) |

### Key Observations Influencing Architecture
1. **Highly skewed tenant distribution** — 90% of tenants are small, favoring shared infrastructure with strong isolation
2. **Migration is a first-class operation** — Architecture must support live data migration between isolation tiers
3. **Usage metering is high-volume write path** — Requires async ingestion (Kafka) with batch aggregation
4. **Data residency is non-negotiable** — Regional deployment with no cross-region data flow for tenant data
5. **Configuration reads are latency-sensitive** — Must be served from in-memory cache (Redis) with < 5ms p99
6. **Dedicated DB tenants need independent scaling** — Aurora Serverless v2 or RDS with read replicas per tenant

---

## 4. API Design

### API Endpoints

#### Tenant Lifecycle Management
```
POST   /api/v1/tenants                    # Provision new tenant
GET    /api/v1/tenants                    # List tenants (platform admin)
GET    /api/v1/tenants/{tenant_id}        # Get tenant details
PATCH  /api/v1/tenants/{tenant_id}        # Update tenant (tier, region, status)
POST   /api/v1/tenants/{tenant_id}/migrate # Initiate tier migration
GET    /api/v1/tenants/{tenant_id}/migrate/{migration_id} # Migration status
DELETE /api/v1/tenants/{tenant_id}        # Soft delete tenant (30-day retention)
```

#### Tenant Configuration
```
GET    /api/v1/tenants/{tenant_id}/config              # Get effective config (merged with defaults)
GET    /api/v1/tenants/{tenant_id}/config/versions     # List config versions
POST   /api/v1/tenants/{tenant_id}/config              # Create new config version
GET    /api/v1/tenants/{tenant_id}/config/versions/{v} # Get specific version
POST   /api/v1/tenants/{tenant_id}/config/versions/{v}/rollback # Rollback to version
GET    /api/v1/tenants/{tenant_id}/config/diff/{v1}/{v2} # Diff two versions
```

#### Custom Domain Management
```
POST   /api/v1/tenants/{tenant_id}/domains             # Add custom domain
GET    /api/v1/tenants/{tenant_id}/domains             # List domains
GET    /api/v1/tenants/{tenant_id}/domains/{domain_id} # Domain status (DNS, TLS)
DELETE /api/v1/tenants/{tenant_id}/domains/{domain_id} # Remove domain
POST   /api/v1/tenants/{tenant_id}/domains/{domain_id}/verify # Trigger DNS/TLS verification
```

#### Schema Extensions
```
POST   /api/v1/tenants/{tenant_id}/schema/extensions   # Add custom field
GET    /api/v1/tenants/{tenant_id}/schema/extensions   # List extensions
PATCH  /api/v1/tenants/{tenant_id}/schema/extensions/{ext_id} # Update extension
DELETE /api/v1/tenants/{tenant_id}/schema/extensions/{ext_id} # Remove extension
```

#### Feature Flags
```
POST   /api/v1/tenants/{tenant_id}/flags               # Create flag
GET    /api/v1/tenants/{tenant_id}/flags               # List flags
PATCH  /api/v1/tenants/{tenant_id}/flags/{flag_id}     # Update flag (rollout %, targeting)
DELETE /api/v1/tenants/{tenant_id}/flags/{flag_id}     # Delete flag
```

#### Usage & Billing
```
GET    /api/v1/tenants/{tenant_id}/usage               # Current usage (real-time)
GET    /api/v1/tenants/{tenant_id}/usage/history       # Historical usage (paginated)
GET    /api/v1/tenants/{tenant_id}/billing/invoices    # List invoices
GET    /api/v1/tenants/{tenant_id}/billing/invoices/{id} # Invoice details (PDF/JSON)
POST   /api/v1/webhooks/billing                        # Payment provider webhooks
```

#### Platform Admin
```
GET    /api/v1/admin/tenants                           # All tenants with filters
GET    /api/v1/admin/tenants/{tenant_id}/health        # Tenant health check
GET    /api/v1/admin/migrations                        # All migrations status
GET    /api/v1/admin/usage/aggregate                   # Platform-wide usage
GET    /api/v1/admin/alerts                            # Platform alerts
```

### Request / Response Examples

#### Provision Tenant
```json
// POST /api/v1/tenants
{
  "name": "Acme Corporation",
  "slug": "acme-corp",
  "isolation_tier": "shared_schema",  // "shared_db" | "shared_schema" | "dedicated_db"
  "region": "us-east-1",
  "admin_email": "admin@acme.com",
  "plan": "professional",
  "custom_domains": ["app.acme.com"],
  "initial_config": {
    "theme": "dark",
    "features": {"advanced_analytics": true},
    "limits": {"api_calls_per_month": 1000000}
  }
}

// Response: 202 Accepted
{
  "tenant_id": "tnnt_abc123",
  "status": "provisioning",
  "estimated_ready_at": "2024-01-15T10:05:00Z",
  "provisioning_job_id": "job_xyz789"
}
```

#### Get Effective Configuration (Tenant Admin / Application)
```json
// GET /api/v1/tenants/tnnt_abc123/config
// Response: 200 OK
{
  "tenant_id": "tnnt_abc123",
  "version": 42,
  "updated_at": "2024-01-10T14:30:00Z",
  "config": {
    "theme": "dark",
    "features": {
      "advanced_analytics": true,
      "beta_new_ui": false
    },
    "limits": {
      "api_calls_per_month": 1000000,
      "storage_gb": 100,
      "max_users": 500
    },
    "integrations": {
      "slack_webhook_url": "***",
      "sso_saml_enabled": true
    }
  },
  "defaults_applied": ["limits.max_users", "features.beta_new_ui"]
}
```

#### Usage Metering Event (Internal - High Volume)
```json
// POST /internal/v1/usage/events (batched, async via Kafka)
{
  "events": [
    {
      "tenant_id": "tnnt_abc123",
      "event_type": "api_call",
      "timestamp": "2024-01-15T10:30:00.123Z",
      "dimensions": {
        "endpoint": "/api/v1/orders",
        "method": "POST",
        "status_code": 201
      },
      "metrics": {
        "count": 1,
        "latency_ms": 45,
        "response_bytes": 1024
      }
    },
    {
      "tenant_id": "tnnt_abc123",
      "event_type": "storage",
      "timestamp": "2024-01-15T10:30:00Z",
      "dimensions": {"bucket": "tenant-data"},
      "metrics": {"bytes": 104857600}
    }
  ]
}
```

### Authentication / Authorization
- **Platform Admin APIs**: mTLS + IAM roles (AWS IAM / OIDC)
- **Tenant Admin APIs**: OAuth 2.0 / OIDC via tenant's IdP (SAML/OIDC) or platform-managed Cognito
- **Tenant Application APIs**: JWT issued by tenant's IdP or platform token service; validated at API Gateway
- **Internal Services**: mTLS + SPIFFE/SPIRE for service-to-service auth
- **Usage Ingestion**: Pre-shared API key per tenant (rotated monthly)

### Pagination / Filtering
- List endpoints support `?page=1&page_size=50&sort=-created_at`
- Filtering: `?status=active&region=us-east-1&tier=dedicated_db`
- Cursor-based pagination for high-volume lists (usage events, audit logs)

### Idempotency
- All mutating endpoints (POST, PATCH, DELETE) require `Idempotency-Key` header
- Keys stored in Redis with 24-hour TTL; duplicate requests return original response
- Provisioning and migration operations use server-generated job IDs for tracking

### Error Handling
| Code | Scenario | Retryable |
|------|----------|-----------|
| 400 | Validation error (invalid config, domain format) | No |
| 401 | Invalid/expired token | No (re-auth) |
| 403 | Insufficient permissions (cross-tenant access) | No |
| 404 | Tenant/domain/config not found | No |
| 409 | Conflict (duplicate slug, domain in use, migration in progress) | No |
| 422 | Business rule violation (tier limits exceeded) | No |
| 429 | Rate limited (per-tenant quotas) | Yes (Retry-After) |
| 500 | Internal error | Yes (exponential backoff) |
| 503 | Service unavailable (migration, maintenance) | Yes |

---

## 5. Data Model & Database Design

### Core Entities

```mermaid
erDiagram
    TENANT ||--o{ TENANT_CONFIG : "has"
    TENANT ||--o{ TENANT_DOMAIN : "owns"
    TENANT ||--o{ SCHEMA_EXTENSION : "extends"
    TENANT ||--o{ FEATURE_FLAG : "controls"
    TENANT ||--o{ USAGE_AGGREGATE : "generates"
    TENANT ||--o{ BILLING_INVOICE : "receives"
    TENANT ||--o{ MIGRATION_JOB : "undergoes"
    TENANT ||--o{ AUDIT_LOG : "produces"
    
    TENANT {
        uuid id PK
        string name
        string slug UK
        enum isolation_tier
        string region
        enum status
        jsonb plan_details
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    TENANT_CONFIG {
        uuid id PK
        uuid tenant_id FK
        int version
        jsonb config
        jsonb diff_from_previous
        string changed_by
        timestamp created_at
    }
    
    TENANT_DOMAIN {
        uuid id PK
        uuid tenant_id FK
        string domain UK
        enum status
        string acme_challenge
        timestamp verified_at
        timestamp cert_expires_at
        timestamp created_at
    }
    
    SCHEMA_EXTENSION {
        uuid id PK
        uuid tenant_id FK
        string entity_name
        string field_name
        string field_type
        jsonb validation_rules
        boolean is_required
        int ordinal
        timestamp created_at
    }
    
    FEATURE_FLAG {
        uuid id PK
        uuid tenant_id FK
        string key UK
        string name
        enum type
        jsonb targeting_rules
        int rollout_percentage
        boolean enabled
        timestamp created_at
        timestamp updated_at
    }
    
    USAGE_AGGREGATE {
        uuid id PK
        uuid tenant_id FK
        date period_start
        date period_end
        bigint api_calls
        bigint storage_bytes
        int active_users
        bigint compute_seconds
        timestamp updated_at
    }
    
    BILLING_INVOICE {
        uuid id PK
        uuid tenant_id FK
        string invoice_number UK
        enum status
        decimal amount_usd
        jsonb line_items
        timestamp issued_at
        timestamp due_at
        timestamp paid_at
    }
    
    MIGRATION_JOB {
        uuid id PK
        uuid tenant_id FK
        enum source_tier
        enum target_tier
        enum status
        jsonb progress
        timestamp started_at
        timestamp completed_at
        string error_message
    }
    
    AUDIT_LOG {
        uuid id PK
        uuid tenant_id FK
        uuid actor_id
        string action
        string resource_type
        uuid resource_id
        jsonb old_value
        jsonb new_value
        string ip_address
        timestamp created_at
    }
```

### Database Selection & Justification

| Data Type | Store | Justification |
|-----------|-------|---------------|
| **Tenant metadata, config, domains, schema extensions, feature flags, migrations, audit logs** | **PostgreSQL (Aurora PostgreSQL)** | ACID for provisioning/migration state; JSONB for flexible config/extensions; row-level security for shared-DB tier; mature tooling for schema migrations |
| **Per-tenant application data (core + custom fields)** | **PostgreSQL (Aurora)** for Shared DB/Schema tiers; **Dedicated Aurora Cluster** per tenant for Dedicated DB tier | Relational integrity for business data; JSONB columns for schema extensions; RLS policies enforce isolation in shared tier |
| **Configuration cache (effective config, feature flags)** | **ElastiCache Redis Cluster** | Sub-millisecond reads for config/flags on every API call; pub/sub for invalidation; TTL for automatic expiry |
| **Usage events (high-volume ingestion)** | **Amazon MSK (Kafka)** → **S3 (Parquet)** → **Athena/Redshift** | Kafka buffers bursts; S3 provides durable, cheap storage; columnar format for analytical queries; separation of ingestion from query |
| **Aggregated usage (billing, dashboards)** | **DynamoDB** (tenant_id + period as PK) | Single-digit ms reads for billing dashboards; TTL for auto-expiry of old aggregates; on-demand scaling for month-end spikes |
| **Audit logs (immutable, high volume)** | **S3 (JSON Lines)** + **OpenSearch** | Cheap immutable storage; OpenSearch for search/alerting on audit events |
| **TLS certificates (custom domains)** | **ACM (AWS Certificate Manager)** + **Route 53** | Managed certificate lifecycle; automatic renewal; integrated with CloudFront/ALB |
| **Secrets (tenant API keys, encryption keys)** | **AWS Secrets Manager** + **KMS** | Automatic rotation; envelope encryption with per-tenant KMS keys |

### Schema Design Details

#### Tenants Table (Platform Catalog - Single Database)
```sql
CREATE TABLE tenants (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    slug VARCHAR(100) UNIQUE NOT NULL,
    isolation_tier VARCHAR(30) NOT NULL CHECK (isolation_tier IN ('shared_db', 'shared_schema', 'dedicated_db')),
    region VARCHAR(50) NOT NULL,
    status VARCHAR(30) NOT NULL DEFAULT 'provisioning' CHECK (status IN ('provisioning', 'active', 'suspended', 'deleting', 'deleted')),
    plan_details JSONB NOT NULL DEFAULT '{}',
    admin_email VARCHAR(255) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at TIMESTAMPTZ
);

CREATE INDEX idx_tenants_region_status ON tenants(region, status) WHERE deleted_at IS NULL;
CREATE INDEX idx_tenants_slug ON tenants(slug) WHERE deleted_at IS NULL;
```

#### Tenant Configurations (Versioned)
```sql
CREATE TABLE tenant_configs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    version INT NOT NULL,
    config JSONB NOT NULL,
    diff_from_previous JSONB,
    changed_by UUID NOT NULL, -- actor ID
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, version)
);

CREATE INDEX idx_tenant_configs_tenant_version ON tenant_configs(tenant_id, version DESC);
```

#### Schema Extensions (Per-Tenant Custom Fields)
```sql
CREATE TABLE schema_extensions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    entity_name VARCHAR(100) NOT NULL, -- e.g., 'orders', 'customers'
    field_name VARCHAR(100) NOT NULL,
    field_type VARCHAR(50) NOT NULL CHECK (field_type IN ('string', 'integer', 'decimal', 'boolean', 'datetime', 'json', 'uuid')),
    validation_rules JSONB DEFAULT '{}',
    is_required BOOLEAN NOT NULL DEFAULT false,
    ordinal INT NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, entity_name, field_name)
);

CREATE INDEX idx_schema_extensions_tenant_entity ON schema_extensions(tenant_id, entity_name);
```

#### Feature Flags
```sql
CREATE TABLE feature_flags (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    key VARCHAR(100) NOT NULL,
    name VARCHAR(255) NOT NULL,
    type VARCHAR(30) NOT NULL CHECK (type IN ('boolean', 'string', 'number', 'json')),
    targeting_rules JSONB DEFAULT '{}', -- e.g., {"user_segments": ["beta"], "percentage": 10}
    rollout_percentage INT NOT NULL DEFAULT 0 CHECK (rollout_percentage BETWEEN 0 AND 100),
    enabled BOOLEAN NOT NULL DEFAULT false,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, key)
);
```

#### Migration Jobs
```sql
CREATE TABLE migration_jobs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    source_tier VARCHAR(30) NOT NULL,
    target_tier VARCHAR(30) NOT NULL,
    status VARCHAR(30) NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'validating', 'syncing', 'cutover', 'verifying', 'completed', 'failed', 'rolled_back')),
    progress JSONB DEFAULT '{}', -- {"phase": "sync", "tables_synced": 5, "total_tables": 12, "rows_copied": 100000}
    started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    error_message TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Indexing Strategy
| Table | Index | Purpose |
|-------|-------|---------|
| `tenants` | `(region, status)` | Platform admin: list tenants by region |
| `tenants` | `(slug)` | Custom domain routing: resolve tenant from subdomain |
| `tenant_configs` | `(tenant_id, version DESC)` | Get latest config version; list history |
| `schema_extensions` | `(tenant_id, entity_name)` | Application: fetch all extensions for entity |
| `feature_flags` | `(tenant_id, key)` | Runtime flag evaluation |
| `migration_jobs` | `(tenant_id, status)` | Track active migrations per tenant |
| `audit_logs` | `(tenant_id, created_at DESC)` | Tenant admin: audit trail |
| `audit_logs` | `(actor_id, created_at DESC)` | Platform admin: user activity |

### Partitioning / Sharding Strategy

#### Platform Catalog (Single Aurora Cluster)
- **Not sharded** — 10,000 rows is tiny; single writer with read replicas sufficient
- Read replicas in each region for low-latency admin API

#### Tenant Application Data (Per Isolation Tier)

| Tier | Strategy | Details |
|------|----------|---------|
| **Shared DB (RLS)** | Single Aurora cluster per region; **Row-Level Security** on `tenant_id` | All tenants share tables; `tenant_id` column on every table; RLS policies enforce `current_setting('app.current_tenant') = tenant_id`; connection pool sets session variable per request |
| **Shared Schema** | Single Aurora cluster per region; **Separate schema per tenant** (`tenant_<id>`) | `search_path` set per connection; schema-level privileges; easier backup/restore per tenant; DDL changes applied via migration runner across schemas |
| **Dedicated DB** | **Separate Aurora cluster per tenant** (or Serverless v2) | Complete isolation; independent scaling; own backup/retention; higher cost; provisioned on-demand |

#### Usage Events (Kafka → S3)
- **Kafka Topics**: Partitioned by `tenant_id` (consistent hashing) → 100 partitions for 10K tenants
- **S3 Layout**: `s3://usage-events/region=us-east-1/year=2024/month=01/day=15/tenant_id=tnnt_abc123/part-00000.parquet`
- **Partitioning**: Hive-style partitioning by region/date/tenant for Athena/Redshift Spectrum queries

#### Aggregated Usage (DynamoDB)
- **Table**: `tenant_usage_aggregates`
- **PK**: `tenant_id` (String), **SK**: `period#2024-01` (String)
- **TTL**: 14 months (keep current + previous year for YoY comparison)
- **GSI**: `region-period-index` (region + period) for platform-wide reporting

### Data Lifecycle
| Data | Retention | Archival | Deletion |
|------|-----------|----------|----------|
| Tenant metadata | Permanent (until tenant deletion) | — | Soft delete 30 days, then hard delete |
| Config versions | 100 versions or 2 years | S3 (JSON) | Auto-cleanup job |
| Schema extensions | Permanent | — | Deleted with tenant |
| Feature flags | Permanent | — | Deleted with tenant |
| Usage events (raw) | 13 months | Glacier Deep Archive | Lifecycle policy |
| Usage aggregates | 25 months | — | TTL in DynamoDB |
| Audit logs | 7 years (compliance) | Glacier | Legal hold support |
| Migration job logs | 90 days | S3 | Auto-cleanup |
| TLS certificates | Managed by ACM | — | Auto-renewal |

---

## 6. High-Level Architecture

### Architecture Diagram (Generic)

```mermaid
graph TB
    subgraph Client["Clients"]
        WebApp[Web Application]
        MobileApp[Mobile App]
        TenantAdmin[Tenant Admin Portal]
        PlatformAdmin[Platform Admin Portal]
        ThirdParty[Third-Party Integrations]
    end

    subgraph Edge["Edge Layer"]
        DNS[DNS / Route 53]
        CDN[CDN / CloudFront]
        WAF[WAF / Rate Limiter]
        ALB[Load Balancer / ALB]
    end

    subgraph Gateway["API Gateway Layer"]
        APIGW[API Gateway]
        AuthZ[AuthZ / Tenant Resolution]
        RateLimit[Per-Tenant Rate Limiter]
    end

    subgraph ControlPlane["Control Plane Services"]
        Provisioning[Tenant Provisioning Service]
        ConfigSvc[Configuration Service]
        DomainSvc[Custom Domain Service]
        MigrationSvc[Migration Orchestrator]
        BillingSvc[Billing & Usage Service]
        AdminSvc[Platform Admin Service]
    end

    subgraph DataPlane["Data Plane (Per Region)"]
        subgraph SharedDB["Shared DB Tier (RLS)"]
            AuroraShared[(Aurora PostgreSQL<br/>Shared Cluster)]
        end
        
        subgraph SharedSchema["Shared Schema Tier"]
            AuroraSchema[(Aurora PostgreSQL<br/>Multi-Schema Cluster)]
        end
        
        subgraph DedicatedDB["Dedicated DB Tier"]
            AuroraDedicated1[(Aurora Cluster<br/>Tenant A)]
            AuroraDedicated2[(Aurora Cluster<br/>Tenant B)]
            AuroraDedicatedN[(Aurora Cluster<br/>Tenant N...)]
        end
        
        ConfigCache[(Redis Cluster<br/>Config + Flags Cache)]
        DomainCache[(Redis<br/>Domain → Tenant Mapping)]
    end

    subgraph Async["Async / Event Layer"]
        Kafka[Kafka / MSK<br/>Usage Events]
        EventBridge[EventBridge<br/>Domain Events]
        S3Events[S3<br/>Raw Events Archive]
    end

    subgraph Analytics["Analytics & Billing"]
        Flink[Flink / Kinesis Data Analytics<br/>Stream Aggregation]
        DynamoDB[(DynamoDB<br/>Usage Aggregates)]
        Athena[Athena / Redshift<br/>Ad-hoc Queries]
        BillingEngine[Billing Engine<br/>Invoice Generation]
    end

    subgraph Observability["Observability"]
        CloudWatch[CloudWatch Metrics]
        XRay[X-Ray Tracing]
        OpenSearch[OpenSearch<br/>Audit Logs]
        AlertManager[AlertManager / PagerDuty]
    end

    subgraph Security["Security & Secrets"]
        KMS[KMS<br/>Per-Tenant Keys]
        SecretsMgr[Secrets Manager]
        ACM[ACM<br/>TLS Certificates]
        Cognito[Cognito / OIDC<br/>Platform Auth]
    end

    %% Connections
    Client --> DNS
    DNS --> CDN
    CDN --> WAF
    WAF --> ALB
    ALB --> APIGW
    
    APIGW --> AuthZ
    AuthZ --> RateLimit
    RateLimit --> ControlPlane
    RateLimit --> DataPlane
    
    Provisioning --> AuroraShared
    Provisioning --> AuroraSchema
    Provisioning --> AuroraDedicated1
    Provisioning --> AuroraDedicated2
    Provisioning --> AuroraDedicatedN
    
    ConfigSvc --> ConfigCache
    ConfigSvc --> AuroraShared
    DomainSvc --> DomainCache
    DomainSvc --> ACM
    DomainSvc --> DNS
    
    MigrationSvc --> AuroraShared
    MigrationSvc --> AuroraSchema
    MigrationSvc --> AuroraDedicated1
    MigrationSvc --> Kafka
    
    BillingSvc --> Kafka
    BillingSvc --> DynamoDB
    BillingSvc --> BillingEngine
    
    Kafka --> Flink
    Flink --> DynamoDB
    Kafka --> S3Events
    S3Events --> Athena
    
    ControlPlane --> CloudWatch
    DataPlane --> CloudWatch
    ControlPlane --> XRay
    DataPlane --> XRay
    ControlPlane --> OpenSearch
    DataPlane --> OpenSearch
    
    ConfigSvc --> KMS
    Provisioning --> KMS
    MigrationSvc --> KMS
```

### Architecture Diagram (AWS-Specific)

```mermaid
graph TB
    subgraph Client["Clients"]
        WebApp[Web App]
        MobileApp[Mobile App]
        TenantAdmin[Tenant Admin Portal]
        PlatformAdmin[Platform Admin Portal]
    end

    subgraph Edge["Edge (Global)"]
        Route53[Route 53<br/>Latency-based Routing]
        CloudFront[CloudFront CDN<br/>WAF + Shield]
        ACM[ACM<br/>TLS Certificates]
    end

    subgraph Regional["Region: us-east-1 (Example)"]
        subgraph Network["Network"]
            ALB[Application Load Balancer<br/>Cross-Zone Enabled]
            VPCEndpoints[VPC Endpoints<br/>S3, DynamoDB, KMS, Secrets]
        end

        subgraph Gateway["API Gateway Layer"]
            APIGW[API Gateway<br/>REST + WebSocket]
            LambdaAuth[Lambda Authorizer<br/>JWT Validation + Tenant Resolution]
            RateLimit[Lambda@Edge / Redis<br/>Token Bucket Rate Limiter]
        end

        subgraph ControlPlane["Control Plane (ECS Fargate)"]
            ProvisioningSvc[Provisioning Service<br/>Step Functions Orchestration]
            ConfigSvc[Config Service<br/>Versioned Config + Flags]
            DomainSvc[Domain Service<br/>ACM + Route53 Automation]
            MigrationSvc[Migration Orchestrator<br/>Step Functions + DMS]
            BillingSvc[Billing Service<br/>Flink + DynamoDB]
            AdminSvc[Admin Service<br/>Read Replicas]
        end

        subgraph DataPlane["Data Plane"]
            subgraph SharedDB["Shared DB Tier (RLS)"]
                AuroraSharedWriter[(Aurora PostgreSQL<br/>Writer - Multi-AZ)]
                AuroraSharedReaders[(Aurora Read Replicas<br/>3 AZs)]
                PgBouncerShared[PgBouncer<br/>Transaction Pooling]
            end
            
            subgraph SharedSchema["Shared Schema Tier"]
                AuroraSchemaWriter[(Aurora PostgreSQL<br/>Writer - Multi-AZ)]
                AuroraSchemaReaders[(Aurora Read Replicas)]
                PgBouncerSchema[PgBouncer]
            end
            
            subgraph DedicatedDB["Dedicated DB Tier"]
                AuroraDedicatedA[(Aurora Serverless v2<br/>Tenant A - Multi-AZ)]
                AuroraDedicatedB[(Aurora Serverless v2<br/>Tenant B - Multi-AZ)]
                AuroraDedicatedN[(Aurora Serverless v2<br/>Tenant N...)]
            end
            
            ConfigCache[(ElastiCache Redis<br/>Cluster Mode - Config/Flags)]
            DomainCache[(ElastiCache Redis<br/>Domain → Tenant Mapping)]
        end

        subgraph Async["Async / Event Layer"]
            MSK[Amazon MSK<br/>Kafka - 100 Partitions]
            EventBridge[EventBridge<br/>Domain Event Bus]
            S3Events[S3<br/>Usage Events Archive (Parquet)]
            DLQ[SQS DLQ<br/>Poison Pills]
        end

        subgraph Analytics["Analytics & Billing"]
            KDA[Kinesis Data Analytics<br/>Flink - Stream Aggregation]
            DynamoDBAgg[(DynamoDB<br/>Usage Aggregates + TTL)]
            Athena[Athena / Redshift<br/>Ad-hoc Queries]
            BillingEngine[Billing Engine<br/>Lambda + Step Functions]
        end

        subgraph Security["Security & Secrets"]
            KMS[KMS<br/>Per-Tenant CMKs]
            SecretsMgr[Secrets Manager<br/>API Keys, DB Passwords]
            Cognito[Cognito User Pools<br/>Platform Auth + Federation]
        end

        subgraph Observability["Observability"]
            CW[CloudWatch<br/>Metrics + Logs]
            XRay[X-Ray<br/>Distributed Tracing]
            OpenSearch[OpenSearch<br/>Audit Logs]
            AlertMgr[AlertManager<br/>PagerDuty / Slack]
        end
    end

    subgraph DR["Disaster Recovery (us-west-2)"]
        AuroraGlobalDB[(Aurora Global DB<br/>Cross-Region Read Replica)]
        S3CRR[S3 Cross-Region Replication]
        DynamoDBGlobal[DynamoDB Global Tables]
        RedisGlobal[Redis Global Datastore]
    end

    %% Connections
    Client --> Route53
    Route53 --> CloudFront
    CloudFront --> ALB
    ALB --> APIGW
    APIGW --> LambdaAuth
    LambdaAuth --> RateLimit
    RateLimit --> ControlPlane
    RateLimit --> DataPlane
    
    ProvisioningSvc --> AuroraSharedWriter
    ProvisioningSvc --> AuroraSchemaWriter
    ProvisioningSvc --> AuroraDedicatedA
    ProvisioningSvc --> AuroraDedicatedB
    ProvisioningSvc --> KMS
    ProvisioningSvc --> SecretsMgr
    ProvisioningSvc --> EventBridge
    
    ConfigSvc --> ConfigCache
    ConfigSvc --> AuroraSharedWriter
    ConfigSvc --> EventBridge
    
    DomainSvc --> DomainCache
    DomainSvc --> ACM
    DomainSvc --> Route53
    DomainSvc --> CloudFront
    
    MigrationSvc --> AuroraSharedWriter
    MigrationSvc --> AuroraSchemaWriter
    MigrationSvc --> AuroraDedicatedA
    MigrationSvc --> MSK
    MigrationSvc --> DMS[AWS DMS<br/>CDC Replication]
    MigrationSvc --> EventBridge
    
    BillingSvc --> MSK
    BillingSvc --> KDA
    BillingSvc --> DynamoDBAgg
    BillingSvc --> BillingEngine
    
    MSK --> KDA
    KDA --> DynamoDBAgg
    MSK --> S3Events
    S3Events --> Athena
    MSK --> DLQ
    
    ControlPlane --> CW
    DataPlane --> CW
    ControlPlane --> XRay
    DataPlane --> XRay
    ControlPlane --> OpenSearch
    DataPlane --> OpenSearch
    CW --> AlertMgr
    OpenSearch --> AlertMgr
    
    ConfigSvc --> KMS
    ProvisioningSvc --> KMS
    MigrationSvc --> KMS
    BillingSvc --> KMS
    
    %% DR Connections
    AuroraSharedWriter -.->|Async Replication| AuroraGlobalDB
    AuroraSchemaWriter -.->|Async Replication| AuroraGlobalDB
    S3Events -.->|CRR| S3CRR
    DynamoDBAgg -.->|Global Tables| DynamoDBGlobal
    ConfigCache -.->|Global Datastore| RedisGlobal
```

### Component Responsibilities

| Component | Responsibility | Scaling Model |
|-----------|----------------|---------------|
| **API Gateway (APIGW)** | Request routing, auth validation, tenant resolution, rate limiting, request/response transformation | Horizontal (Lambda@Edge / API Gateway) |
| **AuthZ / Tenant Resolution** | Validate JWT, extract tenant_id, resolve custom domain → tenant, enforce data residency | Stateless, horizontal |
| **Per-Tenant Rate Limiter** | Token bucket per tenant (Redis-backed); configurable limits per plan | Redis Cluster horizontal |
| **Tenant Provisioning Service** | Orchestrate tenant creation: DB setup, schema init, config defaults, domain verification, KMS key creation | Async workflow (Step Functions); idempotent |
| **Configuration Service** | CRUD for tenant config versions; merge with defaults; publish invalidation events | Read-heavy; Redis cache with write-through |
| **Custom Domain Service** | Manage domain lifecycle: DNS verification, ACM certificate request/renewal, CloudFront association | Event-driven (EventBridge → Lambda) |
| **Migration Orchestrator** | Zero-downtime tier migration: validation, initial sync, CDC catch-up, cutover, verification | Step Functions + Lambda + DMS; one migration at a time per tenant |
| **Billing & Usage Service** | Ingest usage events (Kafka), aggregate (Flink), store aggregates (DynamoDB), generate invoices | Kafka consumers scale with partitions; Flink parallelism |
| **Platform Admin Service** | Tenant listing, health checks, migration monitoring, platform-wide analytics | Read replicas; cached aggregates |
| **Aurora Shared (RLS)** | Multi-tenant database with row-level security; connection pooling with tenant context | Writer + read replicas; RLS policies |
| **Aurora Shared Schema** | Multi-schema database; search_path per connection; schema-per-tenant DDL | Writer + read replicas; migration runner |
| **Aurora Dedicated** | Per-tenant Aurora cluster (Serverless v2 or provisioned); independent scaling | Per-tenant autoscaling |
| **Redis Config Cache** | Effective config + feature flags per tenant; pub/sub invalidation | Cluster mode; read replicas |
| **Redis Domain Cache** | Domain → tenant_id mapping for subdomain routing | Cluster mode; TTL 5 min |
| **Kafka (MSK)** | Usage event ingestion buffer; 100 partitions; 7-day retention | Partition scaling; tiered storage |
| **Flink / KDA** | Stream aggregation: tumbling windows (hourly/daily) per tenant | Parallelism = partition count |
| **DynamoDB Aggregates** | Low-latency usage lookup for billing dashboards | On-demand; TTL auto-expiry |
| **S3 Events Archive** | Immutable raw events for compliance, reprocessing, ML | Lifecycle: S3 → IA → Glacier → Deep Archive |
| **EventBridge** | Domain events: tenant.created, config.updated, migration.completed, domain.verified | Rule-based routing to Lambda/Step Functions |
| **KMS** | Per-tenant encryption keys (envelope encryption); key rotation | Regional; automatic rotation |
| **Secrets Manager** | Tenant API keys, database passwords, third-party credentials | Automatic rotation (30 days) |
| **ACM** | TLS certificates for custom domains; auto-renewal | Managed |
| **Cognito / OIDC** | Platform auth for admins; tenant IdP federation | Managed |

### Communication Patterns

| Interaction | Pattern | Protocol | Reason |
|-------------|---------|----------|--------|
| Client → API Gateway | Synchronous | HTTPS/REST, gRPC | Low latency, request-response |
| API Gateway → Control Plane | Synchronous | gRPC (internal) | Strong contracts, streaming for migrations |
| API Gateway → Data Plane | Synchronous | PostgreSQL protocol (pgBouncer) | Connection pooling, RLS context |
| Control Plane → Data Plane | Async (provisioning) | Step Functions + Lambda | Long-running, durable, retryable |
| Usage Ingestion → Kafka | Async (fire-and-forget) | Kafka Producer API | High throughput, backpressure handling |
| Kafka → Flink → DynamoDB | Async (stream processing) | Flink Kafka Connector | Exactly-once, windowed aggregation |
| Config Service → Redis | Sync (write-through) + Async (invalidation) | Redis Pub/Sub | Cache consistency |
| Domain Service → ACM/Route53 | Async | AWS SDK | External API, eventual consistency |
| Migration Orchestrator → DMS | Async | AWS DMS API | CDC, long-running tasks |
| Services → Observability | Async (batched) | OTLP / CloudWatch EMF | Non-blocking, high volume |

### Request / Data Flow: Key Workflows

#### 1. Tenant Provisioning (Shared DB Tier)
```
1. Platform Admin → POST /tenants {tier: "shared_db", region: "us-east-1"}
2. API Gateway → Provisioning Service (async, returns 202 + job_id)
3. Provisioning Service (Step Functions):
   a. Validate slug uniqueness, region capacity
   b. Create tenant row in platform catalog (status=provisioning)
   c. Create KMS key for tenant (alias: tenant/{tenant_id})
   d. Create database user/role in shared Aurora cluster
   e. Run schema migration (Flyway) in tenant context (RLS policies)
   f. Seed default config (version 1) in tenant_configs
   g. Create default feature flags
   h. If custom domains: trigger Domain Service for each
   i. Update tenant status=active
   j. Emit tenant.created event (EventBridge)
4. Domain Service: Request ACM cert, create Route53 CNAME, verify DNS
5. Completion: Webhook/notification to admin
```

#### 2. API Request Flow (Tenant Application)
```
1. Client → HTTPS request to custom domain (app.tenant.com)
2. CloudFront → WAF (rate limit, IP reputation) → ALB
3. ALB → API Gateway (Lambda authorizer or private integration)
4. API Gateway:
   a. Extract tenant_id from: JWT claim, subdomain, or header
   b. Validate tenant exists, active, in correct region
   c. Check per-tenant rate limit (Redis token bucket)
   d. Set request context: tenant_id, region, isolation_tier
5. Route to tenant's application service (ECS/Fargate/Lambda)
6. Application service:
   a. Acquire DB connection from pool (pgBouncer)
   b. SET LOCAL app.current_tenant = 'tenant_id' (RLS)
   c. Execute query (RLS policies enforce isolation)
   d. Release connection
7. Response → API Gateway → Client
```

#### 3. Configuration Read (Hot Path)
```
1. Application service needs effective config for tenant
2. Check Redis: `config:{tenant_id}:effective` (TTL 5 min)
3. If hit: return cached config (sub-ms)
4. If miss:
   a. Query tenant_configs for latest version
   b. Merge with platform defaults
   c. Evaluate feature flags (targeting rules)
   d. Store in Redis with TTL
   e. Return config
5. On config update: Config Service publishes `config.invalidated` to Redis channel
   → All app instances evict cached config for that tenant
```

#### 4. Usage Metering & Billing
```
1. Application service emits usage events to Kafka (batched, async)
   Topic: usage.events, Key: tenant_id, Partition: hash(tenant_id) % 100
2. Flink job (tumbling 1-hour windows):
   a. Consume from Kafka
   b. Aggregate per tenant: api_calls, storage_bytes, active_users, compute_seconds
   c. Write aggregates to DynamoDB (tenant_id, period#YYYY-MM)
   d. Also write raw events to S3 (Parquet, partitioned by region/date/tenant)
3. Monthly billing job (EventBridge schedule):
   a. Read aggregates from DynamoDB for billing period
   b. Apply pricing rules (tier-based + usage-based)
   c. Generate invoice PDF + JSON
   d. Store in billing_invoices table + S3
   e. Emit invoice.generated event → payment webhook
4. Payment webhook (Stripe/etc): Update invoice status, handle failures
```

#### 5. Tier Migration (Shared DB → Dedicated DB)
```
1. Tenant Admin → POST /tenants/{id}/migrate {target_tier: "dedicated_db"}
2. Migration Service (Step Functions):
   a. Validate: tenant active, no ongoing migration, target region capacity
   b. Create migration_job record (status=validating)
   c. Provision target Aurora cluster (Serverless v2, same region)
   d. Create KMS key for new cluster
   e. Initial bulk copy: pg_dump/pg_restore or AWS DMS full load
   f. Start CDC (DMS ongoing replication) from source to target
   g. Wait for CDC lag < 1 second (monitor replication lag)
   h. status=cutover: Brief read-only window (30s max)
      - Flush writes, wait for CDC to catch up
      - Update tenant.isolation_tier, tenant.db_endpoint
      - Update Domain Service routing
      - Update connection pools
   i. status=verifying: Run data integrity checks (row counts, checksums)
   j. status=completed: Decommission old resources (after 24h grace period)
   k. Emit migration.completed event
3. Rollback on failure: Reverse DNS, revert tenant record, keep target for retry
```

### Technology Choices Justification

| Choice | Alternatives Considered | Rationale |
|--------|------------------------|-----------|
| **Aurora PostgreSQL** | RDS PostgreSQL, CockroachDB, Spanner | Aurora: auto-scaling storage, read replicas, Serverless v2, RLS support, PostgreSQL compatibility, mature ecosystem |
| **Row-Level Security (Shared DB)** | Separate schemas, separate databases, application-level filtering | RLS: single schema to manage, connection pooling efficient, PostgreSQL-native, minimal app changes |
| **Separate Schema (Shared Schema)** | RLS, separate databases | Schema-per-tenant: easier backup/restore per tenant, DDL isolation, clearer boundaries, pg_dump per tenant |
| **Dedicated Aurora per Tenant** | RDS, DynamoDB, CockroachDB | Aurora Serverless v2: instant scaling, pay-per-use, PostgreSQL compatibility, same tooling |
| **Redis (ElastiCache) for Config** | In-memory (local), DynamoDB, etcd | Redis: sub-ms latency, pub/sub invalidation, TTL, cluster mode, managed |
| **Kafka (MSK) for Usage** | Kinesis, SQS, EventBridge | Kafka: high throughput, replay, exactly-once, partitioning by tenant, ecosystem (Flink, Schema Registry) |
| **Flink / KDA for Aggregation** | Lambda + DynamoDB Streams, Spark Streaming | Flink: exactly-once, event-time windows, stateful, low latency, managed (KDA) |
| **DynamoDB for Aggregates** | Aurora, Redis, Timestream | DynamoDB: single-digit ms, on-demand scaling, TTL, cheap for sparse time-series |
| **S3 + Athena for Raw Events** | Redshift, ClickHouse, BigQuery | S3: cheapest durable storage, Athena: serverless SQL, Parquet columnar, partition pruning |
| **Step Functions for Orchestration** | Airflow, Temporal, custom state machine | Step Functions: managed, visual, integrates with AWS, long-running (1 year max), error handling |
| **EventBridge for Domain Events** | SNS, Kafka, direct Lambda | EventBridge: schema registry, rules, replay, DLQ, integrates with 90+ AWS services |
| **ACM + CloudFront for Custom Domains** | Let's Encrypt + custom cert manager, Cloudflare | ACM: managed renewal, free, integrates with CloudFront/ALB, wildcard certs |
| **KMS per-tenant keys** | Single KMS key, customer-managed keys (CMK) | Per-tenant CMK: cryptographic isolation, audit trail per tenant, key rotation, compliance |

---

## 7. Deep Dives & Critical Workflows

### Core Workflow: Tenant Provisioning (End-to-End)

```mermaid
sequenceDiagram
    participant Admin as Platform Admin
    participant APIGW as API Gateway
    participant Prov as Provisioning Service (Step Functions)
    participant Catalog as Platform Catalog (Aurora)
    participant KMS as KMS
    participant DB as Tenant DB (Aurora)
    participant Config as Config Service
    participant Domain as Domain Service
    participant EventBus as EventBridge
    participant Cache as Redis Cache

    Admin->>APIGW: POST /tenants {tier, region, ...}
    APIGW->>Prov: StartExecution (async)
    APIGW-->>Admin: 202 {job_id, tenant_id}
    
    Prov->>Catalog: INSERT tenant (status=provisioning)
    Prov->>KMS: CreateKey (alias=tenant/{id})
    Prov->>DB: Provision tenant resources
    alt Shared DB (RLS)
        Prov->>DB: CREATE ROLE tenant_{id}; GRANT...
        Prov->>DB: ALTER TABLE ... ENABLE ROW LEVEL SECURITY
        Prov->>DB: CREATE POLICY ... USING (tenant_id = current_setting('app.current_tenant'))
    else Shared Schema
        Prov->>DB: CREATE SCHEMA tenant_{id}
        Prov->>DB: GRANT USAGE ON SCHEMA tenant_{id} TO tenant_{id}
        Prov->>DB: Run migrations in tenant_{id} schema
    else Dedicated DB
        Prov->>DB: Create Aurora Cluster (Serverless v2)
        Prov->>DB: Wait for available
        Prov->>DB: Run migrations
    end
    
    Prov->>Catalog: INSERT tenant_configs v1 (defaults)
    Prov->>Config: Invalidate cache for tenant
    Prov->>Catalog: UPDATE tenant SET status=active
    Prov->>EventBus: PutEvent tenant.created
    
    par Custom Domains
        Domain->>ACM: RequestCertificate
        Domain->>Route53: Create CNAME
        Domain->>Cache: SET domain:{domain} -> tenant_id (TTL 5m)
    end
    
    Prov-->>Admin: Job complete (webhook/poll)
```

**Key Design Decisions:**
- **Async provisioning**: Returns 202 immediately; actual work in Step Functions (durable, retryable, observable)
- **Idempotent steps**: Each step checks current state before acting; safe to retry
- **RLS policies created at provisioning time**: Not runtime — avoids DDL on hot path
- **KMS key per tenant**: Created before DB; used to encrypt DB storage (Aurora encryption at rest)
- **Domain verification async**: DNS propagation can take minutes; non-blocking

### Concurrency Handling

| Scenario | Mechanism |
|----------|-----------|
| **Concurrent config updates** | Optimistic locking on `tenant_configs.version`; `WHERE version = expected` |
| **Concurrent migrations** | `migration_jobs` status check; only one active migration per tenant (DB constraint) |
| **Concurrent domain verification** | Domain Service uses distributed lock (Redis SETNX) per domain |
| **Database connections** | pgBouncer per application service; pool mode transaction; max 100 connections per pool |
| **RLS context setting** | `SET LOCAL app.current_tenant = '...'` per transaction; connection pool resets on release |
| **Schema extensions DDL** | Migration runner acquires advisory lock per tenant; runs sequentially |

### Consistency Model

| Operation | Consistency | Rationale |
|-----------|-------------|-----------|
| **Tenant provisioning** | Eventual (async) | 202 Accepted; status pollable; no synchronous dependency |
| **Config read (application)** | Eventual (cached) | 5-min TTL; invalidation on write; stale config acceptable for UI |
| **Config write (admin)** | Strong (linearizable) | PostgreSQL transaction; cache invalidation synchronous |
| **Feature flag evaluation** | Eventual (cached) | 1-min TTL; rollout changes propagate within TTL |
| **Usage aggregation** | Eventual (hourly windows) | Flink tumbling windows; billing uses closed windows only |
| **Migration cutover** | Strong (serializable) | Read-only window; CDC catch-up verified; atomic DNS switch |
| **Billing invoice generation** | Strong (per invoice) | Single transaction: compute → store → emit event |
| **Custom domain TLS** | Eventual (ACM managed) | Certificate issuance async; CloudFront deployment ~5 min |

### Caching Strategy

| Cache | Key Pattern | TTL | Invalidation | Size Estimate |
|-------|-------------|-----|--------------|---------------|
| **Effective Config** | `config:{tenant_id}:effective` | 5 min | Pub/Sub on config write | 10K × 5 KB = 50 MB |
| **Feature Flags** | `flags:{tenant_id}:all` | 1 min | Pub/Sub on flag write | 10K × 2 KB = 20 MB |
| **Domain → Tenant** | `domain:{fqdn}` | 5 min | TTL + explicit on domain change | 50K × 200 B = 10 MB |
| **Tenant Metadata** | `tenant:{tenant_id}:meta` | 10 min | TTL + explicit on tenant update | 10K × 1 KB = 10 MB |
| **Rate Limit Counters** | `ratelimit:{tenant_id}:{window}` | Window size (1 min) | Automatic expiry | 10K × 100 B = 1 MB |

**Cache Invalidation Flow:**
```
Config Service (write) 
  → PostgreSQL commit 
  → Redis PUBLISH config.invalidated {tenant_id} 
  → All app instances SUBSCRIBE → DEL config:{tenant_id}:effective
  → Next read: cache miss → rebuild from DB → SET with TTL
```

**Hot Key Protection:**
- Config cache: Single key per tenant; max 10K keys — no hot key issue
- Rate limit: Token bucket in Redis with Lua script (atomic); per-tenant isolation
- Domain cache: 50K domains; uniform access; no single hot domain expected

### Asynchronous Processing

#### Usage Event Ingestion Pipeline
```
Application → Kafka Producer (batched, async)
    → Kafka Topic: usage.events (100 partitions, key=tenant_id)
    → Flink Job (KDA): 
        * Tumbling window: 1 hour
        * KeyBy: tenant_id
        * Aggregate: count, sum, approx_distinct(users)
        * Sink: DynamoDB (tenant_id, period#YYYY-MM-DD-HH)
        * Side output: S3 (Parquet, partitioned by region/date/tenant)
    → Dead Letter Queue: Kafka topic usage.events.dlq (retention 7 days)
    → Monitoring: Consumer lag alert (CloudWatch); DLQ size alert
```

**Delivery Guarantee:** At-least-once (Kafka → Flink checkpointing → DynamoDB idempotent writes)
**Ordering:** Per-tenant ordering guaranteed (partition by tenant_id)
**Backpressure:** Kafka retention 7 days; Flink scales parallelism; DLQ for poison pills

#### Domain Event Processing (EventBridge)
```
Event Sources: Provisioning, Config, Migration, Domain, Billing
    → EventBridge (default bus)
    → Rules:
        * tenant.created → Lambda: initialize monitoring, alerting
        * config.updated → Lambda: invalidate Redis cache
        * migration.completed → Lambda: update routing, decommission old
        * domain.verified → Lambda: attach cert to CloudFront
        * invoice.generated → Lambda: send email, trigger payment
    → Targets: Lambda, Step Functions, SQS (for retry/DLQ)
    → DLQ: SQS queue per rule (maxReceiveCount=3)
```

### Failure Scenarios & Recovery

| Failure | Detection | Recovery | RTO | RPO |
|---------|-----------|----------|-----|-----|
| **Aurora Shared Writer failure** | CloudWatch alarm (DatabaseConnections, CPU) | Aurora auto-failover to replica (30-60s) | < 60s | 0 (sync replication) |
| **Aurora Shared Read Replica failure** | Health check failure | Remove from pgBouncer pool; replace replica | < 30s | 0 |
| **Dedicated Aurora Cluster failure** | CloudWatch + tenant health check | Restore from snapshot (point-in-time) | < 4h | < 15 min |
| **Redis Cluster failure** | ElastiCache events + client errors | Failover to replica; cache rebuild on miss | < 30s | N/A (cache) |
| **Kafka Broker failure** | MSK monitoring | ISR reassignment; producer retries | < 30s | 0 (acks=all) |
| **Flink Job failure** | KDA metrics + checkpoint failures | Auto-restart from last checkpoint | < 5 min | < 1 hour (window) |
| **Region-wide outage** | Route53 health checks + CloudWatch | Failover to standby region (Route53 weighted) | < 4h | < 15 min (cross-region replica) |
| **Migration cutover failure** | Verification step fails | Automatic rollback: revert DNS, tenant record, keep target | < 5 min | 0 (source unchanged) |
| **Config Service unavailable** | Health check / circuit breaker | Serve stale config from Redis (TTL extended to 1h) | N/A | N/A |
| **Custom domain cert expiry** | ACM expiration events (45/30/7 days) | ACM auto-renewal; CloudFront redeploy | N/A | N/A |

### Bottleneck Analysis

| Bottleneck | Cause | Mitigation |
|------------|-------|------------|
| **Shared DB Writer (RLS tier)** | All small tenants share one writer; 9K tenants × 10 RPS = 90K writes | 1. Read replicas for reads<br>2. Connection pooling (pgBouncer)<br>3. Batch writes where possible<br>4. Monitor: promote heavy tenants to Shared Schema |
| **Config Cache Miss Storm** | Cache expiry / invalidation causes thundering herd | 1. Staggered TTL (random ±10%)<br>2. Request coalescing (single flight per key)<br>3. Background refresh before expiry |
| **Migration CDC Lag** | Large tenant (100GB+) initial sync takes hours | 1. Parallel DMS tasks per table<br>2. Pre-warm target with snapshot restore<br>3. Cutover only when lag < 1s |
| **Kafka Partition Hotspot** | One massive tenant dominates partition | 1. Sub-partition by (tenant_id, event_type)<br>2. Dedicated partition for top 10 tenants |
| **DynamoDB Hot Partition** | Month-end billing reads all tenants | 1. GSI on region+period for parallel scan<br>2. Pre-aggregate to S3 for bulk reads<br>3. On-demand capacity |
| **Custom Domain Verification** | DNS propagation delay (up to 48h) | 1. Async verification with polling<br>2. Pre-validate DNS before provisioning<br>3. Wildcard cert for platform subdomains |

---

## 8. Scalability, Reliability & Performance

### Horizontal Scaling

| Layer | Scaling Mechanism | Trigger |
|-------|-------------------|---------|
| **API Gateway** | API Gateway (managed) / Lambda@Edge | Automatic |
| **Application Services** | ECS Fargate / Lambda (per tenant tier) | CPU > 70%, RPS > threshold |
| **pgBouncer Pools** | Add pool instances behind NLB | Connection wait time > 10ms |
| **Aurora Shared (RLS/Schema)** | Read replicas (up to 15); Writer vertical (instance class) | Replica lag > 1s; Writer CPU > 70% |
| **Aurora Dedicated** | Serverless v2 (auto) / Provisioned read replicas | ACU utilization > 70% |
| **Redis (ElastiCache)** | Cluster mode: add shards; read replicas | Memory > 70%; CPU > 70% |
| **Kafka (MSK)** | Add partitions (rebalance); add brokers | Partition lag > 10K; Broker storage > 70% |
| **Flink (KDA)** | Increase parallelism (KPUs) | Processing latency > window size |
| **DynamoDB** | On-demand (automatic) / Provisioned + autoscaling | Throttled requests > 0 |

### Load Balancing
- **External**: Route 53 (latency-based) → CloudFront → ALB (cross-zone enabled)
- **Internal (Service-to-Service)**: AWS Cloud Map + ALB / NLB (gRPC)
- **Database**: pgBouncer (transaction pooling) → Aurora Writer/Readers
- **Algorithm**: ALB: least outstanding requests; pgBouncer: round-robin within pool

### Fault Tolerance
- **Multi-AZ**: All stateful services deployed across 3 AZs per region
- **Graceful Degradation**:
  - Config Service down → Serve stale config from Redis (extend TTL to 1 hour)
  - Kafka down → Buffer usage events in application memory (max 10K events) → flush on recovery
  - Billing Service down → Queue invoices in S3 → process on recovery
  - Domain Service down → Existing domains continue working (certs cached in CloudFront)
- **Circuit Breakers**: All external calls (ACM, Route53, Stripe, tenant IdPs) wrapped with circuit breaker (failure threshold 50%, timeout 30s, half-open probes)
- **Bulkheads**: Separate connection pools per tenant tier; separate Kafka consumer groups per tier

### Availability & Disaster Recovery

| Tier | RTO | RPO | Strategy |
|------|-----|-----|----------|
| **Platform Catalog (Aurora)** | < 30 min | 0 | Cross-region read replica (promotable); automated failover |
| **Shared DB Tenants** | < 1 hour | < 15 min | Cross-region Aurora Global Database; read replica promotion |
| **Dedicated DB Tenants** | < 4 hours | < 15 min | Cross-region snapshot copy (daily); point-in-time restore |
| **Usage Events (Kafka/S3)** | < 4 hours | 0 | MSK multi-AZ; S3 Cross-Region Replication (CRR) |
| **Aggregates (DynamoDB)** | < 30 min | 0 | DynamoDB Global Tables (active-active) |
| **Config/Flags (Redis)** | < 15 min | N/A | Redis Global Datastore (active-active); rebuild from PostgreSQL |
| **Custom Domains (ACM/Route53)** | < 5 min | 0 | ACM regional certs; Route53 health checks + failover |

**Backup Strategy:**
- Aurora: Continuous backups (PITR 35 days); snapshot daily + weekly + monthly (cross-region copy)
- DynamoDB: PITR 35 days; on-demand exports to S3
- S3: Versioning enabled; lifecycle to Glacier/Deep Archive
- Redis: No backup (rebuild from source); AOF enabled for durability

### Performance Optimization
- **Database**: 
  - Prepared statements + pgBouncer transaction pooling
  - Partial indexes for common filters (e.g., `WHERE status='active'`)
  - Partitioned tables for high-volume tenant tables (by month)
  - `pg_stat_statements` monitoring; auto_explain for slow queries
- **Caching**:
  - Config/Flags: Redis with pipelining for batch gets
  - Domain mapping: Redis with Lua script for atomic check-and-set
  - HTTP caching: CloudFront with `Cache-Control: private, max-age=60` for tenant APIs
- **Network**:
  - VPC Endpoints (Interface) for S3, DynamoDB, KMS, Secrets Manager
  - PrivateLink for tenant IdPs (SAML/OIDC)
  - gRPC with connection pooling for service-to-service
- **Compute**:
  - Lambda provisioned concurrency for hot paths (auth, rate limit)
  - Fargate Spot for batch jobs (migration, billing)
  - Graviton2/3 for ARM-compatible workloads (20-40% cost savings)

---

## 9. Security & Data Protection

### Authentication
- **Platform Admins**: AWS IAM Identity Center (SSO) + MFA; short-lived credentials
- **Tenant Admins**: OIDC/SAML federation via tenant's IdP (Okta, Azure AD, custom); platform Cognito as fallback
- **Tenant Users**: Tenant's IdP (OIDC/SAML) → JWT → API Gateway validation
- **Service-to-Service**: mTLS (SPIFFE/SPIRE) + JWT (service identity)
- **Usage Ingestion**: Per-tenant API keys (rotated monthly via Secrets Manager)

### Authorization
- **Platform Level**: RBAC (Admin, Operator, ReadOnly, BillingAdmin) via IAM policies
- **Tenant Level**: Tenant Admin manages users/roles within tenant; platform enforces tenant boundary
- **Data Access**: 
  - Shared DB: RLS policies enforce `tenant_id = current_setting('app.current_tenant')`
  - Shared Schema: Schema-level GRANTs; `search_path` restricted to tenant schema
  - Dedicated DB: Network isolation (separate VPC/security group); IAM auth
- **API Gateway**: Tenant resolution → inject `x-tenant-id` header; downstream services trust gateway

### Data Encryption
| Data State | Mechanism | Key Management |
|------------|-----------|----------------|
| **In Transit (External)** | TLS 1.3 (CloudFront, ALB, API Gateway) | ACM managed certs |
| **In Transit (Internal)** | mTLS (SPIFFE) / TLS 1.3 (ALB, RDS, ElastiCache, MSK) | Private CA / AWS managed |
| **At Rest (Aurora)** | AES-256 (Aurora encryption) | Per-tenant KMS key (CMK) |
| **At Rest (Redis)** | AES-256 (ElastiCache encryption) | AWS managed key |
| **At Rest (Kafka/MSK)** | AES-256 (MSK encryption) | AWS managed key |
| **At Rest (S3)** | SSE-S3 (default) / SSE-KMS (usage events) | Per-tenant KMS key for usage events |
| **At Rest (DynamoDB)** | AES-256 (DynamoDB encryption) | AWS managed key |
| **Secrets (API keys, passwords)** | Envelope encryption | Per-tenant KMS key + Secrets Manager |

### PII / Sensitive Data Handling
- **Data Minimization**: Platform stores only tenant metadata (name, email, domain); no end-user PII
- **Tenant Responsibility**: Tenant application data PII handled by tenant; platform provides encryption tools
- **Access Logging**: All admin data access logged to audit trail (OpenSearch)
- **Data Residency**: Enforced at provisioning; tenant data never replicated cross-region (except DR snapshots)
- **Right to Deletion**: Tenant deletion → 30-day soft delete → hard delete (purge all stores); audit log retained 7 years (legal)

### Abuse Prevention
- **Rate Limiting**: Per-tenant token bucket (configurable per plan); burst allowance; 429 with `Retry-After`
- **WAF Rules**: AWS Managed Rules (OWASP Top 10); IP reputation; geo-blocking per tenant config
- **DDoS Protection**: AWS Shield Standard (included); Shield Advanced for enterprise tenants
- **Tenant Isolation**: Noisy neighbor protection via per-tenant quotas (RPS, connections, storage)
- **Fraud Detection**: Unusual usage spikes → alert → automatic throttle (configurable)

### Audit Logging
- **Scope**: All platform admin actions, tenant admin actions, security events, data access
- **Format**: Structured JSON (CloudTrail-compatible) → OpenSearch
- **Retention**: 7 years (compliance); immutable (S3 Object Lock optional)
- **Key Fields**: `actor_id`, `actor_type`, `tenant_id`, `action`, `resource`, `old_value`, `new_value`, `ip`, `user_agent`, `request_id`, `timestamp`
- **Alerting**: Suspicious patterns (bulk delete, config mass change, off-hours admin access)

---

## 10. Observability & Operations

### Metrics

#### Platform-Level (CloudWatch / Prometheus)
| Metric | Dimensions | Alert Threshold |
|--------|------------|-----------------|
| `ProvisioningDuration` | tier, region | p99 > 5 min (shared), > 30 min (dedicated) |
| `ProvisioningSuccessRate` | tier, region | < 99% over 1 hour |
| `ActiveTenants` | tier, region, status | N/A (tracking) |
| `MigrationDuration` | source_tier, target_tier | p99 > 4 hours |
| `MigrationSuccessRate` | source_tier, target_tier | < 95% |
| `APILatency` | endpoint, tenant_tier | p99 > 200ms |
| `APIErrorRate` | endpoint, error_code | 5xx > 1%; 429 > 10% |
| `RateLimitRejections` | tenant_id, tier | Spike detection (3σ) |

#### Tenant-Level (Per-Tenant Dashboards)
| Metric | Source | Purpose |
|--------|--------|---------|
| `TenantAPILatency` | API Gateway / X-Ray | SLO monitoring |
| `TenantErrorRate` | Application logs | Health |
| `TenantUsageAPICalls` | DynamoDB aggregates | Billing / Quota |
| `TenantUsageStorage` | S3 inventory / DynamoDB | Billing / Quota |
| `TenantActiveUsers` | Application events | Product metrics |
| `TenantDBConnections` | pgBouncer / Aurora | Capacity planning |
| `TenantMigrationStatus` | Migration Service | Operations |

#### Infrastructure
| Component | Key Metrics |
|-----------|-------------|
| Aurora | CPU, Memory, FreeStorage, ReplicaLag, DatabaseConnections, ReadIOPS/WriteIOPS |
| Redis | CPU, Memory, Evictions, CacheHitRatio, CurrConnections, ReplicationLag |
| Kafka | UnderReplicatedPartitions, OfflinePartitionsCount, ConsumerLag, BytesIn/Out |
| Flink/KDA | CheckpointDuration, CheckpointSize, NumPendingCheckpoints, Latency |
| DynamoDB | ConsumedRead/WriteCapacity, ThrottledRequests, UserErrors, SystemErrors |
| Lambda | Duration, Errors, Throttles, IteratorAge (for stream processing) |

### Logging
- **Format**: Structured JSON (ECS format) with correlation IDs
- **Correlation ID**: `x-request-id` propagated through all services (W3C TraceContext)
- **Levels**: ERROR (alert), WARN (attention), INFO (key events), DEBUG (troubleshooting)
- **Destinations**: 
  - Application logs → CloudWatch Logs (30 days) → S3 (1 year)
  - Audit logs → OpenSearch (7 years)
  - Access logs (ALB, API Gateway, CloudFront) → S3 (Athena queryable)
- **Sampling**: DEBUG sampled 1% in production; ERROR/WARN/INFO 100%

### Distributed Tracing
- **Implementation**: AWS X-Ray + OpenTelemetry SDK (auto-instrumentation)
- **Coverage**: API Gateway → Application → Database (pgBouncer) → Redis → Kafka → Downstream
- **Sampling**: 10% baseline; 100% for errors; 100% for migration/cutover operations
- **Annotations**: `tenant_id`, `isolation_tier`, `region`, `user_id`, `feature_flags`
- **Use Cases**: Latency analysis, error root cause, migration verification, bottleneck identification

### Alerting

| Alert | Condition | Severity | Notification | Runbook |
|-------|-----------|----------|--------------|---------|
| `ProvisioningStuck` | Step Function execution > 30 min | Critical | PagerDuty | Check Step Functions console; resume/redrive |
| `MigrationFailed` | Migration job status = failed | Critical | PagerDuty | Verify source/target health; check DMS logs; manual rollback |
| `TenantDBHighLag` | Aurora replica lag > 60s | Warning | Slack | Check writer load; add read replica |
| `TenantRateLimitSpike` | 429 rate > 10% of tenant traffic | Warning | Slack | Check tenant usage; verify quota config |
| `ConfigCacheMissRate` | Miss rate > 20% for 5 min | Warning | Slack | Check Config Service health; Redis memory |
| `KafkaConsumerLag` | Lag > 100K messages for 10 min | Critical | PagerDuty | Scale Flink KPUs; check for poison pills |
| `DedicatedDBUnhealthy` | Tenant health check fails 3x | Critical | PagerDuty | Check Aurora status; restore from snapshot |
| `CustomDomainCertExpiring` | ACM cert expires in < 7 days | Warning | Email + Slack | Verify ACM renewal; check DNS validation |
| `BillingJobFailed` | Monthly invoice generation fails | Critical | PagerDuty | Check Flink/DynamoDB; rerun manually |
| `RegionDegraded` | Route53 health check fails | Critical | PagerDuty | Failover to standby region |

### Operational Recovery

| Incident | Diagnosis | Recovery Steps |
|----------|-----------|----------------|
| **Tenant reports data missing** | Check audit logs for DELETE; verify RLS policies; check migration status | 1. Verify tenant_id in query context<br>2. Check for recent migration<br>3. Restore from PITR if needed |
| **Config not updating** | Check Config Service logs; Redis pub/sub; cache TTL | 1. Force cache invalidation: `redis-cli PUBLISH config.invalidated '{tenant_id}'`<br>2. Restart Config Service if stuck |
| **Custom domain not working** | Check Domain Service logs; ACM status; Route53 records; CloudFront distribution | 1. Verify DNS propagation (`dig`)<br>2. Check ACM validation status<br>3. Re-trigger verification |
| **Migration stuck at CDC** | Check DMS task status; replication lag; target DB performance | 1. Pause writes to source (read-only)<br>2. Wait for CDC catch-up<br>3. Resume cutover |
| **Usage billing incorrect** | Compare Kafka → Flink → DynamoDB → Invoice line items | 1. Reprocess Flink window from Kafka<br>2. Verify aggregation logic<br>3. Regenerate invoice |
| **Region failover needed** | Route53 health checks failing; CloudWatch alarms | 1. Promote Aurora Global DB replica<br>2. Update Route53 to standby region<br>3. Verify tenant health in new region |

---

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| # | Decision | Rationale | Alternatives Considered |
|---|----------|-----------|------------------------|
| 1 | **Three isolation tiers (Shared DB RLS, Shared Schema, Dedicated DB)** | Matches tenant size distribution (90/9/1); cost-effective for small tenants; full isolation for large | Single tier (all dedicated: too expensive); Two tiers (shared + dedicated: misses middle) |
| 2 | **Row-Level Security for Shared DB tier** | Single schema to manage; connection pooling efficient; PostgreSQL-native; no app changes | Application-level filtering (error-prone); Separate schemas (DDL complexity); Separate DBs (cost) |
| 3 | **Separate Schema (not RLS) for Shared Schema tier** | Easier per-tenant backup/restore; DDL isolation; clearer security boundaries; pg_dump per tenant | RLS (same as tier 1); Separate databases (higher overhead) |
| 4 | **Aurora Serverless v2 for Dedicated DB tier** | Instant scaling; pay-per-use; same PostgreSQL engine; no capacity planning | Provisioned Aurora (idle cost); RDS (no auto-scaling); DynamoDB (no SQL/relational) |
| 5 | **Kafka (MSK) for usage ingestion** | High throughput; replay; exactly-once; partitioning by tenant; ecosystem (Flink, Schema Registry) | Kinesis (less tooling, no replay); SQS (no ordering, lower throughput); EventBridge (cost at scale) |
| 6 | **Flink (KDA) for stream aggregation** | Exactly-once; event-time windows; stateful; managed; low latency | Lambda + DynamoDB Streams (no windowing, at-least-once); Spark Streaming (batch, higher latency) |
| 7 | **DynamoDB for usage aggregates** | Single-digit ms reads; on-demand scaling; TTL; cheap for sparse time-series | Aurora (connection overhead, no TTL); Redis (no persistence, cost); Timestream (query limitations) |
| 8 | **Step Functions for orchestration** | Managed; visual; durable; integrates with AWS; long-running (1 year max); error handling built-in | Airflow (self-managed); Temporal (self-managed); Custom state machine (reinventing wheel) |
| 9 | **EventBridge for domain events** | Schema registry; rules; replay; DLQ; 90+ AWS integrations; no infrastructure | SNS (no schema, no replay); Kafka (overkill for control plane); Direct Lambda (tight coupling) |
| 10 | **Per-tenant KMS keys (CMK)** | Cryptographic isolation; audit trail per tenant; key rotation; compliance (GDPR, SOC2) | Single KMS key (no isolation); Customer-managed keys (tenant brings own - complex) |
| 11 | **Redis for config/flags cache** | Sub-ms latency; pub/sub invalidation; TTL; cluster mode; managed | In-memory local (stale, no invalidation); DynamoDB (ms latency, cost); etcd (self-managed) |
| 12 | **ACM + CloudFront for custom domains** | Managed renewal; free; wildcard certs; integrates with ALB/CloudFront; DDoS protection | Let's Encrypt + custom manager (operational burden); Cloudflare (additional vendor) |

### Alternatives Considered & Rejected

| Alternative | Why Rejected |
|-------------|--------------|
| **Single shared database with application-level tenant filtering** | High risk of data leakage; every query must remember `WHERE tenant_id = ?`; no defense in depth |
| **Separate database per tenant from day one** | Cost prohibitive for 9,000 small tenants (~$50-100/month each = $450K-900K/month) |
| **CockroachDB for multi-region active-active** | Complexity; cost; PostgreSQL compatibility gaps; overkill for 99.95% SLA |
| **DynamoDB for tenant application data** | No relational integrity; no joins; schema extensions difficult; migration from SQL hard |
| **Kinesis instead of Kafka** | No replay; 7-day retention max; no exactly-once; partitioning less flexible |
| **Lambda for all compute** | Cold starts for latency-sensitive paths; 15-min timeout limits migrations; VPC scaling limits |
| **Self-managed Kubernetes (EKS) for everything** | Operational overhead; control plane cost; overkill for mostly stateless services |
| **Single-region deployment** | Violates data residency (GDPR); no DR; higher latency for global tenants |
| **No cache for config (direct DB reads)** | 50K RPS × 2 config reads = 100K DB reads/sec; connection pool exhaustion; latency variance |
| **Synchronous config invalidation (HTTP call to each app instance)** | Fan-out latency; coupling; instance discovery complexity; not scalable |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation Path |
|------------|--------|-----------------|
| **Shared DB writer throughput** | Hard limit ~50K writes/sec on single writer | Promote heavy tenants to Shared Schema/Dedicated; read replicas for reads |
| **Migration duration for large tenants** | 100GB+ tenant takes 4-8 hours | Parallel DMS tasks; snapshot restore + CDC; schedule during low-traffic |
| **Custom domain DNS propagation** | Up to 48 hours for global propagation | Pre-validate; wildcard cert for platform subdomains; async verification |
| **Schema extension limit (50 fields/entity)** | Hard limit for customization | Increase to 100 with JSONB indexing; separate extension tables for heavy users |
| **Per-tenant KMS key limit** | 10K keys/region (soft limit; can request increase) | Use key aliases; monitor usage; request quota increase proactively |
| **Redis cluster mode key distribution** | Hash tags required for multi-key ops | Use hash tags `{tenant_id}` for all tenant-scoped keys |
| **Flink exactly-once with DynamoDB** | Requires idempotent writes (tenant_id + period as PK) | Design aggregates with composite PK; use `UpdateItem` with condition |

### Future Improvements

| Improvement | Description | Effort |
|-------------|-------------|--------|
| **Tenant-managed encryption keys (BYOK)** | Allow tenants to provide their own KMS keys (CloudHSM / external key store) | High |
| **Automated tier recommendation** | ML-based analysis of tenant usage → suggest optimal tier | Medium |
| **Cross-tenant analytics (anonymized)** | Platform-wide insights without exposing tenant data | Medium |
| **GitOps for tenant configuration** | Tenant config as code; PR-based changes with review | High |
| **Tenant-specific SLA monitoring** | Per-tenant SLO dashboards; automated credit calculation | Medium |
| **Advanced migration: blue/green with traffic shadowing** | Zero-downtime with production traffic validation | High |
| **Plugin marketplace** | Tenants install vetted plugins (webhooks, integrations, UI extensions) | High |
| **Cost attribution per tenant** | Detailed infrastructure cost breakdown per tenant (shared + dedicated) | Medium |

---

## Interview Summary

### Core Architectural Decisions (Top 5)
1. **Three-tier isolation model** — Shared DB (RLS) for 90% small tenants, Shared Schema for 9% medium, Dedicated Aurora for 1% large. Matches Pareto distribution; optimizes cost vs isolation.
2. **Row-Level Security for shared tier** — PostgreSQL-native, single schema, efficient connection pooling, defense-in-depth. Avoids application-level filtering bugs.
3. **Async provisioning & migration via Step Functions** — Durable, observable, retryable, handles 5-min to 8-hour operations uniformly. No custom orchestration code.
4. **Kafka → Flink → DynamoDB for usage metering** — Decouples high-volume ingestion from billing; exactly-once aggregates; replay for corrections; cheap raw storage in S3.
5. **Per-tenant KMS keys + envelope encryption** — Cryptographic isolation; audit trail per tenant; supports GDPR/SOC2; key rotation without data re-encryption.

### Biggest Technical Challenges
1. **Zero-downtime tier migration** — Solving CDC catch-up, atomic cutover, DNS switch, and rollback for 100GB+ tenants in < 30s read-only window.
2. **Noisy neighbor protection in shared tier** — RLS + connection pooling + per-tenant quotas + promotion path to dedicated tier.
3. **Config cache consistency at scale** — Sub-ms reads with 5-min TTL + pub/sub invalidation + request coalescing to prevent thundering herd.
4. **Data residency enforcement** — Regional deployment with zero cross-region data flow for tenant data; only metadata and DR snapshots cross regions.
5. **Custom domain TLS at scale** — ACM + CloudFront + Route53 automation for 50K+ domains; certificate renewal; DNS validation.

### Key Trade-offs
| Trade-off | Chosen | Sacrificed |
|-----------|--------|------------|
| **Isolation vs Cost** | Tiered model | Operational complexity (3 tiers to manage) |
| **Consistency vs Latency (Config)** | Eventual (5-min TTL) | Stale config for up to 5 min after update |
| **Migration Speed vs Safety** | CDC + verification + 30s cutover | Longer total migration time (hours) |
| **Shared vs Dedicated Infrastructure** | Shared for 99% of tenants | Writer bottleneck risk; requires promotion monitoring |
| **Managed Services vs Control** | Aurora, MSK, KDA, Step Functions, ACM | Vendor lock-in; less tuning control |

### Potential Follow-up Questions
1. **How would you handle a tenant that grows from small to large?** — Monitor usage metrics; automated promotion workflow: Shared DB → Shared Schema → Dedicated DB; migration orchestrated by Step Functions.
2. **What if a tenant's custom domain DNS doesn't propagate?** — Async verification with exponential backoff polling (max 48h); pre-validation at provisioning; wildcard cert fallback for `tenant.platform.com`.
3. **How do you prevent data leakage in Shared DB tier?** — RLS policies (database-enforced); connection pool sets `app.current_tenant` per transaction; pgBouncer resets on release; integration tests verify isolation.
4. **What happens during region failover for a dedicated DB tenant?** — Aurora Global Database promotes cross-region replica; Route53 fails over; RPO < 15 min (async replication); tenant experiences brief read-only window.
5. **How do you handle schema changes across 10K tenants?** — Migration runner applies DDL per schema (Shared Schema) or per tenant (Dedicated); Shared DB uses single migration with RLS; backward-compatible changes only; feature flags for rollout.
6. **How would you implement tenant-specific rate limits that burst?** — Token bucket in Redis with Lua script (atomic); per-tenant config defines rate + burst; API Gateway checks before routing; 429 with `Retry-After`.
7. **What's the blast radius of a shared DB writer failure?** — All 9K shared-tier tenants affected; mitigated by multi-AZ auto-failover (< 60s); read replicas serve reads during failover; dedicated/schema tiers unaffected.
8. **How do you debug a tenant's performance issue?** — X-Ray trace with `tenant_id` annotation; CloudWatch dashboards per tenant; pgBouncer stats; Aurora query insights; Flink job metrics for usage pipeline.

---

*Document Version: 1.0*  
*Generated: 2024*  
*Template: Generic_format.md v1.0*