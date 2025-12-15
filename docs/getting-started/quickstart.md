# Quick Start Guide

Get Solvyd up and running on your local machine in just 5 minutes!

## Prerequisites

Before you begin, ensure you have:

- **Go 1.21+** - For API server and worker agent
- **Node.js 18+** and **npm** - For web UI
- **Docker** - For infrastructure and build isolation
- **PostgreSQL 15+** - Database (or use Docker)
- **Git** - Version control

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/solvyd/solvyd.git
cd solvyd
```

### 2. Start Infrastructure

Start all required services (PostgreSQL, Redis, MinIO, Prometheus, Grafana):

```bash
docker-compose up -d
```

Wait for services to be ready (~10 seconds):

```bash
# Verify all services are running
docker-compose ps
```

You should see:
- `solvyd-postgres` - PostgreSQL database
- `solvyd-redis` - Redis cache
- `solvyd-minio` - S3-compatible storage
- `solvyd-prometheus` - Metrics collection
- `solvyd-grafana` - Metrics visualization

### 3. Initialize Database

Create the database schema and seed with sample data:

```bash
# Create schema
PGPASSWORD=solvyd_dev_password psql -h localhost -U solvyd -d solvyd -f database/schema.sql

# Seed sample data (optional)
PGPASSWORD=solvyd_dev_password psql -h localhost -U solvyd -d solvyd -f database/seed.sql
```

Or use the Makefile:

```bash
cd api-server
make db-migrate
```

### 4. Start API Server

In the first terminal:

```bash
cd api-server
go mod download
go run cmd/server/main.go
```

You should see:

```
INFO Starting Solvyd API Server
INFO Server listening on :8080
INFO Connected to database
INFO Metrics available at /metrics
```

The API server is now running at **http://localhost:8080**

### 5. Start Worker Agent

In a **new terminal**:

```bash
cd worker-agent
go run cmd/agent/main.go --api-server=localhost:8080 --name=worker-local
```

You should see:

```
INFO Worker agent starting
INFO Registered with API server
INFO Listening for jobs
```

### 6. Start Web UI

In a **third terminal**:

```bash
cd web-ui
npm install
npm run dev
```

You should see:

```
VITE ready in 234 ms
Local:   http://localhost:3000/
```

### 7. Access Solvyd

Open your browser and navigate to:

| Service | URL | Credentials |
|---------|-----|-------------|
| **Web UI** | http://localhost:3000 | - |
| **API Server** | http://localhost:8080/api/v1/jobs | - |
| **Metrics** | http://localhost:8080/metrics | - |
| **Grafana** | http://localhost:3001 | admin/admin |
| **MinIO Console** | http://localhost:9001 | solvyd/solvyd_minio_password |

## Create Your First Job

### Via Web UI

1. Navigate to http://localhost:3000
2. Click **"Jobs"** in the sidebar
3. Click **"New Job"** button
4. Fill in the form:
   - **Name**: `hello-world`
   - **SCM URL**: `https://github.com/solvyd/hello-world-example`
   - **Branch**: `main`
   - **Build Type**: Select `Maven`, `npm`, or custom script
5. Click **"Create Job"**

### Via API

```bash
curl -X POST http://localhost:8080/api/v1/jobs \
  -H "Content-Type: application/json" \
  -d '{
    "name": "hello-world",
    "scm_url": "https://github.com/solvyd/hello-world-example",
    "branch": "main",
    "build_config": {
      "type": "maven",
      "goals": ["clean", "package"]
    }
  }'
```

## Trigger Your First Build

### Via Web UI

1. Go to the **Jobs** page
2. Find your `hello-world` job
3. Click the **"Trigger"** button
4. Navigate to **Builds** to watch it run in real-time

### Via API

```bash
curl -X POST http://localhost:8080/api/v1/jobs/1/trigger
```

## Monitor the Build

### View Build Status

1. Open the **Builds** page
2. You'll see your build running with real-time status updates
3. Click on the build to see:
   - Live logs (streaming)
   - Build duration
   - Worker assignment
   - Artifacts (when complete)

### View Metrics

1. Navigate to http://localhost:3001 (Grafana)
2. Login with `admin/admin`
3. Explore dashboards:
   - **Solvyd Overview**: System health, build queue, worker utilization
   - **Build Metrics**: Duration trends, success rate, throughput
   - **Worker Metrics**: CPU, memory, job capacity

## What's Next?

Now that you have Solvyd running, explore these topics:

### 📖 Learn the Basics

- [Installation Guide](installation.md) - Detailed installation options
- [First Pipeline](first-pipeline.md) - Create a multi-stage pipeline
- [Configuration](configuration.md) - Configure API server and workers

### 🎯 Advanced Topics

- [Jobs & Pipelines](../guides/jobs-pipelines.md) - Master job configuration
- [GitOps Configuration](../guides/gitops.md) - Manage config as code
- [Workers](../guides/workers.md) - Scale your worker fleet

### 🔌 Extend Solvyd

- [Plugin Development](../plugins/introduction.md) - Build custom plugins
- [Enterprise Security](../security/overview.md) - Add security scanning

## Troubleshooting

### Database Connection Issues

```bash
# Check PostgreSQL is running
docker ps | grep postgres

# Test connection
PGPASSWORD=solvyd_dev_password psql -h localhost -U solvyd -d solvyd -c "SELECT 1;"
```

**Solution**: Ensure Docker containers are running with `docker-compose ps`

### Worker Not Registering

Check API server logs:

```bash
cd api-server
tail -f logs/solvyd.log
```

Check worker logs:

```bash
cd worker-agent
./solvyd-agent --log-level=debug
```

**Common causes**:
- API server not running on expected port
- Firewall blocking port 8080
- Worker configured with wrong API server address

### API Server Won't Start

```bash
# Check if port 8080 is already in use
lsof -i :8080

# Run with debug logging
cd api-server
go run cmd/server/main.go --log-level=debug
```

### Port Already in Use

If you see "address already in use" errors:

```bash
# Find what's using the port
lsof -i :8080   # API server
lsof -i :3000   # Web UI
lsof -i :5432   # PostgreSQL

# Kill the process or change Solvyd ports in config
```

## Clean Up

To stop all services:

```bash
# Stop infrastructure
docker-compose down

# Optionally remove volumes (deletes all data)
docker-compose down -v
```

## Getting Help

If you're stuck:

- 📖 Check the [Full Installation Guide](installation.md)
- 💬 Ask in [GitHub Discussions](https://github.com/solvyd/solvyd/discussions)
- 🐛 Report issues at [GitHub Issues](https://github.com/solvyd/solvyd/issues)

---

**Next**: [Detailed Installation Guide →](installation.md)
