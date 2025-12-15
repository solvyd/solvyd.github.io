# Contributing to Solvyd

Thank you for your interest in contributing to Solvyd! This document provides guidelines and instructions for contributing.

## Ways to Contribute

- 🐛 **Report bugs** - Submit detailed bug reports
- ✨ **Suggest features** - Propose new features or improvements
- 📝 **Improve documentation** - Fix typos, add examples, clarify instructions
- 🔌 **Create plugins** - Develop and share plugins
- 💻 **Contribute code** - Submit pull requests for bug fixes or features
- 🧪 **Write tests** - Improve test coverage
- 🌍 **Translate** - Help translate documentation

## Getting Started

### 1. Fork the Repository

```bash
# Fork on GitHub, then clone
git clone https://github.com/YOUR_USERNAME/solvyd.git
cd solvyd

# Add upstream remote
git remote add upstream https://github.com/solvyd/solvyd.git
```

### 2. Set Up Development Environment

```bash
# Start infrastructure
docker-compose up -d

# Install dependencies
cd api-server && go mod download
cd ../worker-agent && go mod download
cd ../web-ui && npm install
```

### 3. Create a Branch

```bash
git checkout -b feature/my-new-feature
# or
git checkout -b fix/issue-123
```

## Development Workflow

### Running Tests

```bash
# API Server tests
cd api-server
go test ./...

# Worker Agent tests
cd worker-agent
go test ./...

# Web UI tests
cd web-ui
npm test
```

### Code Style

**Go Code:**
- Follow standard Go conventions
- Run `gofmt` before committing
- Use meaningful variable names
- Add comments for exported functions

```bash
# Format code
gofmt -w .

# Run linter
golangci-lint run
```

**JavaScript/TypeScript:**
- Follow Airbnb style guide
- Run ESLint before committing
- Use TypeScript for type safety

```bash
# Lint code
npm run lint

# Fix auto-fixable issues
npm run lint:fix
```

### Commit Messages

Follow conventional commits:

```
type(scope): subject

body (optional)

footer (optional)
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting)
- `refactor`: Code refactoring
- `test`: Adding tests
- `chore`: Maintenance tasks

**Examples:**

```bash
git commit -m "feat(api): add job scheduling endpoint"
git commit -m "fix(worker): handle docker container cleanup"
git commit -m "docs(readme): update installation instructions"
```

### Pull Request Process

1. **Update your branch**

```bash
git fetch upstream
git rebase upstream/main
```

2. **Push to your fork**

```bash
git push origin feature/my-new-feature
```

3. **Create Pull Request**

- Go to GitHub and create PR
- Fill in PR template
- Link related issues
- Request review

4. **Address feedback**

```bash
# Make changes
git add .
git commit -m "address review feedback"
git push origin feature/my-new-feature
```

5. **Merge**

Once approved, maintainers will merge your PR.

## Code Review Guidelines

### For Contributors

- Keep PRs focused and small
- Write clear descriptions
- Add tests for new features
- Update documentation
- Respond to feedback promptly

### For Reviewers

- Be respectful and constructive
- Explain the "why" behind suggestions
- Approve when ready
- Use GitHub's suggestion feature

## Plugin Development

See [Plugin Development Guide](docs/plugins/introduction.md)

### Publishing Plugins

1. Create plugin repository
2. Follow plugin naming: `solvyd-plugin-[name]`
3. Include README with usage examples
4. Tag releases with semantic versioning
5. Submit to plugin registry (future)

## Documentation

Documentation is in `solvyd-docs` repository.

### Building Docs Locally

```bash
cd solvyd-docs
pip install -r requirements.txt
mkdocs serve
```

Open http://localhost:8000

### Documentation Style

- Use clear, concise language
- Include code examples
- Add screenshots where helpful
- Keep line length ≤ 120 characters

## Reporting Bugs

### Before Reporting

- Search existing issues
- Try latest version
- Gather reproduction steps

### Bug Report Template

```markdown
**Description:**
Clear description of the bug

**Steps to Reproduce:**
1. Step one
2. Step two
3. ...

**Expected Behavior:**
What should happen

**Actual Behavior:**
What actually happens

**Environment:**
- Solvyd version:
- OS:
- Go version:
- Docker version:

**Logs:**
Relevant log output
```

## Feature Requests

### Feature Request Template

```markdown
**Problem:**
What problem does this solve?

**Proposed Solution:**
How should it work?

**Alternatives:**
Other solutions considered

**Additional Context:**
Screenshots, examples, etc.
```

## Community

- 💬 **Discussions**: [GitHub Discussions](https://github.com/solvyd/solvyd/discussions)
- 🐛 **Issues**: [GitHub Issues](https://github.com/solvyd/solvyd/issues)
- 📧 **Email**: dev@solvyd.dev

## License

By contributing, you agree that your contributions will be licensed under the Apache 2.0 License.

---

**Thank you for contributing to Solvyd!** 🎉
