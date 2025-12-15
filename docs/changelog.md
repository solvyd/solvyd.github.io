# Changelog

All notable changes to Solvyd will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Complete documentation website with MkDocs
- GitOps configuration management
- Enterprise security plugins (SonarQube, Trivy, OWASP ZAP, etc.)

### Changed
- Rebranded from Ritmo to Solvyd
- Updated GitHub organization to solvyd/solvyd

### Security
- Updated pgx/v5 to v5.7.6 (fixed CRITICAL vulnerability)
- Updated golang.org/x/crypto to v0.46.0 (fixed MEDIUM vulnerabilities)

## [0.1.0] - 2024-01-15

### Added
- Initial release of Solvyd
- API Server with REST and WebSocket endpoints
- Worker Agent with Docker isolation
- PostgreSQL database schema
- Web UI with React and TypeScript
- Plugin SDK for extensibility
- Docker Compose setup for local development
- Prometheus metrics and Grafana dashboards
- Basic job scheduling and execution
- Worker health monitoring
- Artifact management
- Deployment tracking

### Infrastructure
- PostgreSQL 15 for data persistence
- Redis for caching
- MinIO for S3-compatible artifact storage
- Prometheus for metrics collection
- Grafana for visualization

### Documentation
- README with quick start guide
- Architecture documentation
- Getting started guide
- Plugin development guide
- CI/CD separation guide

[Unreleased]: https://github.com/solvyd/solvyd/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/solvyd/solvyd/releases/tag/v0.1.0
