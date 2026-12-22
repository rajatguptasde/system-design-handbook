# System Design: Serverless Function Execution Platform

## 1. Problem Understanding

### Problem Statement
Design a serverless function execution platform (like AWS Lambda, Google Cloud Functions, Azure Functions) that allows developers to run code without provisioning or managing servers. The platform automatically scales from zero to thousands of concurrent executions, charges only for actual compute time consumed, and provides built-in high availability and fault tolerance.

### Clarifying Questions
- **What languages/runtimes are supported?** Node.js, Python, Go, Java, .NET, Ruby, custom runtimes via container images
- **What triggers are supported?** HTTP/API Gateway, event sources (S3, DynamoDB, Kinesis, SQS, EventBridge), scheduled (cron), direct SDK invocation
- **What are the resource limits?** Memory: 128 MB - 10 GB, Timeout: 1 sec - 15 min, Ephemeral storage: 512 MB - 10 GB, Concurrent executions: account-level quota (default 1000, adjustable)
- **Is VPC support required?** Yes, functions can run in customer VPCs with ENI attachment
- **What about cold starts?** Must minimize cold start latency (< 100ms for warm, < 1s for cold)
- **Is provisioned concurrency needed?** Yes, for latency-sensitive workloads
- **What about observability?** Built-in logging, metrics, tracing (X-Ray equivalent)

### Scope & Assumptions
- **In Scope:** Function deployment, invocation (sync/async), auto-scaling, cold/warm start management, resource isolation, billing/metering, logging/monitoring, VPC networking, provisioned concurrency, dead letter queues, retries
- **Out of Scope:** Container orchestration (ECS/EKS), VM management, custom hardware (GPU/TPU), edge computing (Lambda@Edge), step functions orchestration
- **Assumptions:** Multi-tenant environment, stateless functions, event-driven and HTTP-triggered workloads, pay-per-use billing model

### Actors / User Roles
- **Developer:** Writes, deploys, tests, monitors functions
- **Platform Operator:** Manages infrastructure, capacity, quotas, security patches
- **Event Sources:** S3, DynamoDB, Kinesis, SQS, API Gateway, EventBridge, CloudWatch Events
- **Downstream Services:** Databases, APIs, queues, other functions

## 2. Requirements

### Functional Requirements (FR)
| ID | Requirement | Priority |
|----|-------------|----------|
| FR1 | Deploy function code (zip, container image, inline) | P0 |
| FR2 | Invoke function synchronously (HTTP/API) with response | P0 |
| FR3 | Invoke function asynchronously (event-driven) with retries | P0 |
| FR4 | Auto-scale from 0 to N concurrent executions | P0 |
| FR5 | Support multiple runtimes (Node.js, Python, Go, Java, .NET, custom) | P0 |
| FR6 | Configure memory, timeout, ephemeral storage, environment variables | P0 |
| FR7 | VPC networking support (ENI attachment, security groups) | P1 |
| FR8 | Provisioned concurrency for low-latency workloads | P1 |
| FR9 | Dead letter queue for failed async invocations | P1 |
| FR10 | Function versioning and aliases (blue/green deployments) | P1 |
| FR11 | Layer support for shared code/dependencies | P2 |
| FR12 | Invocation metrics, logs, distributed tracing | P0 |

### Non-Functional Requirements (NFR)
| Category | Requirement | Target |
|----------|-------------|--------|
| **Availability** | Platform uptime | 99.95% (multi-AZ) |
| **Latency** | Cold start (128MB, no VPC) | < 1 second (p99) |
| **Latency** | Warm start | < 100ms (p99) |
| **Latency** | Provisioned concurrency start | < 10ms (p99) |
| **Scalability** | Concurrent executions per account | 1,000 default, 100,000+ on request |
| **Scalability** | Scale-up rate | 500-3000 concurrent executions/minute |
| **Durability** | Async event durability | At-least-once delivery |
| **Isolation** | Tenant isolation | Strong (microVM/container) |
| **Security** | Encryption at rest (code, env vars) | AES-256 |
| **Security** | Encryption in transit | TLS 1.2+ |
| **Recovery** | RTO (platform) | < 5 minutes |
| **Recovery** | RPO (async events) | 0 (durable queue) |

### Out of Scope
- GPU/TPU acceleration
- Lambda@Edge / CloudFront Functions
- Step Functions state machine orchestration
- Custom runtime API (beyond container image support)
- Function URL (built-in HTTPS endpoint) - optional

## 3. Capacity Estimation

### User / Traffic Estimation
| Metric | Value | Derivation |
|--------|-------|------------|
| **Registered Functions** | 10M | 1M developers × 10 functions avg |
| **Daily Active Functions** | 1M | 10% of registered |
| **Peak Concurrent Executions** | 500K | 1M DAU × 0.5 concurrent avg |
| **Invocations/Day** | 10B | 1M active × 10K invocations/day |
| **Peak Invocations/Second** | 500K | 10B/day ÷ 86,400s × 4.3 (peak factor) |
| **Async Invocation %** | 70% | Event-driven dominant |
| **Sync Invocation %** | 30% | API Gateway, direct SDK |

### Read / Write Ratio
- **Control Plane (Write-heavy):** Deploy, update, delete functions - 10K writes/day
- **Data Plane (Read-heavy):** Invocation metadata lookup - 500K reads/sec peak
- **Logging/Metrics (Write-heavy):** 500K log writes/sec, 1M metric writes/sec

### Storage Estimation
| Component | Daily Growth | Total (1 year) |
|-----------|--------------|----------------|
| **Function Code (zip)** | 10M funcs × 50MB avg = 500 TB | 500 TB (deduped ~50 TB) |
| **Container Images** | 1M images × 500MB = 500 TB | 500 TB (layered, deduped ~100 TB) |
| **Invocation Logs** | 10B × 1KB = 10 TB/day | 3.6 PB/year (30-day retention = 300 TB) |
| **Metrics/Traces** | 10B × 500B = 5 TB/day | 1.8 PB/year (14-day retention = 70 TB) |
| **Config/Metadata** | 10M × 10KB = 100 GB | 100 GB |

### Bandwidth Estimation
- **Code Download (cold start):** 500K cold starts/day × 50MB = 25 PB/day (CDN cached)
- **Invocation Payload:** 500K req/s × 100KB avg = 50 GB/s ingress, 50 GB/s egress
- **Log/Metric Egress:** 500K × 1KB/s = 500 MB/s to CloudWatch

### Key Observations
1. **Cold start optimization critical** - 30% of invocations are cold starts at scale
2. **Code storage deduplication essential** - Layer sharing, container layer caching
3. **Async path dominates** - Queue-based (SQS/Kinesis) for 70% of traffic
4. **MicroVM pool management** - Pre-warmed pools per runtime reduce cold starts
5. **Multi-AZ deployment mandatory** - For 99.95% availability

## 4. API Design

### API Endpoints

#### Control Plane (Management)
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/functions` | Create function |
| `GET` | `/functions/{name}` | Get function config |
| `PUT` | `/functions/{name}` | Update function code/config |
| `DELETE` | `/functions/{name}` | Delete function |
| `GET` | `/functions` | List functions (paginated) |
| `POST` | `/functions/{name}/versions` | Publish version |
| `PUT` | `/functions/{name}/aliases/{alias}` | Create/update alias |
| `PUT` | `/functions/{name}/provisioned-concurrency` | Configure provisioned concurrency |
| `POST` | `/functions/{name}/layers` | Add layer |

#### Data Plane (Invocation)
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/functions/{name}/invocations` | Synchronous invoke |
| `POST` | `/functions/{name}/async-invoke` | Asynchronous invoke |
| `GET` | `/functions/{name}/invocations/{requestId}` | Get async invocation status |

