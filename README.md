# Solvyd Documentation

Official documentation for Solvyd - Next-Generation CI/CD Platform

## 🌐 View Documentation

**Live Documentation**: https://solvyd.github.io

## 📚 Documentation Structure

- **Getting Started** - Installation, quick start, first pipeline
- **User Guide** - Jobs, pipelines, workers, artifacts, deployments
- **Architecture** - System design, components, scalability
- **Plugin Development** - Creating custom plugins
- **Enterprise Security** - SAST, DAST, container scanning, compliance
- **Deployment** - Docker, Kubernetes, production setup
- **API Reference** - REST API, WebSocket, metrics
- **Examples** - Real-world pipeline examples

## 🛠️ Building Locally

### Prerequisites

- Python 3.8+
- pip

### Setup

```bash
# Install dependencies
pip install -r requirements.txt

# Serve locally
mkdocs serve
```

Open http://localhost:8000

### Build Static Site

```bash
mkdocs build
```

Output in `site/` directory.

## 🤝 Contributing

Found a typo or want to improve the documentation? Contributions welcome!

1. Fork this repository
2. Create a branch (`git checkout -b improve-docs`)
3. Make your changes
4. Commit (`git commit -m "Improve installation guide"`)
5. Push (`git push origin improve-docs`)
6. Create a Pull Request

## 📝 Documentation Guidelines

- Use clear, concise language
- Include code examples
- Add screenshots where helpful
- Keep line length ≤ 120 characters
- Follow existing structure and style

## 🔗 Links

- **Main Repository**: https://github.com/solvyd/solvyd
- **Issue Tracker**: https://github.com/solvyd/solvyd/issues
- **Discussions**: https://github.com/solvyd/solvyd/discussions

## 📄 License

Apache 2.0 License - see LICENSE file for details

---

Built with [MkDocs](https://www.mkdocs.org/) and [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)
