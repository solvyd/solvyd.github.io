# Enterprise Security Overview

Solvyd provides comprehensive enterprise-grade security capabilities through its security plugin ecosystem.

## Security Plugin Ecosystem

### Built-in Security Plugins

| Plugin | Purpose | Industry Tool |
|--------|---------|---------------|
| **SonarQube SAST** | Static code analysis, bugs, vulnerabilities | SonarQube Community/Enterprise |
| **Trivy Container Scan** | Container image vulnerability scanning | Aqua Trivy |
| **OWASP ZAP DAST** | Dynamic application security testing | OWASP ZAP |
| **OWASP Dependency-Check** | Dependency vulnerability scanning | OWASP Dependency-Check |
| **License Compliance** | Open source license compliance | Custom License Scanner |
| **JUnit Test Reporter** | Test results and code coverage | JUnit/TestNG/pytest/Jest |

## Quick Start

### 1. Start Enterprise Infrastructure

```bash
# From solvyd root directory
make enterprise-start
```

This starts:
- **SonarQube** (port 9090) - Code quality and security
- **Trivy Server** (port 8082) - Container vulnerability database
- **OWASP ZAP** (port 8081) - DAST proxy
- **Nexus Repository** (port 8083) - Artifact management
- **HashiCorp Vault** (port 8200) - Secrets management

### 2. Build Security Plugins

```bash
make build-enterprise-plugins
```

Builds all 6 enterprise plugins into `plugin-sdk/examples/*/bin/`

### 3. Configure Security Pipeline

Create a job with security stages:

```yaml
apiVersion: solvyd.dev/v1
kind: Job
metadata:
  name: secure-app
spec:
  pipeline:
    stages:
      # Static Analysis
      - name: sast
        steps:
          - plugin: sonarqube-sast
            config:
              server_url: http://sonarqube:9000
              token: ${SONAR_TOKEN}
              quality_gate: "Enterprise"
              coverage_min: 80.0
      
      # Dependency Security
      - name: dependency-scan
        steps:
          - plugin: owasp-dependency-check
            config:
              fail_on_cvss: 7.0
          - plugin: license-compliance
            config:
              allowed_licenses: [MIT, Apache-2.0, BSD-3-Clause]
              denied_licenses: [GPL-3.0, AGPL-3.0]
      
      # Build & Test
      - name: test
        steps:
          - plugin: junit-test-reporter
            config:
              coverage_min: 80.0
              test_pattern: "**/target/surefire-reports/*.xml"
      
      # Container Security
      - name: container-scan
        steps:
          - plugin: trivy-container-scan
            config:
              image: myapp:${BUILD_NUMBER}
              severity: [CRITICAL, HIGH]
              ignore_unfixed: false
      
      # Dynamic Security Testing
      - name: dast
        steps:
          - plugin: owasp-zap-dast
            config:
              target_url: https://staging.myapp.com
              scan_type: full
              alert_level: High
```

## Security Stages

### 1. Static Analysis (SAST)

#### SonarQube Integration

**What it does:**
- Analyzes source code for bugs, vulnerabilities, code smells
- Calculates code coverage from test reports
- Detects security hotspots and vulnerabilities
- Tracks technical debt
- Identifies code duplications

**Supported Languages:**
- Java, JavaScript/TypeScript, Python, Go, C#, C/C++, PHP, Ruby, Kotlin, Swift, and more

**Metrics Tracked:**
- **Bugs**: Logic errors that could cause failures
- **Vulnerabilities**: Security weaknesses (SQL injection, XSS, etc.)
- **Code Smells**: Maintainability issues
- **Coverage**: Line and branch coverage
- **Duplications**: Duplicate code blocks
- **Complexity**: Cyclomatic and cognitive complexity

[Learn more →](sast.md)

### 2. Dependency Security

#### OWASP Dependency-Check

**What it does:**
- Scans project dependencies for known vulnerabilities
- Checks against National Vulnerability Database (NVD)
- Supports multiple package ecosystems
- Generates CVSS scores for prioritization

