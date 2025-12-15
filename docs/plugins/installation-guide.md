# Plugin Installation Guide

## Overview

Solvyd plugins are **standalone binaries** that users can install **without rebuilding Solvyd**. This is a key architectural advantage - plugins are completely separate from the core system.

## Plugin Architecture

```
┌─────────────────────────────────────────┐
│         Solvyd API Server               │
│  (Pre-built binary - no rebuild needed) │
└──────────────┬──────────────────────────┘
               │
               │ Loads plugins at runtime
               │
       ┌───────┴────────┐
       │                │
┌──────▼─────┐  ┌──────▼─────┐
│  Plugin 1  │  │  Plugin 2  │
│ (binary)   │  │ (binary)   │
└────────────┘  └────────────┘
```

## Plugin Distribution Models

### 1. Official Plugins (Pre-built)

**Location**: `plugin-sdk/plugins/`

These are Solvyd's core plugins:
- `git-scm` - Git SCM integration
- `slack-notify` - Slack notifications
- `sonarqube-sast` - SonarQube code analysis
- `trivy-container-scan` - Container vulnerability scanning
- `owasp-zap-dast` - Dynamic security testing
- `owasp-dependency-check` - Dependency scanning
- `junit-test-reporter` - Test reporting
- `license-compliance` - License compliance

**Installation**: These can be shipped as **pre-built binaries** with Solvyd releases.

```bash
# Built during Solvyd release process
make build-enterprise-plugins

# Creates binaries in ./plugins/
ls plugins/
# sonarqube-sast
# trivy-container-scan
# git-scm
# slack-notify
# ...
```

### 2. User Installation (Runtime)

Users install plugins **without touching Solvyd source code**:

#### Option A: Download Pre-built Binary

```bash
# Download plugin binary
wget https://github.com/solvyd/solvyd-plugin-maven/releases/download/v1.0.0/maven-build

# Make executable
chmod +x maven-build

# Move to plugins directory
sudo mv maven-build /opt/solvyd/plugins/

# Register with Solvyd
curl -X POST http://localhost:8080/api/v1/plugins \
  -H "Content-Type: application/json" \
  -d '{
    "name": "maven-build",
    "type": "build",
    "path": "/opt/solvyd/plugins/maven-build",
    "version": "1.0.0"
  }'
```

#### Option B: Build from Source (For Custom Plugins)

```bash
# Clone plugin repository
git clone https://github.com/user/solvyd-plugin-custom.git
cd solvyd-plugin-custom

# Build plugin binary
go build -o custom-plugin

# Install to plugins directory
sudo cp custom-plugin /opt/solvyd/plugins/

# Register with Solvyd
curl -X POST http://localhost:8080/api/v1/plugins \
  -H "Content-Type: application/json" \
  -d '{
    "name": "custom-plugin",
    "type": "build",
    "path": "/opt/solvyd/plugins/custom-plugin"
  }'
```

#### Option C: GitOps Configuration

```yaml
# solvyd-config/plugins/maven.yaml
apiVersion: solvyd.dev/v1
kind: Plugin
metadata:
  name: maven-build
spec:
  type: build
  version: 1.0.0
  
  # Download from URL
  binary_url: https://github.com/solvyd/plugins/releases/download/v1.0.0/maven-build
  
  # Or local path
  binary_path: /opt/solvyd/plugins/maven-build
  
  # Plugin configuration defaults
  default_config:
    goals: [clean, package]
    jdk_version: "17"
```

Solvyd GitOps will automatically download and install the plugin.

## Plugin Directory Structure

```
/opt/solvyd/
├── bin/
│   └── solvyd-api-server       # Main binary
├── plugins/                     # Plugin binaries
│   ├── git-scm                 # Official plugins
│   ├── slack-notify
│   ├── sonarqube-sast
│   ├── maven-build             # User-installed
│   └── custom-plugin           # Custom plugins
└── config/
    └── config.yaml
```

## Plugin Loading

Solvyd loads plugins at **runtime** (not compile time):

1. **API Server Startup**:
   - Scans `/opt/solvyd/plugins/` directory
   - Loads all plugin binaries
   - Validates plugin interface
   - Registers plugins in database

