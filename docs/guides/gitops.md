# GitOps Configuration

Solvyd supports GitOps-based configuration management where all CI/CD configuration is stored in Git and automatically synchronized.

## Why GitOps for CI/CD Configuration?

- **Version Control**: All configuration changes tracked in Git
- **Pull Request Workflow**: Review and approve config changes
- **Audit Trail**: Complete history of who changed what and when
- **Rollback**: Easy rollback to previous configurations
- **Consistency**: Single source of truth for all environments
- **Automation**: Automatic synchronization eliminates manual steps

## Architecture

```mermaid
flowchart LR
    subgraph Git["Git Repository<br/>(solvyd-config)"]
        J[jobs/*.yaml]
        C[credentials/*.yaml]
        P[plugins/*.yaml]
        W[webhooks/*.yaml]
    end
    
    subgraph Solvyd["Solvyd System"]
        GS[GitOps Sync Service]
        V[Validator]
        R[Reconciler]
        DB[(PostgreSQL)]
    end
    
    Git -->|Pull every 60s| GS
    GS --> V
    V -->|Valid| R
    R --> DB
    
    style Git fill:#4A90E2,stroke:#2E5C8A,color:#fff
    style GS fill:#50C878,stroke:#2E7D4E,color:#fff
    style V fill:#F39C12,stroke:#C87F0A,color:#fff
    style R fill:#9B59B6,stroke:#6C3483,color:#fff
    style DB fill:#E74C3C,stroke:#C0392B,color:#fff
```

## Setup

### 1. Create Configuration Repository

```bash
# Create new repository
mkdir solvyd-config
cd solvyd-config
git init

# Create directory structure
mkdir -p jobs credentials plugins webhooks

# Create README
cat > README.md << 'EOF'
# Solvyd Configuration Repository

This repository contains Solvyd CI/CD configuration.

## Structure

- `jobs/` - Job definitions
- `credentials/` - Credential references
- `plugins/` - Plugin configurations
- `webhooks/` - Webhook configurations
EOF

git add .
git commit -m "Initial commit"
git remote add origin https://github.com/yourorg/solvyd-config.git
git push -u origin main
```

### 2. Configure GitOps in Solvyd

**Via Environment Variables:**

```bash
export SOLVYD_GITOPS_ENABLED=true
export SOLVYD_GITOPS_REPO_URL=https://github.com/yourorg/solvyd-config
export SOLVYD_GITOPS_REPO_BRANCH=main
export SOLVYD_GITOPS_REPO_PATH=/
export SOLVYD_GITOPS_SYNC_INTERVAL=60
export SOLVYD_GITOPS_TOKEN=ghp_your_github_token
```

**Via Configuration File** (`/etc/solvyd/config.yaml`):

```yaml
gitops:
  enabled: true
  
  repository:
    url: https://github.com/yourorg/solvyd-config
    branch: main
    path: /
  
  authentication:
    type: token
    token: ${SOLVYD_GITOPS_TOKEN}
  
  sync:
    interval: 60  # seconds
    auto_apply: true
    dry_run: false
    prune: true
```

### 3. Generate GitHub Personal Access Token

1. Go to GitHub → Settings → Developer settings → Personal access tokens
2. Generate new token (classic)
3. Select scopes:
   - `repo` (full control of private repositories)
4. Copy token and save securely
5. Set as environment variable: `export SOLVYD_GITOPS_TOKEN=ghp_...`

## Configuration Files

### Job Configuration

`jobs/backend-api.yaml`:

```yaml
apiVersion: solvyd.dev/v1
kind: Job
metadata:
  name: backend-api
  labels:
    team: platform
    component: api
spec:
  description: Backend REST API service
  
  scm:
    type: github
    url: https://github.com/yourorg/backend-api
    branch: main
    credentials: github-token
  
  triggers:
    - type: webhook
      events: [push, pull_request]
      branch_filter: ^(main|develop)$
    
    - type: cron
      schedule: "0 2 * * *"
      branches: [main]
  
  pipeline:
    stages:
      - name: build
        steps:
          - plugin: maven-build
            config:
              goals: [clean, package]
              jdk_version: "17"
      
      - name: test
        depends_on: [build]
        steps:
          - plugin: maven-test
            config:
              goals: [test]
          - plugin: junit-test-reporter
            config:
              test_results: "target/surefire-reports/*.xml"
      
      - name: security
        depends_on: [test]
        steps:
          - plugin: sonarqube-sast
            config:
              project_key: backend-api
          - plugin: trivy-container-scan
            config:
              image: backend-api:${BUILD_NUMBER}
      
      - name: publish
        depends_on: [security]
        steps:
          - plugin: docker-push
            config:
              registry: ghcr.io
              image: yourorg/backend-api
              tag: ${BUILD_NUMBER}
  
  worker:
    labels:
      os: linux
      arch: amd64
  
  timeout: 30
  max_retries: 2
  enabled: true
```

