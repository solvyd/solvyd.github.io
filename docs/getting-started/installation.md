# Installation Guide

This guide covers detailed installation options for Solvyd across different environments.

## System Requirements

### Minimum Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **CPU** | 2 cores | 4+ cores |
| **RAM** | 4 GB | 8+ GB |
| **Disk** | 20 GB | 50+ GB SSD |
| **OS** | Linux, macOS, Windows | Linux (Ubuntu 20.04+) |

### Software Dependencies

- **Go** 1.21 or later
- **Node.js** 18 or later
- **PostgreSQL** 15 or later
- **Docker** 20.10 or later (optional but recommended)
- **Git** 2.30 or later

## Installation Methods

### Method 1: Docker Compose (Recommended for Local Development)

This is the fastest way to get started with all components running.

#### Step 1: Clone Repository

```bash
git clone https://github.com/solvyd/solvyd.git
cd solvyd
```

#### Step 2: Start Infrastructure

```bash
docker-compose up -d
```

This starts:
- PostgreSQL 15 (port 5432)
- Redis 7 (port 6379)
- MinIO S3 (ports 9000, 9001)
- Prometheus (port 9091)
- Grafana (port 3001)

#### Step 3: Initialize Database

```bash
make db-migrate
# or manually:
# PGPASSWORD=solvyd_dev_password psql -h localhost -U solvyd -d solvyd -f database/schema.sql
```

#### Step 4: Start API Server

```bash
cd api-server
go mod download
go run cmd/server/main.go
```

#### Step 5: Start Worker

```bash
cd worker-agent
go run cmd/agent/main.go --api-server=localhost:8080
```

#### Step 6: Start Web UI

```bash
cd web-ui
npm install
npm run dev
```

### Method 2: Binary Installation (Production)

For production deployments, build and install binaries.

#### Build API Server

```bash
cd api-server
make build
# Binary at: bin/solvyd-api-server

# Install to system
sudo install -m 755 bin/solvyd-api-server /usr/local/bin/
```

#### Build Worker Agent

```bash
cd worker-agent
go build -o bin/solvyd-agent cmd/agent/main.go

# Install to system
sudo install -m 755 bin/solvyd-agent /usr/local/bin/
```

#### Build Web UI

```bash
cd web-ui
npm install
npm run build
# Static files in: dist/

# Serve with nginx, Apache, or any static file server
```

#### Create systemd Services

**API Server** (`/etc/systemd/system/solvyd-api.service`):

```ini
[Unit]
Description=Solvyd API Server
After=network.target postgresql.service

[Service]
Type=simple
User=solvyd
Group=solvyd
ExecStart=/usr/local/bin/solvyd-api-server
Restart=on-failure
RestartSec=5
EnvironmentFile=/etc/solvyd/api-server.env

[Install]
WantedBy=multi-user.target
```

**Worker Agent** (`/etc/systemd/system/solvyd-worker.service`):

```ini
[Unit]
Description=Solvyd Worker Agent
After=network.target

[Service]
Type=simple
User=solvyd
Group=solvyd
ExecStart=/usr/local/bin/solvyd-agent --api-server=localhost:8080
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Enable and start:

```bash
sudo systemctl enable solvyd-api solvyd-worker
sudo systemctl start solvyd-api solvyd-worker
```

### Method 3: Kubernetes Deployment

For scalable production deployments on Kubernetes.

#### Prerequisites

- Kubernetes cluster 1.24+
- Helm 3.8+
- kubectl configured

#### Install with Helm

```bash
# Add Solvyd Helm repository
helm repo add solvyd https://charts.solvyd.dev
helm repo update

# Install with default values
helm install solvyd solvyd/solvyd

# Or with custom values
helm install solvyd solvyd/solvyd -f values.yaml
```

#### Custom Values Example (`values.yaml`)

```yaml
apiServer:
  replicas: 3
  image:
    repository: solvyd/api-server
    tag: v1.0.0
  resources:
    requests:
      cpu: 500m
      memory: 1Gi
    limits:
      cpu: 2000m
      memory: 4Gi

postgresql:
  enabled: true
  auth:
    database: solvyd
    username: solvyd
  primary:
    persistence:
      size: 50Gi

worker:
  replicas: 5
  autoscaling:
    enabled: true
    minReplicas: 2
    maxReplicas: 20
    targetCPUUtilizationPercentage: 75

ingress:
  enabled: true
  className: nginx
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
  hosts:
    - host: solvyd.example.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: solvyd-tls
      hosts:
        - solvyd.example.com