**Supported Ecosystems:**
- Maven (Java)
- npm/Yarn (JavaScript/TypeScript)
- PyPI (Python)
- Go modules
- NuGet (.NET)
- RubyGems
- Composer (PHP)

[Learn more →](dependency-scanning.md)

### 3. Container Security

#### Trivy Scanner

**What it does:**
- Scans container images for vulnerabilities
- Detects OS package vulnerabilities
- Scans application dependencies in containers
- Identifies misconfigurations
- Finds hardcoded secrets

**Vulnerability Sources:**
- **NVD** - National Vulnerability Database
- **Red Hat CVE** - Red Hat security advisories
- **Debian/Ubuntu** - Distribution security trackers
- **Alpine** - Alpine Linux security database

**Severity Levels:**
- **CRITICAL** (CVSS 9.0-10.0) - Immediate fix required
- **HIGH** (CVSS 7.0-8.9) - Fix within 24-48 hours
- **MEDIUM** (CVSS 4.0-6.9) - Fix within 1 week
- **LOW** (CVSS 0.1-3.9) - Fix in next release

[Learn more →](container-scanning.md)

### 4. Dynamic Testing (DAST)

#### OWASP ZAP

**What it does:**
- Tests running applications for security vulnerabilities
- Actively probes for vulnerabilities
- Scans authenticated endpoints
- Tests REST/GraphQL APIs
- Generates security reports

**Vulnerabilities Detected:**
- SQL Injection
- Cross-Site Scripting (XSS)
- Cross-Site Request Forgery (CSRF)
- Insecure Direct Object References
- Security Misconfigurations
- Sensitive Data Exposure
- XML External Entities (XXE)
- Broken Authentication
- Broken Access Control

**OWASP Top 10 Coverage:** 100%

[Learn more →](dast.md)

### 5. License Compliance

**What it does:**
- Scans dependencies for license information
- Enforces license policies
- Generates license reports and attribution files
- Detects license conflicts

**Policy Enforcement:**
- **Allowed Licenses**: MIT, Apache-2.0, BSD-*
- **Denied Licenses**: GPL-3.0, AGPL-3.0 (copyleft)
- **Requires Review**: LGPL, MPL

[Learn more →](license-compliance.md)

## Quality Gates

Quality gates enforce minimum standards before allowing deployment.

### Default Quality Gates

| Gate Type | Threshold | Blocker |
|-----------|-----------|---------|
| **Security - Critical** | 0 issues | ✅ Yes |
| **Security - High** | 0 issues | ✅ Yes |
| **Container CVE - Critical** | 0 vulnerabilities | ✅ Yes |
| **Container CVE - High** | 0 vulnerabilities | ✅ Yes |
| **Code Coverage** | ≥ 80% | ✅ Yes |
| **License Violations** | 0 denied licenses | ✅ Yes |
| **Code Duplications** | ≤ 3% | ⚠️ Warning |
| **Maintainability Rating** | A or B | ⚠️ Warning |

### Customizing Quality Gates

```yaml
quality_gates:
  security:
    critical_issues: 0
    high_issues: 0
    medium_issues: 5
    
  coverage:
    line_coverage_min: 80.0
    branch_coverage_min: 75.0
    
  dependencies:
    critical_cve: 0
    high_cve: 0
    max_cvss_score: 7.0
    
  container:
    critical_vulnerabilities: 0
    high_vulnerabilities: 0
    
  licenses:
    deny_copyleft: true
    allowed: [MIT, Apache-2.0, BSD-3-Clause]
```

## Metrics & Reporting

### Security Metrics Tracked

- **Vulnerability Count by Severity** (Critical/High/Medium/Low)
- **CVSS Scores** - Common Vulnerability Scoring System
- **Mean Time to Remediation (MTTR)** - Average fix time
- **Security Gate Pass Rate** - % of builds passing security checks
- **Code Coverage Trends** - Coverage over time
- **Technical Debt** - Code quality debt estimation

