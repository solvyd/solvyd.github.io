# System Architecture

This document provides a comprehensive overview of Solvyd's architecture, design principles, and component interactions.

## Design Principles

Solvyd is built on these core principles:

1. **Horizontal Scalability**: No single point of failure, unlimited scaling
2. **Stateless API Servers**: All state in PostgreSQL for multi-instance deployments
3. **Plugin-Based**: Extensible architecture via binary plugins
4. **CI/CD Separation**: Clean separation between build and deployment phases
5. **Cloud-Native**: Kubernetes-ready, container-first

## System Overview

```mermaid
flowchart TD
    LB[Load Balancer]
    API1[API Server Instance 1]
    API2[API Server Instance 2]
    API3[API Server Instance 3]
    DB[(PostgreSQL DB<br/>Jobs, Builds,<br/>Workers, etc.)]
    Redis[(Redis<br/>Cache)]
    W1[Worker Agent 1]
    W2[Worker Agent 2]
    W3[Worker Agent 3]
    MinIO[MinIO<br/>Artifact Storage]
    
    LB --> API1
    LB --> API2
    LB --> API3
    
    API1 --> DB
    API2 --> DB
    API3 --> DB
    
    API1 --> Redis
    API2 --> Redis
    API3 --> Redis
    
    W1 -.-> API1
    W2 -.-> API2
    W3 -.-> API3
    
    W1 --> MinIO
    W2 --> MinIO
    W3 --> MinIO
    
    style LB fill:#4A90E2,stroke:#2E5C8A,color:#fff
    style DB fill:#50C878,stroke:#2E7D4E,color:#fff
    style Redis fill:#E74C3C,stroke:#C0392B,color:#fff
    style API1 fill:#9B59B6,stroke:#6C3483,color:#fff
    style API2 fill:#9B59B6,stroke:#6C3483,color:#fff
    style API3 fill:#9B59B6,stroke:#6C3483,color:#fff
    style W1 fill:#F39C12,stroke:#C87F0A,color:#fff
    style W2 fill:#F39C12,stroke:#C87F0A,color:#fff
    style W3 fill:#F39C12,stroke:#C87F0A,color:#fff
    style MinIO fill:#16A085,stroke:#0E6655,color:#fff
```

## Core Components

### API Server

The API Server is the brain of Solvyd, handling all coordination and orchestration.

#### Responsibilities

- **Job Management**: CRUD operations for job definitions
- **Build Orchestration**: Schedule and coordinate build execution
- **Worker Management**: Register workers, monitor health, assign jobs
- **Plugin Management**: Load, configure, and manage plugins
- **Artifact Coordination**: Track artifact metadata and storage
- **Authentication & Authorization**: Secure access control
- **Webhook Handling**: Process Git webhooks and external triggers
- **Metrics & Observability**: Prometheus metrics, structured logging

#### Technologies

- **Language**: Go 1.21+
- **Web Framework**: Custom HTTP router with gorilla/mux
- **Database**: PostgreSQL 15+ via pgx
- **Caching**: Redis for hot data
- **Metrics**: Prometheus client
- **Logging**: zerolog for structured logging

#### Key Modules

```
api-server/
├── cmd/server/          # Entry point
├── internal/
│   ├── api/             # HTTP handlers
│   ├── scheduler/       # Job scheduling logic
│   ├── orchestrator/    # Build execution workflow
│   ├── workers/         # Worker management
│   ├── plugins/         # Plugin system
│   ├── gitops/          # GitOps sync service
│   ├── auth/            # Authentication/authorization
│   └── metrics/         # Prometheus metrics
└── pkg/                 # Shared packages
```

#### Scalability Design

- **Stateless**: All state in PostgreSQL, no local state
- **Connection Pooling**: Efficient database connection management
- **Caching Layer**: Redis for frequently accessed data
- **Horizontal Scaling**: Add more API server instances as needed
- **Load Balancing**: Distribute requests across instances

### Database Layer

PostgreSQL is the single source of truth for all Solvyd data.

#### Schema Design