#### Event Source Mapping
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/event-source-mappings` | Create mapping (SQS, Kinesis, DynamoDB) |
| `GET` | `/event-source-mappings/{uuid}` | Get mapping |
| `PUT` | `/event-source-mappings/{uuid}` | Update mapping |
| `DELETE` | `/event-source-mappings/{uuid}` | Delete mapping |

### Request / Response

#### Create Function
```json
POST /functions
{
  "FunctionName": "image-processor",
  "Runtime": "python3.11",
  "Role": "arn:aws:iam::123456789012:role/lambda-role",
  "Handler": "index.handler",
  "Code": {
    "S3Bucket": "my-bucket",
    "S3Key": "function.zip"
  },
  "Description": "Processes uploaded images",
  "Timeout": 30,
  "MemorySize": 512,
  "Environment": {
    "Variables": {
      "OUTPUT_BUCKET": "processed-images"
    }
  },
  "VpcConfig": {
    "SubnetIds": ["subnet-123", "subnet-456"],
    "SecurityGroupIds": ["sg-789"]
  },
  "Architectures": ["x86_64"],
  "EphemeralStorage": { "Size": 1024 }
}
```

#### Synchronous Invoke Response
```json
// Success (200)
{
  "StatusCode": 200,
  "ExecutedVersion": "$LATEST",
  "Payload": "{\"processed\": true, \"outputKey\": \"processed/img1.jpg\"}",
  "LogResult": "base64-encoded-last-4KB-of-logs"
}

