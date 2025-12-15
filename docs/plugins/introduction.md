# Plugin Development Introduction

Welcome to Solvyd plugin development! This guide will help you create custom plugins to extend Solvyd's capabilities.

## What are Solvyd Plugins?

Plugins are modular, reusable components that extend Solvyd's functionality. They are compiled binaries (not JVM-based like Jenkins plugins), providing:

- **Native Performance**: No JVM overhead, compiled to machine code
- **Hot-Reloadable**: Update plugins without restarting API server
- **Sandboxed Execution**: Isolated plugin runtime for security
- **Language Flexibility**: Write in Go, or use gRPC for any language

## Plugin Types

Solvyd supports 7 plugin categories:

### 1. SCM Plugins
**Purpose**: Source code management integration

**Examples**:
- Git (clone repositories)
- GitHub (PR triggers, status updates)
- GitLab (merge request integration)
- Bitbucket (webhook handling)
- SVN (Subversion support)

### 2. Build Plugins
**Purpose**: Build tool integration

**Examples**:
- Maven (Java builds)
- Gradle (Java/Kotlin/Android)
- npm (JavaScript/TypeScript)
- Go build
- Python setuptools/poetry
- Cargo (Rust)
- Make

### 3. Test Plugins
**Purpose**: Test execution and reporting

**Examples**:
- JUnit (Java tests)
- pytest (Python tests)
- Jest (JavaScript tests)
- Go test
- Cucumber (BDD)
- Coverage reporters

### 4. Artifact Plugins
**Purpose**: Artifact storage and retrieval

**Examples**:
- AWS S3
- Google Cloud Storage
- Azure Blob Storage
- Artifactory
- Nexus Repository
- Local filesystem

### 5. Notification Plugins
**Purpose**: Build notifications

**Examples**:
- Slack
- Microsoft Teams
- Email (SMTP)
- PagerDuty
- Webhooks
- Discord

### 6. Deployment Plugins
**Purpose**: Deployment to target environments

**Examples**:
- Kubernetes
- Docker Swarm
- SSH deployment
- ArgoCD integration
- Spinnaker integration
- AWS ECS/Fargate

### 7. Security Plugins
**Purpose**: Security scanning and compliance

**Examples**:
- SonarQube (SAST)
- Trivy (container scanning)
- OWASP ZAP (DAST)
- Snyk (dependency scanning)
- License compliance

[See all enterprise security plugins →](../security/overview.md)

## Plugin Architecture

### Plugin Interface

All plugins implement this Go interface:

```go
package sdk

type Plugin interface {
    // Name returns the plugin identifier
    Name() string
    
    // Version returns the plugin version (semantic versioning)
    Version() string
    
    // Type returns the plugin type (scm, build, test, etc.)
    Type() string
    
    // Initialize is called once when plugin is loaded
    Initialize(config map[string]interface{}) error
    
    // Execute is called for each plugin invocation
    Execute(context *ExecutionContext) (*Result, error)
    
    // Cleanup is called after execution completes
    Cleanup() error
}
```

### Execution Context

Plugins receive context about the current build:

```go
type ExecutionContext struct {
    BuildID       string                 // Unique build ID
    JobID         string                 // Job ID
    WorkDir       string                 // Working directory
    EnvVars       map[string]string      // Environment variables
    Parameters    map[string]interface{} // Plugin configuration
    Secrets       map[string]string      // Secret values (credentials)
    Logger        Logger                 // Structured logger
}
```

### Plugin Result

Plugins return execution results:

```go
type Result struct {
    Success      bool                   // Execution success/failure
    ExitCode     int                    // Exit code (0 = success)
    ErrorMessage string                 // Error message if failed
    Output       string                 // Plugin output/logs
    Artifacts    []Artifact             // Produced artifacts
    Metadata     map[string]interface{} // Additional metadata
}
```

## Quick Start: Your First Plugin

Let's create a simple "Hello World" notification plugin.

### Step 1: Project Setup