**jobs** - Job definitions and configuration
```sql
CREATE TABLE jobs (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) UNIQUE NOT NULL,
    scm_url VARCHAR(512),
    branch VARCHAR(255),
    build_config JSONB,
    pipeline JSONB,
    enabled BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT NOW()
);
```

**builds** - Build execution instances
```sql
CREATE TABLE builds (
    id SERIAL PRIMARY KEY,
    job_id INTEGER REFERENCES jobs(id),
    worker_id INTEGER REFERENCES workers(id),
    status VARCHAR(50),
    started_at TIMESTAMP,
    finished_at TIMESTAMP,
    git_commit VARCHAR(40),
    git_branch VARCHAR(255)
);
```

**workers** - Registered worker agents
```sql
CREATE TABLE workers (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) UNIQUE NOT NULL,
    hostname VARCHAR(255),
    ip_address VARCHAR(45),
    capacity INTEGER,
    labels JSONB,
    last_heartbeat TIMESTAMP
);
```

**artifacts** - Build artifacts metadata
```sql
CREATE TABLE artifacts (
    id SERIAL PRIMARY KEY,
    build_id INTEGER REFERENCES builds(id),
    name VARCHAR(255),
    path VARCHAR(512),
    size_bytes BIGINT,
    checksum VARCHAR(64),
    storage_type VARCHAR(50)
);
```

**deployments** - Deployment tracking
```sql
CREATE TABLE deployments (
    id SERIAL PRIMARY KEY,
    build_id INTEGER REFERENCES builds(id),
    environment VARCHAR(100),
    status VARCHAR(50),
    deployed_at TIMESTAMP,
    deployed_by VARCHAR(255)
);
```

[Complete schema →](database.md)

### Worker Agent

Lightweight agents that execute builds on worker machines.

#### Responsibilities

- **Registration**: Register with API server on startup
- **Heartbeat**: Send periodic health signals
- **Job Polling**: Poll for assigned jobs (or receive via push)
- **Build Execution**: Run build in isolated environment
- **Log Streaming**: Send real-time logs to API server
- **Artifact Upload**: Upload artifacts to storage
- **Environment Cleanup**: Clean up after build completion

#### Isolation Strategies

1. **Docker Containers** (Primary)
   - Full isolation with Docker
   - Resource limits (CPU, memory)
   - Custom images per job
   - Network isolation

2. **Kubernetes Pods**
   - Native K8s integration
   - Pod templates
   - Resource quotas
   - Auto-scaling

3. **Process Isolation**
   - Lightweight for simple builds
   - OS-level process isolation
   - Fast startup

4. **Virtual Machines**
   - Maximum security isolation
   - Different OS requirements
   - Long-running environments

#### Build Execution Flow

```mermaid
flowchart TB
    Start[Worker Receives Job]
    Clone[Clone Source Code]
    Setup[Setup Build Environment]
    Execute[Execute Build Steps]
    Collect[Collect Artifacts]
    Upload[Upload to Storage]
    Report[Report Completion]
    Cleanup[Cleanup Environment]
    
    Start --> Clone
    Clone --> Setup
    Setup --> Execute
    Execute --> Collect
    Collect --> Upload
    Upload --> Report
    Report --> Cleanup
    
    style Start fill:#4A90E2,color:#fff
    style Report fill:#50C878,color:#fff
    style Cleanup fill:#E74C3C,color:#fff
```

### Web UI

Modern, real-time dashboard for managing Solvyd.

#### Features

- **Dashboard**: System overview, recent builds, active jobs
- **Job Management**: Create, edit, delete, trigger jobs
- **Build Monitoring**: Real-time build logs and status
- **Worker Fleet**: Monitor worker health and capacity
- **Artifacts**: Browse and download build artifacts
- **Deployments**: Track CD deployments
- **Analytics**: Build trends, success rates, performance
- **Settings**: System configuration, users, permissions

#### Technology Stack

- **React 18** - UI framework
- **TypeScript** - Type safety
- **Vite** - Build tool and dev server
- **TailwindCSS** - Styling
- **React Query** - Data fetching and caching
- **React Router** - Navigation
- **WebSocket** - Real-time updates

### Plugin System

Binary plugins provide extensibility without JVM overhead.

#### Plugin Types