// Error (200 with FunctionError)
{
  "StatusCode": 200,
  "FunctionError": "Unhandled",
  "Payload": "{\"errorMessage\": \"Out of memory\", \"errorType\": "Runtime.OutOfMemory"}"
}
```

#### Asynchronous Invoke Response
```json
// 202 Accepted
{
  "StatusCode": 202,
  "InvocationId": "abc-123-def-456"
}
```

### Authentication / Authorization
- **Control Plane:** IAM policies (lambda:CreateFunction, lambda:InvokeFunction, etc.)
- **Data Plane:** SigV4 signed requests, resource-based policies for cross-account invocation
- **Function-to-Service:** Execution role assumed by platform for AWS SDK calls

### Pagination / Filtering
- `ListFunctions`: `Marker`, `MaxItems` (default 50, max 10000)
- `ListVersionsByFunction`: `Marker`, `MaxItems`
- `ListEventSourceMappings`: `Marker`, `MaxItems`, `FunctionName` filter

### Idempotency
- **CreateFunction:** Client token (optional) for idempotent creation
- **PublishVersion:** Immutable - same code/config produces same version hash
- **Async Invoke:** Deduplication ID (optional) for exactly-once semantics

### Error Handling
| Error Code | HTTP Status | Description | Retryable |
|------------|-------------|-------------|-----------|
| `ResourceNotFoundException` | 404 | Function/alias not found | No |
| `InvalidParameterValueException` | 400 | Invalid config (memory, timeout) | No |
| `TooManyRequestsException` | 429 | Account/regional concurrency limit | Yes (backoff) |
| `ServiceException` | 500 | Internal platform error | Yes |
| `EC2AccessDeniedException` | 500 | VPC ENI attachment failed | No |
| `KMSAccessDeniedException` | 500 | Encryption key access denied | No |
| `SubnetIPAddressLimitReachedException` | 500 | VPC subnet exhausted | No |

## 5. Data Model & Database Design

### Core Entities

#### Function
| Field | Type | Description |
|-------|------|-------------|
| `FunctionArn` | String (PK) | `arn:partition:lambda:region:account:function:name:version` |
| `FunctionName` | String | User-defined name (unique per account/region) |
| `Runtime` | Enum | `nodejs18.x`, `python3.11`, `java17`, `go1.x`, `dotnet6`, `provided.al2`, `provided.al2023` |
| `Handler` | String | Entry point (e.g., `index.handler`) |
| `CodeSha256` | String | SHA256 of deployment package |
| `CodeSize` | Long | Size in bytes |
| `CodeLocation` | String | S3 URI or ECR image URI |
| `PackageType` | Enum | `Zip`, `Image` |
| `Architectures` | List<String> | `x86_64`, `arm64` |
| `Timeout` | Integer | Seconds (1-900) |
| `MemorySize` | Integer | MB (128-10240) |
| `EphemeralStorage` | Integer | MB (512-10240) |
| `Environment` | Map<String,String> | Encrypted env vars |
| `VpcConfig` | Object | SubnetIds, SecurityGroupIds, VpcId |
| `Role` | String | Execution role ARN |
| `State` | Enum | `Pending`, `Active`, `Inactive`, `Failed` |
| `LastModified` | Timestamp | ISO 8601 |
| `Version` | String | `$LATEST` or semantic version |
| `Layers` | List<LayerArn> | Attached layer ARNs |
| `TracingConfig` | Enum | `Active`, `PassThrough` |
| `RevisionId` | String | Optimistic locking for updates |

#### Function Version (Immutable)
| Field | Type | Description |
|-------|------|-------------|
| `FunctionArn` | String (PK) | Includes version number |
| `Version` | String | `1`, `2`, ... (never `$LATEST`) |
| All Function fields | | Copied from `$LATEST` at publish time |

#### Alias
| Field | Type | Description |
|-------|------|-------------|
| `AliasArn` | String (PK) | `arn:...:function:name:alias` |
| `FunctionName` | String | Target function |
| `Name` | String | Alias name (e.g., `prod`, `staging`) |
| `FunctionVersion` | String | Target version |
| `RoutingConfig` | Object | Weighted routing for blue/green |
| `RevisionId` | String | Optimistic locking |

#### Provisioned Concurrency Config
| Field | Type | Description |
|-------|------|-------------|
| `FunctionArn` | String (PK) | Function + version/alias |
| `ProvisionedConcurrency` | Integer | Number of pre-warmed instances |
| `Status` | Enum | `InProgress`, `Ready`, `Failed` |
| `LastModified` | Timestamp | |

#### Event Source Mapping
| Field | Type | Description |
|-------|------|-------------|
| `UUID` | String (PK) | Unique mapping ID |
| `FunctionArn` | String | Target function (with version/alias) |
| `EventSourceArn` | String | SQS queue, Kinesis stream, DynamoDB table |
| `BatchSize` | Integer | Records per invocation (1-10000) |
| `MaximumBatchingWindow` | Integer | Seconds (0-300) |
| `StartingPosition` | Enum | `TRIM_HORIZON`, `LATEST`, `AT_TIMESTAMP` |
| `State` | Enum | `Creating`, `Enabled`, `Disabled`, `Failed` |
| `LastModified` | Timestamp | |
| `DestinationConfig` | Object | On-failure: SQS DLQ, SNS topic |

#### Invocation Record (Async)
| Field | Type | Description |
|-------|------|-------------|
| `InvocationId` | String (PK) | UUID |
| `FunctionArn` | String | Target function |
| `Payload` | Blob | Event payload (compressed) |
| `Status` | Enum | `Pending`, `Processing`, `Success`, `Failed`, `Retrying` |
| `Attempt` | Integer | Retry attempt (0-based) |
| `CreatedAt` | Timestamp | |
| `StartedAt` | Timestamp | |
| `CompletedAt` | Timestamp | |
| `Error` | String | Error message if failed |
| `Result` | Blob | Response payload if sync |

### Database Selection
| Data Type | Store | Justification |
|-----------|-------|---------------|
| **Function Config/Metadata** | **DynamoDB** | Single-digit ms latency, strong consistency for config reads, auto-scaling, TTL for cleanup |
| **Function Code (Zip)** | **S3** | Large blobs, versioning, lifecycle policies, CDN integration |
| **Container Images** | **ECR** | Layer deduplication, vulnerability scanning, replication |
| **Invocation Records (Async)** | **DynamoDB** | High write throughput, TTL for auto-expiry, query by function/status |
| **Logs** | **CloudWatch Logs** | Structured logging, retention, Insights queries |
| **Metrics** | **CloudWatch Metrics** | High-cardinality dimensions, alarms, dashboards |
| **Traces** | **X-Ray** | Distributed tracing, service map, latency analysis |

### Schema Design (DynamoDB)

#### Functions Table
```
PK: FUNCTION#<AccountId>#<Region>#<FunctionName>
SK: VERSION#<Version> (e.g., VERSION#$LATEST, VERSION#1)
GSI1PK: ACCOUNT#<AccountId> (for ListFunctions)
GSI1SK: FUNCTION#<FunctionName>
GSI2PK: STATE#<State> (for cleanup jobs)
GSI2SK: LASTMODIFIED#<Timestamp>
Attributes: All function fields, TTL (for deleted functions)
```

#### Aliases Table
```
PK: FUNCTION#<AccountId>#<Region>#<FunctionName>
SK: ALIAS#<AliasName>
Attributes: FunctionVersion, RoutingConfig, RevisionId
```

#### Event Source Mappings Table
```
PK: MAPPING#<UUID>
SK: METADATA
GSI1PK: FUNCTION#<FunctionArn>
GSI1SK: STATE#<State>
GSI2PK: EVENTSOURCE#<EventSourceArn>
Attributes: All mapping fields
```

#### Async Invocations Table
```
PK: FUNCTION#<FunctionArn>
SK: INVOCATION#<Timestamp>#<InvocationId>
GSI1PK: STATUS#<Status>
GSI1SK: CREATEDAT#<Timestamp>
TTL: 7 days (auto-cleanup)
Attributes: Payload, Attempt, Error, Result, Status
```

#### Provisioned Concurrency Table
```
PK: FUNCTION#<FunctionArn>
SK: PROVISIONED#<VersionOrAlias>
Attributes: Requested, Available, Status, LastModified
```

### Indexing Strategy
- **Functions:** Primary by FunctionArn, GSI by Account for listing, GSI by State for cleanup
- **Aliases:** Primary by Function+Alias, no GSI needed (low cardinality)
- **Event Source Mappings:** Primary by UUID, GSI by Function for listing, GSI by EventSource for reverse lookup
- **Async Invocations:** Primary by Function+Time for ordering, GSI by Status for retry workers
- **Provisioned Concurrency:** Primary by Function+Version, no GSI

### Partitioning / Sharding
- **DynamoDB:** Natural partitioning by FunctionArn (hash key) - even distribution across functions
- **Async Invocations:** Partition by FunctionArn - each function's invocations isolated
- **S3/ECR:** No partitioning needed - object storage handles scale
- **Control Plane:** Regional deployment, no cross-region sharding

### Data Lifecycle
- **Function Versions:** Immutable, retained until explicit delete
- **$LATEST:** Mutable, overwritten on each deploy
- **Async Invocations:** TTL 7 days (configurable 1-90 days)
- **Logs:** Retention 1 day - 10 years (configurable)
- **Metrics:** 15 months retention
- **Traces:** 30 days retention
- **Deleted Functions:** Soft delete with 30-day recovery window, then hard delete

## 6. High-Level Architecture

### Architecture Diagram (Generic)

```mermaid
graph TB
    subgraph Client["Clients"]
        Dev[Developer CLI/SDK]
        APIGW[API Gateway]
        EventSrc[Event Sources<br/>S3, DynamoDB, Kinesis, SQS, EventBridge]
    end

    subgraph ControlPlane["Control Plane"]
        API[Control Plane API<br/>Auth, Validation, Rate Limit]
        FuncMgmt[Function Management<br/>Deploy, Version, Alias]
        CodeStore[Code Storage<br/>S3 / ECR]
        ConfigDB[(Config DB<br/>DynamoDB)]
        EventMap[Event Source Mapping<br/>Pollers, Coordinators]
    end

    subgraph DataPlane["Data Plane"]
        InvokeAPI[Invocation API<br/>Sync/Async Router]
        SyncPath[Synchronous Path]
        AsyncPath[Asynchronous Path]
        
        subgraph SyncPath["Synchronous Invocation"]
            Frontend[Frontend Load Balancer]
            Placement[Placement Service<br/>Worker Selection]
            WorkerPool[Worker Pool Manager]
        end
        
        subgraph AsyncPath["Asynchronous Invocation"]
            AsyncQueue[Async Queue<br/>SQS/Kinesis]
            RetryWorker[Retry Worker<br/>Exponential Backoff]
            DLQ[Dead Letter Queue]
        end
    end

    subgraph Compute["Compute Layer"]
        subgraph WorkerHosts["Worker Hosts (Fleet)"]
            MicroVM1[MicroVM: Function A v1]
            MicroVM2[MicroVM: Function A v2]
            MicroVM3[MicroVM: Function B v1]
            MicroVM4[MicroVM: Function C v1]
        end
        
        subgraph WarmPools["Warm Pools (Pre-warmed)"]
            Pool1[Pool: Node.js 18.x]
            Pool2[Pool: Python 3.11]
            Pool3[Pool: Java 17]
            Pool4[Pool: Custom Runtime]
        end
        
        ProvCon[Provisioned Concurrency<br/>Dedicated Workers]
    end

    subgraph Observability["Observability"]
        Logs[Log Aggregator<br/>CloudWatch Logs]
        Metrics[Metrics Collector<br/>CloudWatch Metrics]
        Traces[Trace Collector<br/>X-Ray]
    end

    Dev --> API
    APIGW --> InvokeAPI
    EventSrc --> EventMap
    EventMap --> AsyncQueue
    
    API --> FuncMgmt
    FuncMgmt --> CodeStore
    FuncMgmt --> ConfigDB
    
    InvokeAPI --> SyncPath
    InvokeAPI --> AsyncPath
    
    SyncPath --> Frontend
    Frontend --> Placement
    Placement --> WorkerPool
    WorkerPool --> WorkerHosts
    WorkerPool --> WarmPools
    WorkerPool --> ProvCon
    
    AsyncQueue --> RetryWorker
    RetryWorker --> WorkerPool
    RetryWorker --> DLQ
    
    WorkerHosts --> Logs
    WorkerHosts --> Metrics
    WorkerHosts --> Traces
    ProvCon --> Logs
    ProvCon --> Metrics
    ProvCon --> Traces
