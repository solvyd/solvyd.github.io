# Plugin Architecture Summary

## Changes Made

### ✅ 1. Directory Renamed: `examples/` → `plugins/`

**Why**: The directory contained **core/official plugins**, not example code.

**Changed**:
```
plugin-sdk/
├── examples/  ❌ MISLEADING NAME
├── plugins/   ✅ CORRECT NAME
```

**Updated**:
- All plugin module paths (`go.mod` files)
- README.md references
- Makefile.enterprise build targets

### ✅ 2. Plugin Installation - No Rebuild Required!

**Key Point**: Users **DO NOT** need to rebuild Solvyd to install plugins.

## Plugin Architecture

### Core Principles

1. **Plugins are standalone binaries** - Separate from Solvyd core
2. **Runtime loading** - Loaded at server startup, not compile time
3. **No source code modification** - Users never touch Solvyd source
4. **Binary distribution** - Distributed as pre-compiled binaries

### Plugin Types

```
┌─────────────────────────────────────┐
│      Official Plugins               │
│  (plugin-sdk/plugins/)              │
│  - Shipped with Solvyd releases     │
│  - Pre-built binaries               │
│  - Core functionality               │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│     Third-Party Plugins             │
│  - User/community created           │
│  - Distributed separately           │
│  - Installed at runtime             │
└─────────────────────────────────────┘
```

### Official Plugins (Core)

Located in `plugin-sdk/plugins/`:

**SCM**: `git-scm`  
**Notifications**: `slack-notify`  
**Security**: 
- `sonarqube-sast` (SAST)
- `trivy-container-scan` (Container scanning)
- `owasp-zap-dast` (DAST)
- `owasp-dependency-check` (Dependency scanning)
- `license-compliance` (License compliance)

**Testing**: `junit-test-reporter`

## User Installation Workflow

### Option 1: Download Pre-built Binary

```bash
# Download plugin
wget https://github.com/vendor/plugin/releases/download/v1.0.0/my-plugin

# Install
chmod +x my-plugin
sudo mv my-plugin /opt/solvyd/plugins/

# Register (API or GitOps)
curl -X POST http://localhost:8080/api/v1/plugins \
  -d '{"name": "my-plugin", "path": "/opt/solvyd/plugins/my-plugin"}'
```

### Option 2: GitOps Configuration

```yaml
# solvyd-config/plugins/my-plugin.yaml
apiVersion: solvyd.dev/v1
kind: Plugin
metadata:
  name: my-plugin
spec:
  type: build
  binary_url: https://releases.example.com/my-plugin-v1.0.0
  version: 1.0.0
```

Solvyd automatically downloads and registers the plugin.

### Option 3: Build Custom Plugin

```bash
# User creates their own plugin
git clone https://github.com/myorg/my-custom-plugin
cd my-custom-plugin

# Build
go build -o my-custom-plugin

# Install
sudo cp my-custom-plugin /opt/solvyd/plugins/
```

## Plugin Distribution

### For Plugin Developers

**Build for multiple platforms**:
```bash
GOOS=linux GOARCH=amd64 go build -o plugin-linux
GOOS=darwin GOARCH=arm64 go build -o plugin-darwin
GOOS=windows GOARCH=amd64 go build -o plugin-windows.exe
```

**Distribute via**:
- GitHub Releases
- Container registries
- Plugin marketplace (future)
- Direct download

### For Solvyd Official Plugins

**Built during release**:
```bash
make build-enterprise-plugins
# Creates binaries in ./plugins/
```

**Distributed with Solvyd**:
- Included in release packages
- Pre-installed in `/opt/solvyd/plugins/`
- Ready to use out-of-the-box

## Runtime Plugin Loading

```
Solvyd API Server Startup:
1. Scan /opt/solvyd/plugins/
2. Load all plugin binaries
3. Validate plugin interface
4. Register in database
5. Make available to jobs

Job Execution:
1. Job references plugin
2. Worker requests plugin
3. API server provides binary/URL
4. Worker downloads/caches plugin
5. Worker executes plugin
```

## Benefits

### ✅ For Users
- No Solvyd recompilation needed
- Easy plugin installation
- Plugin updates independent of Solvyd
- No Go toolchain required

### ✅ For Plugin Developers
- Independent development cycle
- Separate versioning
- Own release schedule
- Standard Go development

### ✅ For Solvyd Project
- Clean separation of concerns
- Plugin ecosystem growth
- Community contributions
- Smaller core codebase

## Security

**Plugin Sandboxing** (Future):
- Resource limits (CPU, memory)
- File system restrictions
- Network access controls
- Permission model

**Plugin Verification**:
- GPG signatures
- Checksum validation
- Trusted registries

## Summary

### Question 1: Why "examples" directory?
**Answer**: That was a misnaming! It's now correctly called `plugins/` because it contains **core/official plugins**, not example code.

### Question 2: Do users need to rebuild Solvyd to add plugins?
**Answer**: **NO!** Plugins are:
- Standalone binaries
- Loaded at runtime
- Installed without touching Solvyd source
- No recompilation needed

Users simply:
1. Download/build plugin binary
2. Copy to `/opt/solvyd/plugins/`
3. Register via API or GitOps
4. Use in jobs immediately

This is a **key architectural advantage** of Solvyd!