```bash
mkdir solvyd-hello-plugin
cd solvyd-hello-plugin
go mod init github.com/yourname/solvyd-hello-plugin
```

### Step 2: Add SDK Dependency

```bash
go get github.com/solvyd/solvyd/plugin-sdk/pkg/sdk
```

### Step 3: Implement Plugin

Create `main.go`:

```go
package main

import (
    "fmt"
    "github.com/solvyd/solvyd/plugin-sdk/pkg/sdk"
)

type HelloPlugin struct {
    message string
}

func (p *HelloPlugin) Name() string {
    return "hello-world"
}

func (p *HelloPlugin) Version() string {
    return "1.0.0"
}

func (p *HelloPlugin) Type() string {
    return "notification"
}

func (p *HelloPlugin) Initialize(config map[string]interface{}) error {
    // Get configuration value with default
    if msg, ok := config["message"].(string); ok {
        p.message = msg
    } else {
        p.message = "Hello from Solvyd!"
    }
    return nil
}

func (p *HelloPlugin) Execute(ctx *sdk.ExecutionContext) (*sdk.Result, error) {
    // Log message
    ctx.Logger.Info(p.message)
    
    // Print to output
    output := fmt.Sprintf("Build %s: %s\n", ctx.BuildID, p.message)
    
    return &sdk.Result{
        Success:  true,
        ExitCode: 0,
        Output:   output,
    }, nil
}

func (p *HelloPlugin) Cleanup() error {
    return nil
}

// Export the plugin
var Plugin HelloPlugin
```

### Step 4: Build Plugin

```bash
# Build as Go plugin (.so)
go build -buildmode=plugin -o hello-world.so

# Or build as standalone binary
go build -o hello-world
```

### Step 5: Install Plugin

```bash
# Copy to Solvyd plugins directory
cp hello-world.so /opt/solvyd/plugins/

# Or add to plugin registry
curl -X POST http://localhost:8080/api/v1/plugins \
  -H "Content-Type: application/json" \
  -d '{
    "name": "hello-world",
    "type": "notification",
    "path": "/opt/solvyd/plugins/hello-world.so"
  }'
```

### Step 6: Use in Job

```yaml
apiVersion: solvyd.dev/v1
kind: Job
metadata:
  name: test-job
spec:
  pipeline:
    stages:
      - name: notify
        steps:
          - plugin: hello-world
            config:
              message: "Build completed successfully!"
```

## Plugin Development Workflow

### 1. Design Phase

- Identify plugin purpose and type
- Define configuration schema
- Plan error handling

### 2. Implementation Phase

```bash
# Create project
mkdir my-plugin && cd my-plugin
go mod init github.com/yourname/my-plugin

# Install dependencies
go get github.com/solvyd/solvyd/plugin-sdk/pkg/sdk

# Implement plugin
# (write your code)

# Build
go build -buildmode=plugin -o my-plugin.so
```

### 3. Testing Phase

```go
func TestMyPlugin(t *testing.T) {
    plugin := &MyPlugin{}
    
    // Test initialization
    err := plugin.Initialize(map[string]interface{}{
        "config_key": "value",
    })
    assert.NoError(t, err)
    
    // Test execution
    ctx := &sdk.ExecutionContext{
        BuildID: "test-123",
        WorkDir: "/tmp/test",
    }
    
    result, err := plugin.Execute(ctx)
    assert.NoError(t, err)
    assert.True(t, result.Success)
}
```

### 4. Deployment Phase

```bash
# Copy to plugins directory
cp my-plugin.so /opt/solvyd/plugins/

# Register with API
# (see Plugin SDK documentation)

# Test in real job
```

## Best Practices

### 1. Error Handling

Always return meaningful errors:

```go
func (p *MyPlugin) Execute(ctx *sdk.ExecutionContext) (*sdk.Result, error) {
    if err := p.validate(ctx); err != nil {
        return &sdk.Result{
            Success: false,
            ErrorMessage: fmt.Sprintf("validation failed: %v", err),
        }, nil
    }
    // ... rest of execution
}
```