1. **SCM Plugins**: Git, GitHub, GitLab, Bitbucket, SVN
2. **Build Plugins**: Maven, Gradle, npm, Go, Python
3. **Test Plugins**: JUnit, pytest, Jest, Go test
4. **Artifact Plugins**: S3, GCS, Artifactory, Nexus
5. **Notification Plugins**: Slack, Email, Teams, PagerDuty
6. **Deployment Plugins**: Kubernetes, Docker, SSH, ArgoCD
7. **Security Plugins**: SonarQube, Snyk, Trivy, OWASP ZAP

#### Plugin Interface

```go
type Plugin interface {
    Name() string
    Version() string
    Type() string
    Initialize(config map[string]interface{}) error
    Execute(context *ExecutionContext) (*Result, error)
    Cleanup() error
}
```

#### Plugin Loading

- **Go Plugins**: `.so` files loaded at runtime
- **WASM**: WebAssembly modules for portability
- **gRPC Plugins**: Language-agnostic over gRPC

[Plugin Development Guide →](../plugins/introduction.md)

## Communication Patterns

### API Server ↔ Workers

**Polling Model** (Current):
- Workers poll API server for jobs
- Simple, reliable, firewall-friendly
- Configurable poll interval

**Push Model** (Future):
- API server pushes jobs via gRPC streams
- Lower latency
- Requires bidirectional connectivity

### API Server ↔ Database

- Connection pooling (max 50 connections per instance)
- Read replicas for query scaling
- Write operations to primary
- Prepared statements for performance

### Workers ↔ Artifact Storage

- Direct upload to MinIO/S3
- Presigned URLs for security
- Multipart upload for large files
- Checksum validation

## Data Flow

### Build Execution Flow

```mermaid
sequenceDiagram
    participant User
    participant API as API Server
    participant DB as PostgreSQL
    participant Worker
    participant Storage as MinIO/S3
    
    User->>API: Trigger Job
    API->>DB: Create Build Record
    API->>DB: Mark as PENDING
    
    Worker->>API: Poll for Jobs
    API->>DB: Assign Build to Worker
    API-->>Worker: Return Job Details
    
    Worker->>Worker: Clone Source Code
    Worker->>Worker: Execute Build
    Worker->>API: Stream Logs (WebSocket)
    
    Worker->>Storage: Upload Artifacts
    Storage-->>Worker: Confirm Upload
    
    Worker->>API: Report Completion
    API->>DB: Update Build Status
    API-->>User: Notification (optional)
```

## Scalability Considerations

### API Server Scaling

- **Horizontal Scaling**: Add more instances behind load balancer
- **Stateless Design**: No session state, all data in DB
- **Caching**: Redis for hot data (job definitions, worker status)
- **Rate Limiting**: Prevent abuse and overload
- **Auto-scaling**: Kubernetes HPA based on CPU/memory

### Worker Scaling

- **On-Demand Workers**: Provision based on queue depth
- **Spot Instances**: Cost optimization with EC2 spot
- **Multiple Pools**: Different worker types (build, test, deploy)
- **Auto-scaling Groups**: AWS ASG, GCP MIG, K8s Deployments

### Database Scaling

- **Read Replicas**: Separate read and write traffic
- **Connection Pooling**: Efficient connection management
- **Partitioning**: Partition large tables (builds, logs) by date
- **Archival**: Move old data to cold storage

## High Availability

### API Server HA

- **Multiple Instances**: At least 3 instances in production
- **Health Checks**: Kubernetes liveness/readiness probes
- **Graceful Shutdown**: Drain connections before terminating
- **Load Balancing**: Distribute traffic evenly

### Database HA

- **Primary-Replica**: PostgreSQL streaming replication
- **Automatic Failover**: Patroni or Stolon for HA
- **Backup Strategy**: Daily backups, point-in-time recovery
- **Connection Pooling**: PgBouncer for connection management

### Worker HA

- **Graceful Drain**: Finish current jobs before shutdown
- **Job Reassignment**: Reassign jobs from dead workers
- **Health Checks**: Periodic heartbeat to detect failures

[Deployment Guide →](../deployment/overview.md)

---

**Next**: [API Server Architecture →](api-server.md)
