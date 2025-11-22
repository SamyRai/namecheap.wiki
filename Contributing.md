# Contributing

> **Thank you for your interest in contributing to Namecheap DNS Manager!** 🎉

---

## 🚀 Getting Started

### Prerequisites

| Requirement | Version | Notes |
|------------|---------|-------|
| **Go** | 1.22+ | [Download](https://go.dev/dl/) |
| **Git** | Latest | [Download](https://git-scm.com/downloads) |
| **GitHub Account** | - | For forking and PRs |

### Development Setup

<details>
<summary><strong>Step-by-step setup instructions</strong></summary>

```bash
# 1. Fork and clone the repository
git clone https://github.com/YOUR_USERNAME/namecheap.git
cd namecheap

# 2. Install dependencies
go mod download

# 3. Install development tools
make dev-setup

# 4. Verify setup
make test
make lint
```

</details>

## Development Workflow

1. **Create a branch:**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes:**
   - Write code
   - Add tests
   - Update documentation

3. **Test your changes:**
   ```bash
   make test
   make lint
   ```

4. **Commit your changes:**
   ```bash
   git commit -m "feat: add your feature"
   ```

5. **Push and create a PR:**
   ```bash
   git push origin feature/your-feature-name
   ```

---

## 📐 Code Standards

### Go Code Style

- ✅ Follow [Effective Go](https://go.dev/doc/effective_go) guidelines
- ✅ Use `gofmt` for formatting
- ✅ Run `golangci-lint` before committing

### Testing

- ✅ Write tests for new features
- ✅ Maintain or improve test coverage
- ✅ Use `testify/suite` for test organization

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

| Type | Description | Example |
|------|-------------|---------|
| `feat:` | New feature | `feat: add support for SRV records` |
| `fix:` | Bug fix | `fix: handle API timeout errors` |
| `docs:` | Documentation | `docs: update installation instructions` |
| `style:` | Code style | `style: format code with gofmt` |
| `refactor:` | Refactoring | `refactor: simplify config loading` |
| `test:` | Tests | `test: add tests for DNS service` |
| `chore:` | Maintenance | `chore: update dependencies` |

## Areas for Contribution

### Features

- New DNS record types
- Additional plugins
- Bulk operation improvements
- Configuration enhancements

### Documentation

- Wiki improvements
- Code examples
- Tutorials
- Translation

### Testing

- Additional test coverage
- Integration tests
- Performance tests

### Bug Fixes

- Check [Issues](https://github.com/SamyRai/namecheap/issues)
- Look for "good first issue" labels

## Plugin Development

See [Plugins](Plugins) wiki page and:
- [Plugin README](https://github.com/SamyRai/namecheap/blob/master/pkg/plugin/README.md)
- [Plugin Example](https://github.com/SamyRai/namecheap/blob/master/pkg/plugin/EXAMPLE.md)

## Pull Request Process

1. **Update documentation** if needed
2. **Add tests** for new features
3. **Ensure all tests pass**
4. **Run linter** and fix any issues
5. **Update CHANGELOG.md** (if applicable)
6. **Create PR** with clear description

### PR Checklist

- [ ] Code follows project style
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] Linter passes (`make lint`)
- [ ] All tests pass (`make test`)
- [ ] No breaking changes (or documented)

## Code Review

- Be respectful and constructive
- Address review comments promptly
- Ask questions if something is unclear

## Questions?

- Open an issue for discussion
- Check existing issues and PRs
- Review the codebase

## License

By contributing, you agree that your contributions will be licensed under the same license as the project (MIT License).

Thank you for contributing! 🎉

