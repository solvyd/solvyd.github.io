# Solvyd API Reference - Implemented Endpoints

## Worker Management

### Register Worker
```http
POST /api/v1/workers/register
Content-Type: application/json

{
  "name": "worker-1",
  "hostname": "worker-node-1",
  "ip_address": "10.0.1.100",
  "max_concurrent_builds": 5,
  "cpu_cores": 8,
  "memory_mb": 16384,
  "labels": {
    "environment": "production",
    "region": "us-west-2"
  },
  "capabilities": {
    "docker": true,
    "kubernetes": false
  },
  "agent_version": "1.0.0"
}
```

**Response** (200 OK):
```json
{
  "worker_id": "550e8400-e29b-41d4-a716-446655440000",
  "message": "Worker registered successfully",
  "registered_at": "2024-01-15T10:30:00Z"
}
```

**Notes**:
- Uses `ON CONFLICT (name) DO UPDATE` to handle re-registration
- Returns existing worker ID if worker name already exists
- Updates all fields on re-registration

---

### Send Heartbeat
```http
POST /api/v1/workers/{worker_id}/heartbeat
Content-Type: application/json

{
  "current_builds": 2,
  "health_status": "healthy"
}
```

**Response** (200 OK):
```json
{
  "status": "ok",
  "queued_builds": 1,
  "running_builds": 2,
  "has_work": true
}
```

**Notes**:
- Should be called every 30 seconds
- Updates `last_heartbeat` timestamp in database
- Returns `has_work=true` if there are pending builds for this worker
- Worker should trigger immediate polling when `has_work=true`

---

### List Workers
```http
GET /api/v1/workers?status=online
```

**Response** (200 OK):
```json
[
  {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "worker-1",
    "hostname": "worker-node-1",
    "ip_address": "10.0.1.100",
    "status": "online",
    "current_builds": 2,
    "max_concurrent_builds": 5,
    "last_heartbeat": "2024-01-15T10:30:00Z",
    "registered_at": "2024-01-15T08:00:00Z"
  }
]
```

---

### Get Worker Details
```http
GET /api/v1/workers/{worker_id}
```

**Response** (200 OK):
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "worker-1",
  "hostname": "worker-node-1",
  "ip_address": "10.0.1.100",
  "status": "online",
  "current_builds": 2,
  "max_concurrent_builds": 5,
  "cpu_cores": 8,
  "memory_mb": 16384,
  "labels": {
    "environment": "production"
  },
  "capabilities": {
    "docker": true
  },
  "last_heartbeat": "2024-01-15T10:30:00Z",
  "registered_at": "2024-01-15T08:00:00Z"
}
```

---

## Build Management

### Get Worker Builds
**Used by workers to fetch assigned builds**

```http
GET /api/v1/workers/{worker_id}/builds
```

**Response** (200 OK):
```json
[
  {
    "id": "660e8400-e29b-41d4-a716-446655440001",
    "job_id": "770e8400-e29b-41d4-a716-446655440002",
    "job_name": "backend-api-build",
    "build_number": 42,
    "status": "queued",
    "queued_at": "2024-01-15T10:25:00Z",
    "commit_sha": "abc123def456",
    "branch": "main",
    "triggered_by": "webhook:github",
    "build_config": {
      "image": "golang:1.24",
      "commands": [
        "go build -o app",
        "go test ./..."
      ],
      "artifacts": "dist/*.tar.gz"
    },
    "scm_url": "https://github.com/example/backend-api.git",
    "scm_type": "git"
  }
]
```

**Notes**:
- Returns builds WHERE `worker_id = {id}` AND `status = 'queued'`
- Limited to 10 builds per request
- Ordered by `queued_at` ASC (oldest first)

---

### Update Build Status
**Used by workers to report build progress**

```http
PUT /api/v1/builds/{build_id}/status
Content-Type: application/json

{
  "status": "running",
  "started_at": "2024-01-15T10:30:00Z"
}
```

**Response** (200 OK):
```json
{
  "message": "Build status updated successfully",
  "build_id": "660e8400-e29b-41d4-a716-446655440001",
  "status": "running"
}
```

**Valid Status Values**:
- `queued` - Build is waiting to be picked up
- `running` - Build is currently executing
- `success` - Build completed successfully
- `failure` - Build failed
- `cancelled` - Build was cancelled

**Optional Fields**:
```json
{
  "status": "success",
  "started_at": "2024-01-15T10:30:00Z",
  "completed_at": "2024-01-15T10:35:00Z",
  "duration_seconds": 300,
  "exit_code": 0
}
```

```json
{
  "status": "failure",
  "started_at": "2024-01-15T10:30:00Z",
  "completed_at": "2024-01-15T10:32:00Z",
  "duration_seconds": 120,
  "exit_code": 1,
  "error_message": "Compilation failed: undefined reference to 'main'"
}
```

---

### List Builds
```http
GET /api/v1/builds?job_id={job_id}&status=running&limit=50
```

**Response** (200 OK):
```json
[
  {
    "id": "660e8400-e29b-41d4-a716-446655440001",
    "job_id": "770e8400-e29b-41d4-a716-446655440002",
    "job_name": "backend-api-build",
    "build_number": 42,
    "status": "running",
    "queued_at": "2024-01-15T10:25:00Z",
    "started_at": "2024-01-15T10:30:00Z",
    "worker_id": "550e8400-e29b-41d4-a716-446655440000",
    "commit_sha": "abc123def456",
    "branch": "main",
    "triggered_by": "webhook:github"
  }
]
```

---

### Get Build Details
```http
GET /api/v1/builds/{build_id}
```

**Response** (200 OK):
```json
{
  "id": "660e8400-e29b-41d4-a716-446655440001",
  "job_id": "770e8400-e29b-41d4-a716-446655440002",
  "job_name": "backend-api-build",
  "build_number": 42,
  "status": "success",
  "queued_at": "2024-01-15T10:25:00Z",
  "started_at": "2024-01-15T10:30:00Z",
  "completed_at": "2024-01-15T10:35:00Z",
  "duration_seconds": 300,
  "worker_id": "550e8400-e29b-41d4-a716-446655440000",
  "commit_sha": "abc123def456",
  "commit_message": "Add new feature",
  "author": "john.doe@example.com",
  "branch": "main",
  "triggered_by": "webhook:github",
  "exit_code": 0,
  "artifact_count": 3
}
```

---

## Job Management

### List Jobs
```http
GET /api/v1/jobs
```

### Get Job
```http
GET /api/v1/jobs/{job_id}
```

### Create Job
```http
POST /api/v1/jobs
Content-Type: application/json