### Credential Configuration

`credentials/github-token.yaml`:

```yaml
apiVersion: solvyd.dev/v1
kind: Credential
metadata:
  name: github-token
  labels:
    type: scm
    provider: github
spec:
  type: token
  description: GitHub Personal Access Token
  
  # Option 1: Encrypted value (encrypted with Solvyd master key)
  encrypted_value: "AES256:base64encodedvalue"
  
  # Option 2: Reference to external secret manager
  secret_ref:
    provider: aws_secrets_manager
    key: prod/solvyd/github-token
    region: us-east-1
  
  created_by: gitops
```

**Encrypting Secrets:**

```bash
# Use Solvyd CLI to encrypt
solvyd encrypt-credential --value="ghp_your_token_here"
# Output: AES256:dGVzdGVuY3J5cHRlZHZhbHVl...
```

### Plugin Configuration

`plugins/slack-notify.yaml`:

```yaml
apiVersion: solvyd.dev/v1
kind: Plugin
metadata:
  name: slack-notify
spec:
  type: notification
  version: 1.0.0
  binary_path: /opt/solvyd/plugins/slack-notify.so
  
  default_config:
    webhook_url_credential: slack-webhook
    channel: "#builds"
    username: "Solvyd CI"
    icon_emoji: ":robot_face:"
  
  enabled: true
```

### Webhook Configuration

`webhooks/github-backend.yaml`:

```yaml
apiVersion: solvyd.dev/v1
kind: Webhook
metadata:
  name: github-backend
spec:
  job: backend-api
  
  source: github
  events: [push, pull_request]
  
  filters:
    branches: [main, develop]
    paths:
      include: ["src/**", "pom.xml"]
      exclude: ["docs/**", "*.md"]
  
  secret_credential: github-webhook-secret
```

## Synchronization

### Automatic Sync

Solvyd polls the Git repository every 60 seconds (configurable) and:

1. **Detects Changes**: Compares Git commit SHA with last sync
2. **Pulls Updates**: Fetches latest configuration files
3. **Validates**: Validates YAML syntax and schema
4. **Reconciles**: Applies changes to database
5. **Prunes**: Removes resources deleted from Git (if enabled)

### Manual Sync

Trigger sync via API:

```bash
curl -X POST http://localhost:8080/api/v1/gitops/sync
```

### Webhook-Based Sync (Instant)

For instant synchronization, configure GitHub webhook:

1. **GitHub Repository** → Settings → Webhooks → Add webhook
2. **Payload URL**: `https://solvyd.example.com/webhooks/gitops`
3. **Content type**: `application/json`
4. **Secret**: Set webhook secret
5. **Events**: Just the `push` event

Update Solvyd config:

```yaml
gitops:
  webhook:
    enabled: true
    secret_token: ${SOLVYD_GITOPS_WEBHOOK_SECRET}
    path: /webhooks/gitops
```

## Workflow

### 1. Make Configuration Change

```bash
cd solvyd-config

# Edit job configuration
vim jobs/backend-api.yaml

# Commit and push
git add jobs/backend-api.yaml
git commit -m "Update backend-api build config"
git push origin main
```

### 2. Pull Request Review

For production environments, use PR workflow:

```bash
# Create feature branch
git checkout -b update-maven-version

# Make changes
vim jobs/backend-api.yaml

# Commit and push
git add .
git commit -m "Upgrade Maven to 3.9"
git push origin update-maven-version

# Create Pull Request on GitHub
# Team reviews and approves
# Merge to main
```

### 3. Automatic Sync

- Solvyd detects change within 60 seconds
- Validates configuration
- Applies changes to jobs
- Logs sync result