2. **Job Execution**:
   - Worker requests plugin from API server
   - API server provides plugin binary or download URL
   - Worker downloads/caches plugin locally
   - Worker executes plugin with job context

## Creating a Custom Plugin

### Step 1: Create Plugin Project

```bash
mkdir solvyd-plugin-myapp
cd solvyd-plugin-myapp
go mod init github.com/myorg/solvyd-plugin-myapp

# Add SDK dependency
go get github.com/solvyd/solvyd/plugin-sdk/pkg/sdk
```

### Step 2: Implement Plugin

```go
// main.go
package main

import "github.com/solvyd/solvyd/plugin-sdk/pkg/sdk"

type MyPlugin struct {
    config map[string]interface{}
}

func (p *MyPlugin) Name() string { return "myapp-build" }
func (p *MyPlugin) Version() string { return "1.0.0" }
func (p *MyPlugin) Type() string { return "build" }

func (p *MyPlugin) Initialize(config map[string]interface{}) error {
    p.config = config
    return nil
}

func (p *MyPlugin) Execute(ctx *sdk.ExecutionContext) (*sdk.Result, error) {
    // Your build logic here
    return &sdk.Result{Success: true}, nil
}

func (p *MyPlugin) Cleanup() error { return nil }

var Plugin MyPlugin
```

### Step 3: Build Plugin

```bash
# Build for Linux
GOOS=linux GOARCH=amd64 go build -o myapp-build-linux

# Build for macOS
GOOS=darwin GOARCH=arm64 go build -o myapp-build-darwin

# Build for Windows
GOOS=windows GOARCH=amd64 go build -o myapp-build-windows.exe
```

### Step 4: Distribute Plugin

**Option 1: GitHub Releases**

```bash
# Create release on GitHub
gh release create v1.0.0 \
  myapp-build-linux \
  myapp-build-darwin \
  myapp-build-windows.exe
```

**Option 2: Container Registry**

```dockerfile
FROM scratch
COPY myapp-build /plugin
ENTRYPOINT ["/plugin"]
```

```bash
docker build -t myorg/solvyd-plugin-myapp:1.0.0 .
docker push myorg/solvyd-plugin-myapp:1.0.0
```

## Plugin Discovery & Marketplace (Future)

### Planned Features:

1. **Plugin Registry**
   ```bash
   # Search for plugins
   solvyd plugin search maven
   
   # Install plugin
   solvyd plugin install maven-build
   
   # List installed plugins
   solvyd plugin list
   ```

2. **Plugin Marketplace** (Web UI)
   - Browse available plugins
   - View plugin ratings/reviews
   - One-click installation
   - Automatic updates

3. **Plugin Verification**
   - Signed plugins (GPG signatures)
   - Checksum verification
   - Security scanning

## Security Considerations

### Plugin Sandboxing

Plugins run in isolated environments:

```yaml
# Plugin security policy
plugins:
  security:
    # Restrict file system access
    allowed_paths:
      - /tmp
      - /var/solvyd/workspace
    
    # Restrict network access
    allowed_hosts:
      - github.com
      - api.myservice.com
    
    # Resource limits
    limits:
      memory: 512Mi
      cpu: 500m
```

### Plugin Permissions

```yaml
# Plugin manifest
apiVersion: solvyd.dev/v1
kind: Plugin
metadata:
  name: s3-artifact
spec:
  permissions:
    - network.egress  # Can make outbound network calls
    - filesystem.write  # Can write files
  capabilities:
    - AWS_CREDENTIALS  # Requires AWS credentials
```

## Summary

### ✅ Users Do NOT Need to Rebuild Solvyd

Plugins are **completely independent**:
- Users download/install plugin binaries
- Solvyd loads plugins at runtime
- No source code modification needed
- No Solvyd recompilation required

### ✅ Plugin Distribution

**Official Plugins**: Pre-built binaries shipped with Solvyd releases

**Third-Party Plugins**: 
- GitHub releases
- Container registries
- Plugin marketplace (future)

### ✅ Installation Methods

1. Download binary → Install to `/opt/solvyd/plugins/`
2. Register via API or GitOps
3. Use immediately in jobs

This architecture ensures **maximum flexibility** without requiring users to touch Solvyd's source code!
