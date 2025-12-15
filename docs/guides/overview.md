# User Guide Overview

Welcome to the Solvyd User Guide! This guide will help you make the most of Solvyd's features.

## What You'll Learn

This user guide covers:

- **Jobs & Pipelines** - Creating and managing CI/CD jobs
- **Workers** - Managing your worker fleet
- **Artifacts** - Storing and managing build artifacts
- **Deployments** - Deploying applications to environments
- **GitOps Configuration** - Managing configuration as code
- **Monitoring** - Observing your CI/CD system

## Getting Started

If you haven't already, start with:

1. [Quick Start Guide](../getting-started/quickstart.md) - Get Solvyd running in 5 minutes
2. [Installation Guide](../getting-started/installation.md) - Detailed installation options
3. [First Pipeline](../getting-started/first-pipeline.md) - Create your first pipeline

## Core Concepts

### Jobs

A **job** is a reusable CI/CD configuration that defines:
- Source code location (SCM)
- Build steps and tools
- Test execution
- Artifact generation
- Deployment targets

[Learn more →](jobs-pipelines.md)

### Builds

A **build** is a single execution instance of a job. Each build:
- Has a unique ID
- Runs on a specific worker
- Produces logs and artifacts
- Has a status (pending, running, success, failed)

### Workers

**Workers** are agents that execute builds. They:
- Register with the API server
- Report capacity (CPU, memory, concurrent jobs)
- Execute builds in isolation
- Upload artifacts to storage

[Learn more →](workers.md)

### Pipelines

A **pipeline** is a series of stages that run in sequence or parallel:

```mermaid
flowchart LR
    Checkout --> Build
    Build --> Test
    Test --> Security
    Security --> Package
    Package --> Deploy
    
    style Checkout fill:#4A90E2,color:#fff
    style Build fill:#50C878,color:#fff
    style Test fill:#F39C12,color:#fff
    style Security fill:#E74C3C,color:#fff
    style Package fill:#9B59B6,color:#fff
    style Deploy fill:#16A085,color:#fff
```

[Learn more →](jobs-pipelines.md)

### Artifacts

**Artifacts** are files produced by builds:
- JAR/WAR files
- Docker images
- npm packages
- Build reports
- Test results

[Learn more →](artifacts.md)

### Deployments

**Deployments** track application releases:
- Target environment (dev, staging, production)
- Deployed artifact version
- Deployment status
- Rollback capability

[Learn more →](deployments.md)

## Common Workflows

### 1. Create a Job

```yaml
apiVersion: solvyd.dev/v1
kind: Job
metadata:
  name: my-app
spec:
  scm:
    type: github
    url: https://github.com/myorg/my-app
    branch: main
  
  pipeline:
    stages:
      - name: build
        steps:
          - plugin: maven-build
            config:
              goals: [clean, package]
```

### 2. Trigger a Build

**Via Web UI:**
1. Navigate to Jobs page
2. Click "Trigger" on your job

**Via API:**
```bash
curl -X POST http://localhost:8080/api/v1/jobs/1/trigger
```

**Via Git Webhook:**
- Push to repository
- Webhook automatically triggers build

### 3. Monitor Build

**Web UI:**
- Real-time logs
- Build status
- Duration and progress

**API:**
```bash
# Get build status
curl http://localhost:8080/api/v1/builds/123

# Stream logs
curl http://localhost:8080/api/v1/builds/123/logs
```

### 4. Deploy Application

```yaml
- name: deploy
  steps:
    - plugin: kubernetes-deploy
      config:
        namespace: production
        deployment: my-app
        image: my-app:${BUILD_NUMBER}
```

## Best Practices

### Job Configuration

- ✅ Use meaningful job names
- ✅ Add descriptions to jobs
- ✅ Use labels for organization
- ✅ Set appropriate timeouts
- ✅ Configure max retries for flaky tests

### Pipeline Design

- ✅ Fail fast - run quick tests first
- ✅ Parallelize independent stages
- ✅ Use artifacts to pass data between stages
- ✅ Separate build and deployment
- ✅ Add notifications for failures

### Worker Management

- ✅ Scale workers based on queue depth
- ✅ Use labels to target specific workers
- ✅ Monitor worker health
- ✅ Use resource limits (CPU, memory)
- ✅ Clean up old workers

### Artifact Management

- ✅ Tag artifacts with version/commit
- ✅ Set retention policies
- ✅ Use checksums for verification
- ✅ Promote artifacts across environments
- ✅ Store artifacts in reliable storage (S3, GCS)

## Troubleshooting

### Build Failures

**Common causes:**
- Compilation errors
- Test failures
- Network issues
- Resource limits exceeded

**Solutions:**
- Check build logs
- Verify dependencies
- Increase timeouts
- Check worker capacity

### Worker Issues

**Common causes:**
- Worker offline
- Insufficient capacity
- Network connectivity

**Solutions:**
- Check worker heartbeat
- Verify API server connectivity
- Check worker logs
- Restart worker agent

### Performance Issues

**Common causes:**
- Slow builds
- Queue buildup
- Database slow queries

**Solutions:**
- Add more workers
- Optimize build steps
- Use caching
- Scale API servers

## Next Steps

Choose your topic:

- 📋 [Jobs & Pipelines](jobs-pipelines.md) - Learn job configuration
- 🖥️ [Workers](workers.md) - Manage your worker fleet
- 📦 [Artifacts](artifacts.md) - Store and manage artifacts
- 🚀 [Deployments](deployments.md) - Deploy your applications
- 🔄 [GitOps Configuration](gitops.md) - Manage config as code
- 📊 [Monitoring](monitoring.md) - Monitor your CI/CD system

---

**Need help?** Join [GitHub Discussions](https://github.com/solvyd/solvyd/discussions)