### 4. Verify Changes

```bash
# Check GitOps sync status
curl http://localhost:8080/api/v1/gitops/status

# View sync history
curl http://localhost:8080/api/v1/gitops/sync-history
```

## Configuration Validation

Solvyd validates all configuration files before applying:

### Syntax Validation

- Valid YAML syntax
- Correct apiVersion and kind
- Required fields present

### Schema Validation

- Job references valid plugins
- Credential types are valid
- Pipeline stages have valid dependencies

### Semantic Validation

- Referenced credentials exist
- Referenced plugins are installed
- Webhook configurations are consistent

### Pre-Merge Validation

Validate locally before committing:

```bash
# Install Solvyd CLI
go install github.com/solvyd/solvyd/cli@latest

# Validate configuration
solvyd validate --path=./jobs/backend-api.yaml
```

## Advanced Features

### Multi-Environment Configuration

Use branches for different environments:

```yaml
gitops:
  environments:
    dev:
      branch: develop
      auto_apply: true
    
    staging:
      branch: staging
      auto_apply: true
    
    production:
      branch: main
      auto_apply: false  # Require manual approval
```

### Configuration Templating

Use environment-specific values:

`jobs/backend-api.yaml`:

```yaml
spec:
  environment:
    DATABASE_URL: ${DATABASE_URL}
    API_KEY: ${API_KEY}
```

Set values per environment in `.env` files managed separately.

### Pruning Strategy

Control what happens to resources deleted from Git:

```yaml
gitops:
  sync:
    prune: true  # Delete resources removed from Git
    prune_allowlist:
      - apiVersion: solvyd.dev/v1
        kind: Job
    # Prevent pruning credentials
    prune_denylist:
      - apiVersion: solvyd.dev/v1
        kind: Credential
```

## Monitoring

### GitOps Status API

```bash
curl http://localhost:8080/api/v1/gitops/status
```

Response:

```json
{
  "enabled": true,
  "repository": "https://github.com/yourorg/solvyd-config",
  "branch": "main",
  "last_sync": "2024-01-15T10:30:00Z",
  "last_commit": "a1b2c3d4e5f6",
  "sync_status": "success",
  "resources_synced": {
    "jobs": 15,
    "credentials": 5,
    "plugins": 8,
    "webhooks": 3
  }
}
```

### Grafana Dashboard

Monitor GitOps metrics:

- Sync frequency
- Sync success rate
- Time since last successful sync
- Validation errors

## Troubleshooting

### Sync Failures

**Check logs:**

```bash
# API server logs
tail -f /var/log/solvyd/api-server.log | grep gitops

# Or via API
curl http://localhost:8080/api/v1/gitops/sync-history
```

**Common issues:**

1. **Authentication failure**
   - Verify GitHub token has `repo` scope
   - Check token hasn't expired

2. **Validation errors**
   - Run local validation: `solvyd validate`
   - Check YAML syntax
   - Verify required fields

3. **Git pull failure**
   - Verify repository URL
   - Check network connectivity
   - Verify branch exists

### Forced Resync

Force full reconciliation:

```bash
curl -X POST http://localhost:8080/api/v1/gitops/sync?force=true
```

## Best Practices

### 1. Use Pull Requests

Always use PR workflow for production:
- Require reviews
- Run validation checks in CI
- Test in staging first

### 2. Separate Secrets

Never commit secrets to Git:
- Use encrypted values
- Reference external secret managers
- Use environment variables

### 3. Version Control Everything

Keep all configuration in Git:
- Job definitions
- Plugin configurations
- Webhook setups
- (Not credentials, use references)

### 4. Test Before Merging

Validate changes locally:

```bash
solvyd validate --path=./jobs/
solvyd dry-run --path=./jobs/backend-api.yaml
```

### 5. Monitor Sync Status

Set up alerts for:
- Sync failures
- Validation errors
- Time since last successful sync > 5 minutes

## Next Steps

- [Jobs & Pipelines](jobs-pipelines.md) - Learn job configuration syntax
- [Security Best Practices](../security/best-practices.md) - Secure your GitOps setup
- [Deployment Guide](../deployment/production.md) - Production GitOps configuration

---

**Need help?** See [GitOps Troubleshooting Guide](troubleshooting.md)
