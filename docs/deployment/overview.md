# Deployment Overview

This guide covers deploying Solvyd to production environments.

## Deployment Options

### 1. Docker Compose (Development/Small Teams)

**Best for:**
- Local development
- Small teams (< 10 users)
- Quick prototyping

**Pros:**
- Simple setup
- All-in-one configuration
- Easy to understand

**Cons:**
- Limited scalability
- Single host deployment
- Manual scaling

[Docker Compose Guide →](docker-compose.md)

### 2. Kubernetes (Production/Enterprise)

**Best for:**
- Production deployments
- Large teams
- High availability requirements
- Auto-scaling needs

**Pros:**
- Horizontal scaling
- Self-healing
- Rolling updates
- Resource management

**Cons:**
- Complex setup
- Requires K8s knowledge
- Higher resource overhead

[Kubernetes Guide →](kubernetes.md)

### 3. Manual Installation (Custom Environments)

**Best for:**
- Specific requirements
- Legacy environments
- Learning purposes

**Pros:**
- Full control
- Customizable
- No container overhead

**Cons:**
- Manual maintenance
- Complex scaling
- Manual dependency management

## Architecture Decisions

### API Server Deployment

**Recommended:**
- Minimum 3 instances for HA
- Behind a load balancer
- Stateless design enables horizontal scaling
- Health checks configured

**Example (Kubernetes):**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: solvyd-api-server
spec:
  replicas: 3
  selector:
    matchLabels:
      app: solvyd-api-server
  template:
    metadata:
      labels:
        app: solvyd-api-server
    spec:
      containers:
      - name: api-server
        image: solvyd/api-server:latest
        ports:
        - containerPort: 8080
        env:
        - name: SOLVYD_DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: solvyd-secrets
              key: database-url
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
```

### Database Deployment

**Recommended:**
- PostgreSQL 15+
- Primary-replica setup for HA
- Automated backups
- Connection pooling (PgBouncer)

**Options:**
1. **Managed Services** (Recommended)
   - AWS RDS
   - Google Cloud SQL
   - Azure Database for PostgreSQL

2. **Self-Hosted**
   - PostgreSQL with Patroni for HA
   - Streaming replication
   - Regular backups

### Worker Deployment

**Recommended:**
- Auto-scaling based on queue depth
- Multiple worker pools (different capabilities)
- Graceful shutdown for job completion

**Kubernetes HPA:**

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: solvyd-workers
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: solvyd-workers
  minReplicas: 2
  maxReplicas: 20
  metrics:
  - type: External
    external:
      metric:
        name: solvyd_job_queue_depth
      target:
        type: AverageValue
        averageValue: "5"
```

### Storage Deployment

**For Artifacts:**
- Use S3-compatible storage (S3, MinIO, GCS)
- Enable versioning
- Set lifecycle policies
- Configure access policies

**For Build Logs:**
- Centralized logging (ELK, Loki)
- Retention policies
- Search capabilities

## Networking

### Load Balancing

**API Server:**
```
                Load Balancer
                     |
        +------------+------------+
        |            |            |
    API-1        API-2        API-3
```

**Recommended:**
- Layer 7 (HTTP) load balancer
- Health check endpoint: `/health`
- Sticky sessions: Not required (stateless)
- TLS termination at load balancer

### Service Discovery

**Kubernetes:**
- Use ClusterIP services
- DNS-based service discovery
- No external dependencies

**Docker Swarm:**
- Overlay networks
- Built-in service discovery

**Manual:**
- Consul for service discovery
- HAProxy/nginx for load balancing

### Firewall Rules

**Required Ports:**

| Service | Port | Protocol | Purpose |
|---------|------|----------|---------|
| API Server | 8080 | HTTP/HTTPS | REST API, Web UI |
| API Server | 9090 | HTTP | Metrics (Prometheus) |
| PostgreSQL | 5432 | TCP | Database |
| Redis | 6379 | TCP | Cache |
| Workers | - | - | Outbound only |

## Security

### TLS/SSL

**API Server:**
```yaml
ingress:
  enabled: true
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
  tls:
    - secretName: solvyd-tls
      hosts:
        - solvyd.example.com
```

### Authentication

**Options:**
1. **OAuth2/OIDC** (Recommended)
   - GitHub OAuth
   - Google OAuth
   - Azure AD

