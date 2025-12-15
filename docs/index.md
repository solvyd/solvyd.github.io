# Welcome to Solvyd

<div align="center">
  <h1>Next-Generation CI/CD Platform</h1>
  <p><em>Scalable • Flexible • Plugin-Based</em></p>
</div>

---

## What is Solvyd?

Solvyd is a highly scalable, plugin-based CI/CD platform designed to overcome the limitations of traditional single-controller systems like Jenkins. Built from the ground up with modern cloud-native principles, Solvyd offers:

- **Unlimited Scalability**: Horizontally scale API servers without bottlenecks
- **Enterprise Security**: Built-in SAST, DAST, container scanning, and compliance
- **GitOps Native**: Declarative configuration with Git as the source of truth
- **Plugin Ecosystem**: Extensible architecture with binary-level plugins
- **CI/CD Separation**: Clear separation between build and deployment phases

## Key Features

### 🚀 Horizontal Scalability

Unlike Jenkins with its single controller bottleneck, Solvyd's stateless API servers can scale infinitely. All state is managed in a shared PostgreSQL cluster, enabling true horizontal scaling.

### 🔌 Binary Plugin System

High-performance binary plugins (Go, WASM, gRPC) eliminate JVM overhead and provide:

- Native performance
- Hot-reloadable updates
- Sandboxed execution
- Language-agnostic extensibility

### 🛡️ Enterprise Security Built-In

Comprehensive security plugins included:

- **SAST**: SonarQube integration for code quality and security
- **Container Scanning**: Trivy for vulnerability detection
- **DAST**: OWASP ZAP for dynamic security testing
- **Dependency Scanning**: OWASP Dependency-Check
- **License Compliance**: Automated policy enforcement

### 📦 CI/CD Separation

Clean separation between Continuous Integration and Continuous Deployment:

- **CI Phase**: Build, test, security scan, create artifacts
- **Artifact Promotion**: Version, tag, and promote artifacts across environments
- **CD Integration**: Native support for GitOps tools (ArgoCD, Flux), GitHub Actions, Spinnaker

### 🎯 GitOps Configuration

Manage your CI/CD configuration as code:

- Declarative job definitions in Git
- Automatic synchronization
- Pull Request workflow for changes
- Encrypted secrets management
- Full audit trail

## Quick Start

Get Solvyd running in 5 minutes:

```bash
# Clone repository
git clone https://github.com/solvyd/solvyd.git
cd solvyd

# Start infrastructure
docker-compose up -d

# Initialize database
make db-migrate

# Start API server
cd api-server && go run cmd/server/main.go

# Start worker (new terminal)
cd worker-agent && go run cmd/agent/main.go

# Start web UI (new terminal)
cd web-ui && npm install && npm run dev
```

Access at:

- **Web UI**: http://localhost:3000
- **API**: http://localhost:8080
- **Grafana**: http://localhost:3001

[Full Installation Guide →](getting-started/installation.md)

## Architecture Overview

```mermaid
flowchart TD
    LB[Load Balancer]
    API1[API Server 1]
    API2[API Server 2]
    API3[API Server N]
    DB[(PostgreSQL)]
    W1[Worker Agent 1]
    W2[Worker Agent 2]
    W3[Worker Agent N]
    
    LB --> API1
    LB --> API2
    LB --> API3
    
    API1 --> DB
    API2 --> DB
    API3 --> DB
    
    W1 -.-> API1
    W2 -.-> API2
    W3 -.-> API3
    
    style LB fill:#4A90E2,stroke:#2E5C8A,color:#fff
    style DB fill:#50C878,stroke:#2E7D4E,color:#fff
    style API1 fill:#9B59B6,stroke:#6C3483,color:#fff
    style API2 fill:#9B59B6,stroke:#6C3483,color:#fff
    style API3 fill:#9B59B6,stroke:#6C3483,color:#fff
```

[Learn more about the Architecture →](architecture/overview.md)

## Use Cases

### 🏢 Enterprise Applications

- Multi-stage security scanning pipelines
- Compliance and audit requirements
- License policy enforcement
- Container vulnerability scanning

### ☁️ Cloud-Native Microservices

- Kubernetes deployments
- Multi-environment promotion
- GitOps workflows with ArgoCD/Flux
- Service mesh integration

### 📱 Mobile & Web Applications

- Multi-platform builds (iOS, Android, Web)
- Artifact promotion across environments
- Integration testing
- App store deployments

### 🔬 Data Science & ML

- Model training pipelines
- Experiment tracking
- Model versioning and promotion
- GPU-accelerated workers

## Why Solvyd?

| Feature | Jenkins | GitHub Actions | Solvyd |
|---------|---------|----------------|--------|
| Horizontal Scaling | ❌ Single controller | ✅ Cloud-hosted | ✅ Unlimited |
| Self-Hosted | ✅ Yes | ❌ Cloud-only | ✅ Yes |
| Binary Plugins | ❌ JVM-based | ❌ JS/Container | ✅ Native |
| CI/CD Separation | ❌ Coupled | ⚠️ Manual | ✅ Built-in |
| GitOps Native | ⚠️ Via plugins | ⚠️ Limited | ✅ Core feature |
| Enterprise Security | ⚠️ Plugins needed | ⚠️ Limited | ✅ Built-in |

## Getting Help

- 📖 **Documentation**: You're reading it!
- 💬 **GitHub Discussions**: [solvyd/solvyd/discussions](https://github.com/solvyd/solvyd/discussions)
- 🐛 **Issue Tracker**: [solvyd/solvyd/issues](https://github.com/solvyd/solvyd/issues)
- 📧 **Email**: support@solvyd.dev

## What's Next?

<div class="grid cards" markdown>

-   :material-rocket-launch:{ .lg .middle } **Get Started**

    ---

    Install Solvyd and run your first pipeline in minutes

    [:octicons-arrow-right-24: Quick Start](getting-started/quickstart.md)

-   :material-book-open-variant:{ .lg .middle } **User Guide**

    ---

    Learn how to create jobs, manage workers, and deploy applications

    [:octicons-arrow-right-24: User Guide](guides/overview.md)

-   :material-puzzle:{ .lg .middle } **Develop Plugins**

    ---

    Extend Solvyd with custom plugins for your specific needs

    [:octicons-arrow-right-24: Plugin Development](plugins/introduction.md)

-   :material-shield-check:{ .lg .middle } **Enterprise Security**

    ---

    Implement comprehensive security scanning in your pipelines

    [:octicons-arrow-right-24: Security Guide](security/overview.md)

</div>

---

<div align="center">
  <p><strong>Built with ❤️ by the Solvyd Team</strong></p>
  <p>
    <a href="https://github.com/solvyd/solvyd">GitHub</a> •
    <a href="https://github.com/solvyd/solvyd/blob/main/LICENSE">License</a> •
    <a href="/changelog/">Changelog</a>
  </p>
</div>