### Grafana Dashboards

Access at http://localhost:3001 (admin/admin):

- **Security Overview**: Vulnerability trends, gate pass rates
- **Code Quality**: Coverage, bugs, code smells over time
- **Compliance**: License distribution, policy violations

### SonarQube Dashboards

Access at http://localhost:9090:

- **Project Overview**: Quality summary
- **Security Hotspots**: Potential security issues
- **Code Coverage**: Detailed coverage analysis
- **Duplications**: Code clone detection

## Configuration

### Environment Variables

```bash
# SonarQube
export SONAR_HOST_URL=http://localhost:9090
export SONAR_TOKEN=your-sonarqube-token

# OWASP ZAP
export ZAP_API_KEY=solvyd-zap-api-key
export ZAP_URL=http://localhost:8081

# Trivy
export TRIVY_SERVER=http://localhost:8082

# Nexus Repository
export NEXUS_URL=http://localhost:8083
export NEXUS_USERNAME=admin
export NEXUS_PASSWORD=admin123
```

### GitOps Configuration

Store security plugin configuration in Git:

```yaml
# solvyd-config/plugins/sonarqube.yaml
apiVersion: solvyd.dev/v1
kind: Plugin
metadata:
  name: sonarqube-sast
spec:
  type: security
  default_config:
    server_url: http://sonarqube:9000
    quality_gate: "Sonar way"
    timeout: 300
```

## Vulnerability Severity Guide

| CVSS Score | Severity | Response SLA | Example |
|------------|----------|--------------|---------|
| **9.0 - 10.0** | CRITICAL | 24 hours | Remote code execution |
| **7.0 - 8.9** | HIGH | 7 days | SQL injection |
| **4.0 - 6.9** | MEDIUM | 30 days | XSS vulnerabilities |
| **0.1 - 3.9** | LOW | Next release | Information disclosure |

## Best Practices

### 1. Shift Left Security

Run security scans early in the development process:
- SAST during development (IDE integration)
- Dependency scanning on every commit
- Container scanning before registry push

### 2. Fail Fast

Configure pipelines to fail on critical issues:
```yaml
- plugin: trivy-container-scan
  config:
    severity: [CRITICAL, HIGH]
    exit_code: 1  # Fail build
```

### 3. Continuous Monitoring

- Track security metrics over time
- Set up alerts for new critical vulnerabilities
- Review security dashboards weekly

### 4. Developer Enablement

- Provide clear remediation guidance
- Link to vulnerability details
- Train developers on secure coding

### 5. Compliance Automation

- Automate license compliance checks
- Generate SBOM (Software Bill of Materials)
- Track third-party component usage

## Troubleshooting

### Services Not Starting

```bash
# Check all enterprise services
make enterprise-logs

# Restart specific service
docker-compose -f docker-compose.enterprise.yml restart sonarqube

# Check service health
docker-compose -f docker-compose.enterprise.yml ps
```

### Plugin Build Failures

```bash
# Clean and rebuild
cd plugin-sdk/examples/sonarqube-sast
go clean
go mod tidy
go build -o bin/sonarqube-sast
```

### SonarQube Not Analyzing Code

**Common causes:**
- Missing sonar-project.properties
- Incorrect token/credentials
- Language plugin not installed

**Solution:**
```bash
# Check SonarQube logs
docker logs solvyd-sonarqube

# Verify token
curl -u ${SONAR_TOKEN}: http://localhost:9090/api/authentication/validate
```

## Next Steps

- [SAST with SonarQube →](sast.md)
- [Container Scanning with Trivy →](container-scanning.md)
- [DAST with OWASP ZAP →](dast.md)
- [Dependency Scanning →](dependency-scanning.md)
- [License Compliance →](license-compliance.md)
- [Security Best Practices →](best-practices.md)

---

**Need help?** Check the [Enterprise Security Troubleshooting Guide](../guides/troubleshooting.md)