2. **LDAP/AD**
   - Enterprise directory integration

3. **SAML**
   - Enterprise SSO

### Secrets Management

**Recommended:**
- HashiCorp Vault
- AWS Secrets Manager
- Google Secret Manager
- Azure Key Vault

**Configuration:**
```yaml
gitops:
  credentials:
    secret_ref:
      provider: vault
      address: https://vault.example.com
      path: secret/solvyd
```

## High Availability

### API Server HA

- **3+ instances** in different availability zones
- **Load balancer** with health checks
- **Database** with replication
- **Redis** with Sentinel or Cluster mode

### Database HA

**PostgreSQL with Patroni:**
```yaml
postgresql:
  patroni:
    enabled: true
    scope: solvyd-ha
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
```

### Zero-Downtime Deployments

**Rolling Updates:**
```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
```

**Health Checks:**
- Liveness probe: Is the service alive?
- Readiness probe: Can it serve traffic?

## Monitoring

### Metrics

**What to monitor:**
- API server: Request rate, latency, errors
- Workers: Utilization, queue depth, job duration
- Database: Connection pool, query performance
- Storage: Disk usage, I/O performance

**Tools:**
- Prometheus for metrics collection
- Grafana for visualization
- Alertmanager for alerts

### Logging

**Centralized Logging:**
- ELK Stack (Elasticsearch, Logstash, Kibana)
- Loki + Grafana
- CloudWatch Logs (AWS)
- Stackdriver (GCP)

**Log Levels:**
- Production: `info`
- Debug: `debug`
- Error tracking: Sentry, Rollbar

### Alerting

**Critical Alerts:**
- API server down
- Database connection failures
- Worker pool exhausted
- Disk space > 90%

**Warning Alerts:**
- High queue depth (> 50 jobs)
- Slow build times (p95 > 10 min)
- Low worker capacity (< 20%)

## Backup & Recovery

### Database Backups

**Automated Backups:**
```bash
# Daily full backup
0 2 * * * pg_dump -U solvyd solvyd | gzip > /backups/solvyd-$(date +\%Y\%m\%d).sql.gz

# Point-in-time recovery (WAL archiving)
archive_mode = on
archive_command = 'cp %p /archive/%f'
```

### Disaster Recovery

**Recovery Plan:**
1. Restore database from backup
2. Redeploy API servers
3. Redeploy workers
4. Verify functionality
5. Resume operations

**RTO/RPO:**
- RTO (Recovery Time Objective): < 1 hour
- RPO (Recovery Point Objective): < 15 minutes

## Scaling Guidelines

### When to Scale API Servers

**Indicators:**
- CPU usage > 70%
- Memory usage > 80%
- Request latency p95 > 1s

**How to scale:**
- Add more replicas
- Increase resource limits
- Optimize database queries

### When to Scale Workers

**Indicators:**
- Queue depth > 10 jobs
- Worker utilization > 80%
- Build wait time > 5 min

**How to scale:**
- Increase worker count
- Add more powerful workers
- Optimize build pipelines

### When to Scale Database

**Indicators:**
- Connection pool exhausted
- Query latency > 100ms
- Disk I/O saturation

**How to scale:**
- Add read replicas
- Upgrade instance size
- Optimize queries/indexes
- Partition large tables

## Cost Optimization

### Cloud Costs

**API Servers:**
- Use auto-scaling
- Right-size instances
- Use spot instances for dev

**Workers:**
- Use spot instances (AWS, GCP)
- Scale to zero when idle
- Use preemptible VMs

**Storage:**
- Set lifecycle policies
- Delete old artifacts
- Use cheaper storage tiers

### Resource Limits

**Kubernetes:**
```yaml
resources:
  requests:
    cpu: 500m
    memory: 1Gi
  limits:
    cpu: 2000m
    memory: 4Gi
```

## Next Steps

- [Docker Compose Deployment →](docker-compose.md)
- [Kubernetes Deployment →](kubernetes.md)
- [Production Setup →](production.md)
- [High Availability →](high-availability.md)
- [Backup & Recovery →](backup-recovery.md)

---

**Need help?** Check the [Deployment Troubleshooting Guide](../guides/troubleshooting.md)