```

### Architecture Diagram (AWS-Specific)

```mermaid
graph TB
    subgraph Client["Clients"]
        Dev[Developer<br/>AWS CLI / SDK / Console]
        APIGW[Amazon API Gateway<br/>REST / HTTP / WebSocket]
        S3[Amazon S3<br/>Object Events]
        DDB[DynamoDB<br/>Stream Events]
        KDS[Kinesis Data Streams<br/>Stream Events]
        SQS[Amazon SQS<br/>Queue Events]
        EB[EventBridge<br/>Event Bus]
        CW[CloudWatch Events<br/>Scheduled / Rules]
    end

    subgraph ControlPlane["Control Plane (Regional)"]
        LambdaAPI[Lambda Control Plane API<br/>API Gateway + Lambda + ALB]
        AuthZ[IAM Authorization<br/>Resource Policies]
        FuncMgmt[Function Management Service<br/>ECS Fargate / EC2 Auto Scaling]
        CodeStore[Code Storage<br/>S3 (Zip) / ECR (Images)]
        ConfigDB[(DynamoDB<br/>Functions, Versions, Aliases, Mappings)]
        EventMap[Event Source Mapping Service<br/>Pollers on ECS Fargate]
        Quota[Service Quotas<br/>Concurrency Limits]
    end

    subgraph DataPlane["Data Plane (Multi-AZ)"]
        InvokeAPI[Invocation Frontend<br/>ALB + Lambda (Auth/Route)]
        
        subgraph SyncPath["Synchronous Path"]
            SyncRouter[Sync Router<br/>Lambda + Step Functions]
            Placement[Placement Service<br/>ECS Fargate Fleet]
            WorkerFleet[Worker Fleet<br/>EC2 Auto Scaling Groups / Firecracker MicroVMs]
        end
        
        subgraph AsyncPath["Asynchronous Path"]
            AsyncQueue[SQS Standard Queue<br/>Per Function/Version]
            RetryWorker[Retry Processor<br/>Lambda + SQS DLQ]
            DLQ[SQS Dead Letter Queue<br/>Per Function]
            EventPoller[Event Pollers<br/>Kinesis/DDB/SQS → Lambda]
        end
    end

    subgraph Compute["Compute Layer (Firecracker MicroVMs)"]
        subgraph OnDemand["On-Demand Workers"]
            OD1[Worker Host AZ-A<br/>MicroVM Pool]
            OD2[Worker Host AZ-B<br/>MicroVM Pool]
            OD3[Worker Host AZ-C<br/>MicroVM Pool]
        end
        
        subgraph WarmPools["Warm Pools (Per Runtime)"]
            WP1[Node.js 18/20 Pool<br/>Pre-initialized]
            WP2[Python 3.10/3.11 Pool<br/>Pre-initialized]
            WP3[Java 11/17/21 Pool<br/>Pre-initialized]
            WP4[Go 1.x Pool<br/>Pre-initialized]
            WP5[.NET 6/8 Pool<br/>Pre-initialized]
            WP6[Custom Runtime Pool<br/>Container-based]
        end
        
        subgraph Provisioned["Provisioned Concurrency"]
            PC1[Dedicated Workers AZ-A<br/>Always Running]
            PC2[Dedicated Workers AZ-B<br/>Always Running]
            PC3[Dedicated Workers AZ-C<br/>Always Running]
        end
    end

    subgraph Networking["Networking"]
        VPC[Customer VPC<br/>ENI Attachment]
        NAT[NAT Gateway<br/>Outbound Internet]
        VPCE[VPC Endpoints<br/>S3, DynamoDB, Kinesis]
        SG[Security Groups<br/>Function-level]
    end

    subgraph Observability["Observability"]
        CWLogs[CloudWatch Logs<br/>Log Groups per Function]
        CWMetrics[CloudWatch Metrics<br/>Invocations, Errors, Duration, Throttles]
        XRay[AWS X-Ray<br/>Distributed Tracing]
        CloudTrail[CloudTrail<br/>Control Plane Audit]
    end

    subgraph Security["Security"]
        KMS[KMS<br/>Env Var Encryption]
        IAM[IAM Roles<br/>Execution Role]
        Secrets[Secrets Manager<br/>Parameter Store]
    end

    %% Connections
    Dev --> LambdaAPI
    APIGW --> InvokeAPI
    S3 --> EventMap
    DDB --> EventMap
    KDS --> EventMap
    SQS --> EventMap
    EB --> EventMap
    CW --> EventMap
    
    LambdaAPI --> AuthZ
    LambdaAPI --> FuncMgmt
    FuncMgmt --> CodeStore
    FuncMgmt --> ConfigDB
    FuncMgmt --> Quota
    
    EventMap --> EventPoller
    EventPoller --> AsyncQueue
    
    InvokeAPI --> SyncRouter
    InvokeAPI --> AsyncQueue
    
    SyncRouter --> Placement
    Placement --> WorkerFleet
    Placement --> WarmPools
    Placement --> Provisioned
    
    AsyncQueue --> RetryWorker
    RetryWorker --> WorkerFleet
    RetryWorker --> DLQ
    
    WorkerFleet --> VPC
    Provisioned --> VPC
    VPC --> NAT
    VPC --> VPCE
    VPC --> SG
    
    WorkerFleet --> CWLogs
    WorkerFleet --> CWMetrics
    WorkerFleet --> XRay
    Provisioned --> CWLogs
    Provisioned --> CWMetrics
    Provisioned --> XRay
    
    FuncMgmt --> KMS
    FuncMgmt --> IAM
    FuncMgmt --> Secrets
```

### Component Responsibilities

| Component | Responsibility | Technology |
|-----------|---------------|------------|
| **Control Plane API** | Auth, validation, rate limiting, request routing | API Gateway + Lambda + ALB |
| **Function Management** | Deploy, version, alias, layer, config lifecycle | ECS Fargate (stateless) |
| **Code Storage** | Zip packages (S3), Container images (ECR) | S3 + ECR |
| **Config DB** | Function metadata, versions, aliases, mappings | DynamoDB (strong consistency) |
| **Event Source Mapping** | Poll event sources, batch, invoke async | ECS Fargate pollers |
| **Invocation Frontend** | Auth, routing (sync vs async), throttling | ALB + Lambda authorizer |
| **Sync Router** | Synchronous invocation routing, response handling | Lambda + Step Functions |
| **Placement Service** | Worker selection, capacity management, scaling | ECS Fargate (stateful) |
| **Worker Fleet** | Execute function code in microVMs | EC2 Auto Scaling + Firecracker |
| **Warm Pools** | Pre-initialized runtime environments | Firecracker microVMs (paused) |
| **Provisioned Concurrency** | Dedicated always-running workers | EC2 dedicated capacity |
| **Async Queue** | Durable event buffering, ordering | SQS Standard / FIFO |
| **Retry Worker** | Exponential backoff, max retries, DLQ | Lambda + SQS |
| **VPC Networking** | ENI attachment, security groups, DNS | EC2 ENI + VPC CNI |
| **Observability** | Logs, metrics, traces collection | CloudWatch + X-Ray |

### Communication Patterns

| Interaction | Pattern | Protocol | Latency Target |
|-------------|---------|----------|----------------|
| Client → Control Plane | Sync RPC | HTTPS (REST) | < 100ms |
| Client → Invocation (Sync) | Sync RPC | HTTPS | < 50ms overhead |
| Client → Invocation (Async) | Async Submit | HTTPS | < 50ms overhead |
| Event Source → Platform | Async Poll | Long-poll / WebSocket | N/A |
| Placement → Worker | Sync RPC | gRPC / HTTP | < 10ms |
| Worker → Observability | Async Push | UDP / HTTP | Fire-and-forget |
| Worker → AWS Services | Sync RPC | HTTPS (SDK) | Service-dependent |
| Control Plane ↔ Config DB | Sync RPC | DynamoDB API | < 10ms |

### Request / Data Flow

#### Synchronous Invocation Flow
```
1. Client → API Gateway → Invocation Frontend (ALB)
2. Frontend: Auth (IAM), Throttle (Quota), Route
3. Sync Router: Lookup function config (DynamoDB)
4. Placement Service: Select worker
   a. Check Provisioned Concurrency (dedicated)
   b. Check Warm Pool (pre-warmed microVM)
   c. Cold Start: Launch new microVM on Worker Host