```

### Method 4: Manual Installation

For custom setups or learning purposes.

#### 1. Install PostgreSQL

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install postgresql-15 postgresql-contrib
sudo systemctl start postgresql
```

**macOS:**
```bash
brew install postgresql@15
brew services start postgresql@15
```

#### 2. Create Database

```bash
sudo -u postgres psql
```

```sql
CREATE DATABASE solvyd;
CREATE USER solvyd WITH PASSWORD 'your-secure-password';
GRANT ALL PRIVILEGES ON DATABASE solvyd TO solvyd;
\q
```

#### 3. Install Redis

**Ubuntu/Debian:**
```bash
sudo apt install redis-server
sudo systemctl start redis
```

**macOS:**
```bash
brew install redis
brew services start redis
```

#### 4. Clone and Build

```bash
git clone https://github.com/solvyd/solvyd.git
cd solvyd

# Build API Server
cd api-server
go build -o bin/solvyd-api-server cmd/server/main.go

# Build Worker Agent
cd ../worker-agent
go build -o bin/solvyd-agent cmd/agent/main.go

# Build Web UI
cd ../web-ui
npm install
npm run build
```

#### 5. Configure API Server

Create `/etc/solvyd/config.yaml`:

```yaml
server:
  port: 8080
  host: 0.0.0.0

database:
  url: postgres://solvyd:your-secure-password@localhost:5432/solvyd
  max_connections: 50

redis:
  addr: localhost:6379
  db: 0

logging:
  level: info
  format: json

metrics:
  enabled: true
  port: 9090
```

## Database Setup

### Initialize Schema

```bash
cd database
PGPASSWORD=your-password psql -h localhost -U solvyd -d solvyd -f schema.sql
```

### Seed Sample Data (Optional)

```bash
PGPASSWORD=your-password psql -h localhost -U solvyd -d solvyd -f seed.sql
```

### Run Migrations

```bash
cd api-server
make db-migrate
```

## Enterprise Features Setup

For enterprise security features (SAST, DAST, container scanning):

```bash
# Start enterprise infrastructure
make enterprise-start

# Build enterprise plugins
make build-enterprise-plugins
```

See [Enterprise Security Guide](../security/overview.md) for details.

## Configuration

### API Server Configuration

Environment variables:

```bash
# Database
export SOLVYD_DATABASE_URL="postgres://solvyd:pass@localhost:5432/solvyd"

# Server
export SOLVYD_PORT=8080
export SOLVYD_LOG_LEVEL=info

# Redis
export SOLVYD_REDIS_ADDR=localhost:6379

# MinIO (Artifact Storage)
export SOLVYD_MINIO_ENDPOINT=localhost:9000
export SOLVYD_MINIO_ACCESS_KEY=solvyd
export SOLVYD_MINIO_SECRET_KEY=solvyd_minio_password
```

### Worker Agent Configuration

Command-line flags:

```bash
./solvyd-agent \
  --api-server=localhost:8080 \
  --name=worker-01 \
  --max-concurrent=4 \
  --isolation=docker \
  --log-level=info
```

## Verification

### Check API Server

```bash
curl http://localhost:8080/health
# Expected: {"status":"ok"}

curl http://localhost:8080/api/v1/jobs
# Expected: Job list (may be empty)
```

### Check Metrics

```bash
curl http://localhost:8080/metrics
# Expected: Prometheus metrics
```

### Check Worker Registration

```bash
curl http://localhost:8080/api/v1/workers
# Expected: List of registered workers
```

## Troubleshooting

### Port Already in Use

```bash
# Find process using port
lsof -i :8080

# Kill process
kill -9 <PID>

# Or change Solvyd port
export SOLVYD_PORT=8081
```

### Database Connection Failed

```bash
# Test PostgreSQL connection
PGPASSWORD=your-password psql -h localhost -U solvyd -d solvyd -c "SELECT 1;"

# Check PostgreSQL is running
sudo systemctl status postgresql
```

### Worker Not Connecting

Check firewall:

```bash
# Allow port 8080
sudo ufw allow 8080
```

Check API server address:

```bash
# Verify API server is accessible
curl http://localhost:8080/health
```

## Next Steps

- [Quick Start Guide](quickstart.md) - Run your first pipeline
- [Configuration Guide](configuration.md) - Detailed configuration options
- [First Pipeline](first-pipeline.md) - Create your first job

---

**Need help?** Join our [GitHub Discussions](https://github.com/solvyd/solvyd/discussions)