### 2. Logging

Use structured logging:

```go
ctx.Logger.Info("Starting build", map[string]interface{}{
    "job_id": ctx.JobID,
    "commit": ctx.EnvVars["GIT_COMMIT"],
})

ctx.Logger.Error("Build failed", map[string]interface{}{
    "error": err.Error(),
    "duration": duration,
})
```

### 3. Secrets Handling

Never log secrets:

```go
// ❌ BAD
ctx.Logger.Info("Token: " + ctx.Secrets["api_token"])

// ✅ GOOD
ctx.Logger.Info("Authenticating with API")
token := ctx.Secrets["api_token"]
// Use token without logging
```

### 4. Configuration Validation

Validate configuration in `Initialize()`:

```go
func (p *MyPlugin) Initialize(config map[string]interface{}) error {
    // Required fields
    apiURL, ok := config["api_url"].(string)
    if !ok || apiURL == "" {
        return fmt.Errorf("api_url is required")
    }
    
    // Optional with defaults
    timeout := 30
    if t, ok := config["timeout"].(int); ok {
        timeout = t
    }
    
    p.apiURL = apiURL
    p.timeout = time.Duration(timeout) * time.Second
    return nil
}
```

### 5. Cleanup Resources

Always clean up in `Cleanup()`:

```go
func (p *MyPlugin) Cleanup() error {
    if p.httpClient != nil {
        p.httpClient.CloseIdleConnections()
    }
    if p.tempFile != nil {
        os.Remove(p.tempFile.Name())
    }
    return nil
}
```

### 6. Versioning

Follow semantic versioning:

```go
func (p *MyPlugin) Version() string {
    return "1.2.3"  // MAJOR.MINOR.PATCH
}
```

- **MAJOR**: Breaking API changes
- **MINOR**: New features (backward compatible)
- **PATCH**: Bug fixes

## Examples

### SCM Plugin Example

```go
type GitPlugin struct {
    repoURL string
    branch  string
}

func (p *GitPlugin) Execute(ctx *sdk.ExecutionContext) (*sdk.Result, error) {
    // Clone repository
    cmd := exec.Command("git", "clone", 
        "--branch", p.branch,
        "--depth", "1",
        p.repoURL,
        ctx.WorkDir)
    
    output, err := cmd.CombinedOutput()
    if err != nil {
        return &sdk.Result{
            Success: false,
            ErrorMessage: string(output),
        }, nil
    }
    
    return &sdk.Result{
        Success: true,
        Output: "Repository cloned successfully",
    }, nil
}
```

### Artifact Plugin Example

```go
type S3Plugin struct {
    bucket string
    s3Client *s3.Client
}

func (p *S3Plugin) Execute(ctx *sdk.ExecutionContext) (*sdk.Result, error) {
    // Upload artifact to S3
    file, err := os.Open(filepath.Join(ctx.WorkDir, "artifact.jar"))
    if err != nil {
        return &sdk.Result{Success: false}, err
    }
    defer file.Close()
    
    key := fmt.Sprintf("builds/%s/artifact.jar", ctx.BuildID)
    _, err = p.s3Client.PutObject(context.TODO(), &s3.PutObjectInput{
        Bucket: &p.bucket,
        Key:    &key,
        Body:   file,
    })
    
    if err != nil {
        return &sdk.Result{Success: false}, err
    }
    
    return &sdk.Result{
        Success: true,
        Artifacts: []sdk.Artifact{{
            Name: "artifact.jar",
            Path: key,
            StorageType: "s3",
        }},
    }, nil
}
```

## Next Steps

- [Plugin SDK Reference](sdk.md) - Detailed SDK documentation
- [Creating Plugins](creating-plugins.md) - Step-by-step plugin creation
- [Plugin Examples](examples.md) - Real-world plugin implementations
- [Enterprise Plugins](enterprise-plugins.md) - Security plugin examples

---

**Ready to build?** Check out the [Plugin SDK documentation →](sdk.md)