{
  "name": "backend-api-build",
  "description": "Build and test backend API",
  "scm_type": "git",
  "scm_url": "https://github.com/example/backend-api.git",
  "scm_branch": "main",
  "build_config": {
    "image": "golang:1.24",
    "commands": [
      "go mod download",
      "go build -o app",
      "go test ./..."
    ],
    "artifacts": "dist/*.tar.gz"
  },
  "enabled": true,
  "timeout_minutes": 30
}
```

---

## Build Config Format

The `build_config` field in jobs and builds supports:

```json
{
  "image": "golang:1.24",
  "commands": [
    "npm install",
    "npm run build",
    "npm test"
  ],
  "artifacts": "dist/*",
  "environment": {
    "NODE_ENV": "production"
  }
}
```

**Supported Fields**:
- `image` (string): Docker image to use (default: `ubuntu:22.04`)
- `commands` (array): Shell commands to execute sequentially
- `artifacts` (string): Glob pattern for artifacts to collect
- `environment` (object): Environment variables to inject

**Examples**:

**Go Project**:
```json
{
  "image": "golang:1.24",
  "commands": [
    "go mod download",
    "go build -o app ./cmd/server",
    "go test -v ./..."
  ],
  "artifacts": "app"
}
```

**Node.js Project**:
```json
{
  "image": "node:20",
  "commands": [
    "npm ci",
    "npm run build",
    "npm test"
  ],
  "artifacts": "dist/**/*.js"
}
```

**Python Project**:
```json
{
  "image": "python:3.11",
  "commands": [
    "pip install -r requirements.txt",
    "pytest",
    "python setup.py sdist bdist_wheel"
  ],
  "artifacts": "dist/*.whl"
}
```

**Multi-stage Build**:
```json
{
  "image": "ubuntu:22.04",
  "commands": [
    "apt-get update && apt-get install -y build-essential",
    "make clean",
    "make all",
    "make test",
    "make package"
  ],
  "artifacts": "build/*.tar.gz"
}
```

---

## Worker Build Execution Flow

1. **Worker polls for builds**:
   ```
   GET /api/v1/workers/{worker_id}/builds
   ```

2. **Worker updates status to running**:
   ```
   PUT /api/v1/builds/{build_id}/status
   {"status": "running", "started_at": "..."}
   ```

3. **Worker executes build**:
   - Clone repository
   - Run Docker container
   - Execute commands
   - Collect artifacts

4. **Worker reports completion**:
   ```
   PUT /api/v1/builds/{build_id}/status
   {
     "status": "success",
     "completed_at": "...",
     "duration_seconds": 300,
     "exit_code": 0
   }
   ```

---

## Error Responses

All endpoints return standard error format:

**400 Bad Request**:
```json
{
  "error": "Invalid request body",
  "details": "missing required field: name"
}
```

**404 Not Found**:
```json
{
  "error": "Build not found",
  "details": "No build with id: 660e8400-e29b-41d4-a716-446655440001"
}
```

**500 Internal Server Error**:
```json
{
  "error": "Failed to fetch builds",
  "details": "database connection error"
}
```

---

## Authentication

**Status**: Not yet implemented

**Planned**:
- JWT tokens for API access
- API keys for worker registration
- OAuth2 for web UI login

**Current**: All endpoints are unauthenticated (development only)

---

## Rate Limiting

**Status**: Not yet implemented

**Planned**:
- Heartbeat: 1 request per 30 seconds per worker
- Build polling: 1 request per 5 seconds per worker
- General API: 100 requests per minute per user

---

## WebSocket API

**Status**: Not yet implemented

**Planned**:
```
ws://api.solvyd.io/ws

# Subscribe to build logs
{"action": "subscribe", "build_id": "..."}

# Receive log lines
{"type": "log", "build_id": "...", "line": "Building..."}

# Build status updates
{"type": "status", "build_id": "...", "status": "success"}
```

---

**Last Updated**: Current session
**API Version**: v1 (in development)