5. Worker: Download code (S3/ECR), Initialize runtime, Execute handler
6. Worker: Return response → Sync Router → Client
7. Async: Emit logs/metrics/traces to CloudWatch/X-Ray
```

#### Asynchronous Invocation Flow
```
1. Event Source (S3, DDB, Kinesis, SQS, EventBridge) → Event Mapper
2. Event Mapper: Batch events, Transform payload
3. Event Mapper → SQS Async Queue (per function/version)
4. Retry Worker (Lambda): Poll SQS, Invoke via Placement
5. On Success: Delete message, Emit metrics
6. On Failure: Increment attempt, Re-queue with backoff
7. Max Retries Exceeded: Move to DLQ, Alert
8. DLQ Consumer: Manual reprocess or alert
```

#### Cold Start Flow
```
1. Placement: No warm worker available
2. Worker Fleet: Launch Firecracker microVM (~50-100ms)
3. MicroVM: Boot Linux kernel, init runtime (~50-200ms)
4. Runtime: Load function code, Run init (constructor, global scope) (~10-500ms)
5. Runtime: Ready for invocation
Total Cold Start: 100ms - 1s (depends on runtime, code size, VPC)
```

#### Warm Start Flow
```
1. Placement: Warm microVM available in pool
2. MicroVM: Resume from paused state (~1-5ms)
3. Runtime: Reset request context, Execute handler
Total Warm Start: < 10ms (excluding handler execution)
```

### Technology Choices

| Layer | Choice | Rationale |
|-------|--------|-----------|
| **Isolation** | Firecracker MicroVMs | Strong isolation (KVM), fast boot (<100ms), low overhead (5MB), density (1000s/host) |
| **Container Alternative** | gVisor / Kata Containers | Rejected: Higher overhead, slower start |
| **Orchestration** | Custom Placement Service | Rejected K8s: Too heavy, custom scheduling needed for microVM lifecycle |
| **Config DB** | DynamoDB | Single-digit ms, strong consistency, auto-scaling, TTL, streams for change capture |
| **Async Queue** | SQS | Managed, durable, at-least-once, DLQ, FIFO option, infinite scale |
| **Event Polling** | Kinesis/DDB Streams/SQS Long-poll | Native integration, managed scaling |
| **Code Storage** | S3 + ECR | S3 for zips (versioning, lifecycle), ECR for images (layers, scanning) |
| **Logs/Metrics** | CloudWatch | Native integration, Insights, alarms, dashboards |
| **Tracing** | X-Ray | Distributed tracing, service map, latency analysis |
| **Networking** | ENI per function (VPC) | Security groups, private IPs, VPC endpoints |
| **Encryption** | KMS | Envelope encryption for env vars, code at rest |

## 7. Deep Dives & Critical Workflows

### Core Workflow: Function Deployment
```
1. Developer: `aws lambda create-function` or Console
2. Control Plane API: Validate IAM, Quota, Parameters
3. Function Management:
   a. Generate FunctionArn, Version=$LATEST
   b. Store code in S3 (zip) or ECR (image)
   c. Write config to DynamoDB (State=Pending)
4. Code Preparation (Async):
   a. Zip: Verify SHA256, Extract layer ARNs, Validate size
   b. Image: Pull from ECR, Validate manifest, Scan vulnerabilities
5. Runtime Preparation:
   a. For each runtime: Prepare base microVM snapshot
   b. Inject function code into snapshot (diff layer)
   c. Store snapshot in Warm Pool (S3/EBS)
6. Update DynamoDB: State=Active, LastModified
7. Return FunctionArn to Developer
```

### Core Workflow: Synchronous Invocation
```
1. Client → API Gateway → ALB (Invocation Frontend)
2. Frontend Lambda Authorizer: Validate SigV4, Check Resource Policy
3. Frontend: Check Account Concurrency Quota (DynamoDB atomic counter)
4. Sync Router (Lambda):
   a. Get Function Config (DynamoDB GetItem - strong consistent)
   b. Resolve Alias/Version → Concrete Version
   c. Check Provisioned Concurrency Config
5. Placement Service (gRPC):
   a. Try Provisioned Concurrency Pool (dedicated workers)
   b. Try Warm Pool (runtime-specific, paused microVMs)
   c. Cold Start: Request Worker Fleet to launch microVM
6. Worker Host (Firecracker):
   a. Resume/Launch microVM
   b. Mount code (virtio-fs / overlayfs)
   c. Start Runtime → Load Function → Run Init
7. Worker: Execute Handler with Event + Context
8. Worker: Capture Response / Error / Timeout
8. Worker: Emit Logs (batch), Metrics (async), Traces (X-Ray daemon)
9. Sync Router: Return Response to Client (with LogResult tail)
10. Async: Update Invocation Metrics (CloudWatch)
```

### Core Workflow: Asynchronous Invocation with Retries
```
1. Event Source → Event Mapper (ECS Fargate)
2. Event Mapper: Batch records (BatchSize, MaxBatchingWindow)
3. Event Mapper: Transform (filter, map, enrich)
4. Event Mapper → SQS (SendMessageBatch)
5. SQS: Store durably across 3 AZs
6. Retry Worker (Lambda, triggered by SQS):
   a. ReceiveMessage (Max 10, WaitTimeSeconds=20)
   b. For each message: Invoke via Placement (same as sync)
   c. On Success: DeleteMessageBatch
   d. On Failure: 
      - If Attempt < MaxRetries (default 3): ChangeMessageVisibility (backoff)
      - Else: Send to DLQ (SendMessage), Delete original
7. DLQ: Separate SQS queue per function
8. DLQ Consumer: Alert (SNS), Manual Reprocess, or Auto-retry after fix
```

### Concurrency Handling
- **Account-Level Quota:** Token bucket in DynamoDB (atomic increment/decrement)
- **Function-Level Reserved Concurrency:** Dedicated token bucket per function
- **Provisioned Concurrency:** Pre-allocated workers, separate from on-demand pool
- **Burst Scaling:** 500-3000 concurrent executions/minute per account
- **Throttling:** `TooManyRequestsException` (429) with `Retry-After` header
- **Concurrency Metrics:** `ConcurrentExecutions`, `UnreservedConcurrentExecutions`

### Consistency Model
- **Control Plane (Config):** Strong consistency (DynamoDB strong reads)
- **Function Code:** Immutable per version - eventual consistency for S3/ECR propagation (< 1s)
- **Invocation State:** Eventual consistency (async path) - at-least-once delivery
- **Metrics/Logs:** Eventual consistency (batch aggregation, ~1 min delay)
- **Concurrency Counters:** Strong consistency (DynamoDB atomic counters)

### Caching Strategy
| Cache | Location | TTL | Invalidation |
|-------|----------|-----|--------------|
| **Function Config** | Placement Service (in-memory) | 10 sec | DynamoDB Streams → Cache Invalidation |
| **Code Download** | Worker Host (local disk) | Until eviction | LRU, Version change |
| **Runtime Snapshots** | Warm Pool (EBS/S3) | Days | New version published |
| **IAM Policies** | Frontend Lambda | 5 min | IAM change notification |
| **DNS (VPC)** | Worker Host (systemd-resolved) | TTL | DHCP lease renewal |

### Asynchronous Processing
- **Event Batching:** Configurable `BatchSize` (1-10,000) and `MaximumBatchingWindow` (0-300s)
- **Ordering:** FIFO per partition key (Kinesis shard, SQS FIFO message group)
- **Retries:** Exponential backoff (2^attempt minutes, max 6 hours), jitter
- **Dead Letter Queue:** Separate SQS queue, retains failed messages for 14 days
- **Max Event Age:** Configurable (1 hour - 7 days), events older discarded
- **Bisect on Failure:** Large batches split on retry to isolate bad records

### Failure Scenarios

| Failure | Detection | Mitigation |
|---------|-----------|------------|
| **Worker Host Crash** | Health check (heartbeat), MicroVM exit | Placement detects, reschedules in-flight on other hosts |
| **MicroVM OOM** | cgroup memory limit, OOM killer | Function gets `OutOfMemory` error, metrics emitted |
| **Function Timeout** | Runtime timer (SIGTERM → SIGKILL) | `TaskTimedOut` error, partial logs returned |
| **Code Download Fail** | S3/ECR error, checksum mismatch | Retry with backoff, fail invocation, alert |
| **VPC ENI Exhaustion** | EC2 API error `InsufficientFreeAddresses` | Fail fast, clear error `SubnetIPAddressLimitReached` |
| **KMS Throttling** | `ThrottlingException` on Decrypt | Retry with backoff, cache decrypted env vars |
| **DynamoDB Throttling** | `ProvisionedThroughputExceeded` | Retry with backoff, provisioned capacity auto-scale |
| **SQS Poller Lag** | `ApproximateAgeOfOldestMessage` alarm | Scale poller fleet, increase batch size |
| **AZ Outage** | Health checks, Route53 failover | Multi-AZ deployment, Placement avoids unhealthy AZ |
| **Control Plane Outage** | API Gateway health, Lambda errors | Regional isolation, cached config for data plane |

### Bottleneck Analysis

| Bottleneck | Cause | Solution |
|------------|-------|----------|
| **Cold Start Latency** | MicroVM boot + Runtime init + Code download | Warm pools, SnapStart (Java), Provisioned Concurrency, smaller packages |
| **Placement Latency** | Worker selection, capacity checks | In-memory cache, partitioned placement per AZ |
| **Code Download** | Large packages, S3 latency | Layer caching, ECR layer deduplication, S3 Transfer Acceleration |
| **VPC ENI Attachment** | EC2 API latency, IP exhaustion | Pre-allocated ENI pool, Prefix delegation (IPv6) |
| **Concurrency Throttling** | Account/Function quota exceeded | Quota increase request, Reserved Concurrency, Provisioned Concurrency |
| **Async Queue Backlog** | Consumer slower than producer | Scale retry workers, Increase batch size, Add DLQ monitoring |
| **Log/Metric Ingestion** | High cardinality, burst traffic | Batch writes, Sampling, Aggregation at source |

## 8. Scalability, Reliability & Performance

### Horizontal Scaling
- **Control Plane:** Stateless API (Lambda + ALB) - scales automatically
- **Function Management:** ECS Fargate tasks - auto-scale on CPU/memory/queue depth
- **Event Pollers:** ECS Fargate - scale on `ApproximateAgeOfOldestMessage`
- **Placement Service:** Partitioned by AZ, sharded by function hash - add partitions
- **Worker Fleet:** EC2 Auto Scaling Groups - scale on `PendingInvocations` metric
- **Warm Pools:** Per-runtime pools - scale on `ColdStartRate` metric
- **Provisioned Concurrency:** Fixed capacity - manual/auto-scale on schedule
- **Async Queue:** SQS - infinite scale, no provisioning
- **Retry Workers:** Lambda - scales with queue depth

### Load Balancing
- **Control Plane:** ALB (Layer 7) - round robin, least outstanding requests
- **Invocation Frontend:** ALB + Lambda Authorizer - sticky sessions not needed
- **Placement → Worker:** gRPC with client-side load balancing (weighted by capacity)
- **Worker → Downstream:** SDK built-in connection pooling, retry logic
- **Cross-AZ:** Placement prefers same AZ, falls back to other AZs

### Fault Tolerance
- **Multi-AZ Deployment:** All components deployed across 3 AZs
- **Control Plane:** Regional endpoint, DNS failover to healthy AZ
- **Data Plane:** Placement service AZ-aware, Worker Fleet per AZ
- **Config DB:** DynamoDB Global Tables (multi-region) or Multi-AZ
- **Code Storage:** S3 Cross-Region Replication, ECR Replication
- **Async Queue:** SQS - 3 AZ durability, automatic failover
- **Worker Hosts:** Health checks, graceful drain (SIGTERM 30s), spot instance interruption handling
- **MicroVM:** Firecracker - strong isolation, fast snapshot/restore

### Availability & Disaster Recovery
| Metric | Target | Implementation |
|--------|--------|----------------|
| **Platform Availability** | 99.95% | Multi-AZ, health checks, auto-failover |
| **Data Plane Availability** | 99.99% | Stateless workers, queue buffering |
| **RTO (Control Plane)** | < 5 min | Regional failover, DynamoDB Global Tables |
| **RPO (Control Plane)** | 0 | DynamoDB synchronous replication |
| **RTO (Data Plane)** | < 1 min | Queue durability, worker restart |
| **RPO (Async Events)** | 0 | SQS 3-AZ durability |
| **Backup** | Daily | DynamoDB PITR, S3 Versioning, ECR Immutable Tags |
| **Multi-Region** | Active-Passive | Route53 latency/health routing, Global Tables |

### Performance Optimization
- **SnapStart (Java):** Snapshot initialized JVM, restore in < 100ms
- **Provisioned Concurrency:** Pre-warmed workers, < 10ms start
- **Warm Pools:** Per-runtime, size based on `ColdStartRate` prediction
- **Code Mounting:** virtio-fs / overlayfs - no copy, instant access
- **Layer Caching:** Shared layers mounted once, reused across functions
- **Connection Pooling:** SDK reuse HTTP connections, keep-alive
- **Batch Invocations:** Event pollers batch records, reduce per-invocation overhead
- **Metrics Aggregation:** Local aggregation on worker, periodic flush

## 9. Security & Data Protection

### Authentication
- **Control Plane:** IAM (SigV4), AWS Organizations SCPs
- **Data Plane:** IAM (SigV4), Resource-based Policies, Lambda Authorizer
- **Function-to-AWS:** Execution Role (STS AssumeRole), Credential Rotation (15 min)
- **Cross-Account:** Resource-based Policy + IAM Role Trust

### Authorization
- **Fine-Grained:** IAM Conditions (`lambda:FunctionArn`, `lambda:Qualifier`)
- **Resource Policies:** Allow/deny specific principals, accounts, orgs
- **VPC:** Security Groups (function-level), NACLs (subnet-level)
- **Function URL (Optional):** IAM_AUTH, NONE, AWS_IAM

### Data Encryption
| Data | At Rest | In Transit |
|------|---------|------------|
| **Function Code (S3)** | SSE-S3 / SSE-KMS | TLS 1.2+ |
| **Container Images (ECR)** | AES-256 (ECR managed) | TLS 1.2+ |
| **Environment Variables** | KMS (Envelope Encryption) | TLS 1.2+ (to KMS) |
| **Config DB (DynamoDB)** | AWS Owned Key / KMS | TLS 1.2+ |
| **Async Queue (SQS)** | SSE-SQS / SSE-KMS | TLS 1.2+ |
| **Logs/Metrics/Traces** | CloudWatch Encryption (KMS) | TLS 1.2+ |
| **Worker Memory** | Firecracker Memory Encryption (AMD SEV / Intel TDX) | N/A |

### PII / Sensitive Data
- **Environment Variables:** Encrypted with KMS, decrypted in-memory only
- **Function Code:** Customer responsibility (no secrets in code)
- **Logs:** Customer controls logging, can filter sensitive fields
- **Event Payloads:** Encrypted in SQS (SSE-KMS), customer manages keys
- **VPC:** No internet access by default, NAT Gateway for egress
- **Secrets Manager Integration:** Runtime fetches secrets at init (cached)

### Abuse Prevention
- **Concurrency Limits:** Account (default 1000), Function (Reserved), Burst (500-3000/min)
- **Payload Limits:** Sync 6 MB, Async 256 KB, Event Source 6 MB
- **Timeout Limits:** Max 15 min (900s)
- **Deployment Size:** Zip 50 MB (direct), 10 GB (S3), Image 10 GB
- **Rate Limiting:** Control Plane API (1000 req/s/account), Invocation (quota-based)
- **Resource Policies:** Prevent unauthorized invocation
- **VPC Isolation:** No cross-function network access

### Audit Logging
- **Control Plane:** CloudTrail (all API calls - CreateFunction, Invoke, UpdateConfig)
- **Data Plane:** Invocation logs (request/response metadata, not payload)
- **Config Changes:** DynamoDB Streams → CloudTrail Lake / Security Lake
- **Access Patterns:** CloudWatch Metrics on `Invocations`, `Errors`, `Throttles`
- **Compliance:** SOC, PCI, HIPAA, ISO - AWS Artifact

## 10. Observability & Operations

### Metrics
| Metric | Namespace | Dimensions | Alarm Threshold |
|--------|-----------|------------|-----------------|
| `Invocations` | AWS/Lambda | FunctionName, Resource | - |
| `Errors` | AWS/Lambda | FunctionName, Resource | > 1% of Invocations |
| `Duration` | AWS/Lambda | FunctionName, Resource | p99 > Timeout * 0.8 |
| `Throttles` | AWS/Lambda | FunctionName, Resource | > 0 |
| `ConcurrentExecutions` | AWS/Lambda | FunctionName | > ReservedConcurrency * 0.9 |
| `UnreservedConcurrentExecutions` | AWS/Lambda | - | > AccountLimit * 0.8 |
| `AsyncEventsReceived` | AWS/Lambda | FunctionName | - |
| `AsyncEventAge` | AWS/Lambda | FunctionName | > 5 min |
| `AsyncEventsDropped` | AWS/Lambda | FunctionName | > 0 |
| `DLQErrors` | AWS/Lambda | FunctionName | > 0 |
| `ProvisionedConcurrencyUtilization` | AWS/Lambda | FunctionName | < 50% (cost) or > 90% (capacity) |
| `ColdStartCount` | Custom | FunctionName, Runtime | > 30% of Invocations |
| `InitDuration` | Custom | FunctionName, Runtime | > 5s (Java), > 1s (others) |

### Logging
- **Format:** JSON structured logs (timestamp, level, requestId, functionName, version)
- **Levels:** DEBUG, INFO, WARN, ERROR (customer controlled)
- **Correlation:** `RequestId` propagated to X-Ray, downstream SDK calls
- **Destinations:** CloudWatch Logs (default), S3 (subscription), Kinesis (streaming), OpenSearch
- **Retention:** 1 day - 10 years (configurable per log group)
- **Subscription Filters:** Real-time processing (e.g., Datadog, Splunk, custom Lambda)

### Distributed Tracing
- **X-Ray Integration:** Automatic for AWS SDK calls, HTTP clients (instrumented)
- **Trace Context:** `X-Amzn-Trace-Id` header propagated
- **Sampling:** Default 1 req/sec + 5% additional, configurable
- **Annotations:** Function name, version, cold/warm, error, fault
- **Service Map:** Visualize function → downstream dependencies
- **Latency Analysis:** Identify bottlenecks in handler vs downstream

### Alerting
| Alert | Condition | Severity | Action |
|-------|-----------|----------|--------|
| `HighErrorRate` | Errors/Invocations > 5% for 5m | Critical | Page on-call |
| `HighThrottleRate` | Throttles > 100/min | Warning | Request quota increase |
| `HighAsyncAge` | AsyncEventAge > 10 min | Warning | Scale pollers, check DLQ |
| `DLQMessages` | DLQ > 0 for 5m | Critical | Page on-call |
| `ProvisionedConcurrencyLow` | Utilization < 30% for 1h | Info | Review cost optimization |
| `ColdStartSpike` | ColdStartRate > 50% for 10m | Warning | Check warm pool, code size |
| `WorkerHostUnhealthy` | Heartbeat missed > 2 min | Critical | Auto-replace host |
| `ENIExhaustion` | Free IPs < 10% in subnet | Warning | Request prefix delegation |

### Operational Recovery
| Incident | Diagnosis | Recovery |
|----------|-----------|----------|
| **Function Errors** | CloudWatch Logs Insights, X-Ray traces | Fix code, Deploy new version, Alias switch |
| **Throttling** | `ConcurrentExecutions` metric, Quota console | Request quota increase, Reserved/Provisioned Concurrency |
| **Async Backlog** | `AsyncEventAge`, `ApproximateAgeOfOldestMessage` | Scale pollers, Increase batch size, Check DLQ |
| **Cold Start Spike** | `InitDuration`, `ColdStartCount` metrics | Enable SnapStart, Provisioned Concurrency, Reduce package size |
| **VPC ENI Exhaustion** | `SubnetIPAddressLimitReached` errors | Add subnets, Prefix delegation, IPv6 |
| **KMS Throttling** | `ThrottlingException` in logs | Request KMS quota increase, Cache decrypted values |
| **Worker Host Issues** | Health check failures, CloudWatch metrics | Auto-replace (ASG), Drain gracefully |
| **Control Plane Outage** | API Gateway 5xx, Lambda errors | Regional failover, Cached config for data plane |

## 11. Trade-offs & Design Decisions

### Key Design Decisions

| Decision | Choice | Rationale | Alternatives Rejected |
|----------|--------|-----------|----------------------|
| **Isolation Technology** | Firecracker MicroVMs | Strong security (KVM), fast boot (<100ms), high density, minimal overhead (5MB) | gVisor (syscall interception overhead), Kata Containers (heavier), Bare containers (weak isolation) |
| **Config Database** | DynamoDB | Single-digit ms, strong consistency, auto-scaling, TTL, streams, serverless | Aurora (connection pooling, scaling lag), Cassandra (operational complexity), etcd (scale limits) |
| **Async Queue** | SQS | Fully managed, infinite scale, DLQ, FIFO, at-least-once, 3-AZ durability | Kafka (operational burden, partition management), RabbitMQ (scale limits), Kinesis (retention cost) |
| **Worker Orchestration** | Custom Placement Service | MicroVM lifecycle management, warm pool control, AZ-aware placement, sub-second decisions | Kubernetes (too heavy, pod startup latency, not designed for microVMs), Nomad (less mature for this) |
| **Code Storage** | S3 (Zip) + ECR (Images) | S3: Versioning, lifecycle, CDN, cheap. ECR: Layer dedup, scanning, replication | EFS (latency, cost), Local disk (not durable), Git (not for artifacts) |
| **Cold Start Mitigation** | Warm Pools + SnapStart + Provisioned Concurrency | Tiered approach: Warm pools for common, SnapStart for Java, Provisioned for guaranteed low latency | Always-on workers (cost), Pre-warming all (waste), No mitigation (poor UX) |
| **VPC Networking** | ENI per Function (Shared ENI for Provisioned) | Security groups per function, private IPs, VPC endpoints | NAT only (no SG control), Shared ENI always (security boundary), VPC Lattice (not GA at design time) |
| **Runtime Support** | Base Runtimes + Custom Container | Broad language support, bring-your-own-runtime flexibility | Only base runtimes (limits adoption), Only containers (complexity for simple functions) |

### Alternatives Considered

| Alternative | Why Rejected |
|-------------|--------------|
| **Kubernetes + Kata Containers** | Control plane complexity, pod startup ~seconds, not optimized for millisecond-scale scaling |
| **gVisor Sandbox** | Syscall interception adds 10-20% CPU overhead, slower startup than Firecracker |
| **Single Global Queue (Kafka)** | Partition management, rebalancing, ordering complexity, operational burden |
| **Per-Function Dedicated Workers** | Cost prohibitive at scale (millions of functions), resource fragmentation |
| **No Warm Pools (Always Cold)** | Unacceptable latency for interactive workloads (API Gateway, sync invocations) |
| **Shared Memory/Process Isolation** | Security boundary violation, noisy neighbor, compliance issues |
| **Synchronous-Only Invocation** | Cannot handle event-driven workloads, no retry/durability guarantees |

### Bottlenecks & Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **Max 15 min Timeout** | Long-running jobs (ML training, video processing) | Step Functions, Batch, ECS Fargate |
| **Max 10 GB Memory** | Memory-intensive workloads | EC2, ECS Fargate (up to 120 GB) |
| **Max 10 GB Ephemeral Storage** | Large temp files | EFS, S3 multipart upload |
| **No GPU Support** | ML inference, rendering | EC2 Inf/G instances, SageMaker, ECS |
| **Cold Start Variability** | Latency-sensitive APIs | Provisioned Concurrency, SnapStart |
| **VPC ENI Scaling** | Subnet IP exhaustion | Prefix delegation, IPv6, larger subnets |
| **Payload Size Limits** | Large file processing | S3 presigned URLs, streaming |
| **Stateless Only** | Stateful workloads | External stores (DynamoDB, Redis, EFS) |

### Future Improvements

| Improvement | Description | Effort |
|-------------|-------------|--------|
| **Lambda SnapStart (All Runtimes)** | Extend JVM snapshot to Python, Node.js, Go | High |
| **Function URL (Native HTTPS)** | Built-in endpoint without API Gateway | Medium |
| **ARM/Graviton Optimization** | Better price/performance for compatible runtimes | Medium |
| **Ephemeral Storage Auto-scaling** | Dynamic /tmp based on usage | Low |
| **Zonal Shift / ARC Integration** | One-click AZ evacuation for resilience | High |
| **WebAssembly (Wasm) Runtime** | Near-instant cold starts, language agnostic | High |
| **Smart Tiered Warm Pools** | ML-based prediction of pool sizing per runtime/function | Medium |
| **Cross-Region Invocation** | Invoke function in another region for latency/data residency | High |

---

## Optional Specialized Deep Dives

### Multi-tenancy
- **Isolation:** Firecracker microVM per concurrent execution, KVM hardware virtualization
- **Resource Quotas:** Per-account concurrency, per-function reserved/provisioned
- **Noisy Neighbor:** CPU credits (burstable), Memory hard limits, Network bandwidth shaping
- **Data Boundaries:** Separate S3 prefixes, DynamoDB partition keys, KMS keys per account

### Geo-distribution
- **Regional Deployment:** Independent control/data plane per region
- **Code Replication:** S3 CRR, ECR Replication (async, ~15 min)
- **Config Replication:** DynamoDB Global Tables (active-active for config)
- **Invocation Routing:** Route53 Latency-Based Routing, Client-side endpoint discovery
- **Data Residency:** Customer chooses region, no cross-region data flow by default

### Event Sourcing / CDC
- **Control Plane Changes:** DynamoDB Streams → EventBridge → Audit/Compliance
- **Function Versions:** Immutable, complete history in DynamoDB
- **Invocation Events:** Async invocations as event log in SQS (replayable via DLQ reprocess)
- **Replay Capability:** DLQ reprocess, Event Source Mapping `StartingPosition: TRIM_HORIZON`

### Cost Optimization
- **Compute:** Pay per ms (1ms granularity), Provisioned Concurrency ~2x on-demand
- **Storage:** S3 Standard → IA → Glacier for old versions, ECR Lifecycle Policies
- **Logs:** Retention tuning, Sampling for high-volume functions
- **Network:** VPC Endpoints (no NAT Gateway cost), CloudFront for code download
- **Right-sizing:** Memory/CPU profiling → Optimal MemorySize (cost ∝ Memory × Duration)

### Deployment & Rollback
- **Versions:** Immutable, semantic versioning
- **Aliases:** `prod` → v5, `staging` → v6 (blue/green)
- **Routing Config:** Weighted alias (10% v6, 90% v5) for canary
- **Rollback:** `aws lambda update-alias --function-version v5` (instant)
- **CodeDeploy Integration:** Automated canary/linear/blue-green with hooks

---

## Interview Summary

### Core Architectural Decisions
1. **Firecracker MicroVMs** for isolation - Strong security boundary, fast boot, high density
2. **Tiered Cold Start Mitigation** - Warm pools (common), SnapStart (Java), Provisioned Concurrency (guaranteed)
3. **SQS for Async Path** - Managed, durable, infinite scale, built-in DLQ/retries
4. **DynamoDB for Config** - Single-digit ms, strong consistency, serverless scaling
5. **Custom Placement Service** - MicroVM lifecycle, warm pool management, AZ-aware scheduling

### Biggest Technical Challenges
1. **Cold Start Latency** - Solved by warm pools, snapshots, provisioned concurrency
2. **Multi-tenant Isolation** - Solved by Firecracker (hardware virtualization)
3. **Auto-scaling Speed** - Solved by predictive scaling, warm pools, burst capacity
4. **VPC Networking at Scale** - Solved by ENI pooling, prefix delegation
5. **Operational Simplicity** - Solved by fully managed services (SQS, DynamoDB, S3, CloudWatch)

### Key Trade-offs
| Sacrificed | Gained |
|------------|--------|
| **Max 15 min timeout** | Simplicity, resource sharing, predictable billing |
| **No GPU/TPU** | Universal compatibility, lower cost, faster scaling |
| **Stateless only** | Horizontal scalability, fault tolerance, simple recovery |
| **Payload size limits** | Memory pressure protection, fair sharing |
| **Regional isolation** | Data residency, compliance, blast radius limitation |

### Potential Follow-up Questions
1. **How would you implement SnapStart for Python/Node.js?**
2. **Design the warm pool sizing algorithm.**
3. **How does the placement service handle AZ failure?**
4. **Explain the ENI attachment flow for VPC functions.**
5. **How would you add support for WebSocket long-lived connections?**
6. **Design the billing/metering system for per-ms charging.**
7. **How do you prevent noisy neighbor in shared worker hosts?**
8. **What changes for Lambda@Edge / CloudFront Functions?**