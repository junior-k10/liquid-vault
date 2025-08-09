# Contributing to LiquidVault

Thank you for your interest in contributing to LiquidVault! We welcome contributions from the community to help build the next-generation Bitcoin collateral lending protocol.

## Code of Conduct

By participating in this project, you agree to abide by our Code of Conduct. We are committed to providing a welcoming and inspiring community for all.

## Getting Started

### Prerequisites

Before contributing, ensure you have:

- [Clarinet](https://github.com/hirosystems/clarinet) v1.0+
- [Node.js](https://nodejs.org/) v16+
- [Git](https://git-scm.com/) for version control
- Basic understanding of [Clarity smart contracts](https://clarity-lang.org/)

### Development Environment Setup

1. **Fork the repository** on GitHub
2. **Clone your fork** locally:

   ```bash
   git clone https://github.com/YOUR-USERNAME/liquid-vault.git
   cd liquid-vault
   ```

3. **Add upstream remote**:

   ```bash
   git remote add upstream https://github.com/junior-k10/liquid-vault.git
   ```

4. **Install dependencies**:

   ```bash
   npm install
   ```

5. **Verify setup**:

   ```bash
   clarinet check
   npm test
   ```

## How to Contribute

### Reporting Issues

Before creating an issue, please:

1. **Search existing issues** to avoid duplicates
2. **Use the issue templates** provided
3. **Include relevant details**:
   - Operating system and version
   - Clarinet version
   - Steps to reproduce
   - Expected vs actual behavior
   - Error messages or logs

### Suggesting Features

We welcome feature suggestions! Please:

1. **Check the roadmap** in README.md first
2. **Open a feature request** using the template
3. **Describe the problem** the feature would solve
4. **Provide implementation ideas** if you have them

### Contributing Code

#### Branch Naming Convention

Use descriptive branch names following this pattern:

- `feature/description` - New features
- `fix/description` - Bug fixes
- `refactor/description` - Code refactoring
- `docs/description` - Documentation updates
- `test/description` - Test improvements

#### Development Workflow

1. **Create a feature branch**:

   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes** following our coding standards
3. **Write/update tests** for your changes
4. **Run the test suite**:

   ```bash
   npm test
   clarinet check
   ```

5. **Commit your changes** with descriptive messages:

   ```bash
   git commit -m "feat: add collateral ratio validation"
   ```

6. **Push to your fork**:

   ```bash
   git push origin feature/your-feature-name
   ```

7. **Create a Pull Request** from your fork to the main repository

#### Commit Message Convention

We follow the [Conventional Commits](https://conventionalcommits.org/) specification:

- `feat:` - New features
- `fix:` - Bug fixes
- `docs:` - Documentation changes
- `test:` - Test additions/modifications
- `refactor:` - Code refactoring
- `chore:` - Maintenance tasks

Example:

```text
feat(loan): add multi-asset collateral support

- Add support for STX as collateral
- Update price validation logic
- Add tests for new asset types

Closes #123
```

## Coding Standards

### Clarity Code Standards

1. **Follow Clarity best practices**:
   - Use descriptive function and variable names
   - Include comprehensive error handling
   - Add inline comments for complex logic
   - Use appropriate data types and structures

2. **Code formatting**:
   - Use consistent indentation (2 spaces)
   - Run `clarinet fmt` before committing
   - Keep lines under 100 characters when possible

3. **Security considerations**:
   - Validate all inputs thoroughly
   - Use proper access controls
   - Implement overflow/underflow protection
   - Follow the principle of least privilege

### Example Code Structure

```clarity
;; Clear, descriptive function documentation
;; Calculate collateral ratio with precision handling
(define-private (calculate-collateral-ratio
    (collateral uint)
    (loan uint)
    (btc-price uint)
  )
  (let (
      (collateral-value (* collateral btc-price))
      (ratio (* (/ collateral-value loan) u100))
    )
    ;; Return calculated ratio
    ratio
  )
)
```

### Testing Standards

1. **Test coverage**: Aim for >90% test coverage
2. **Test structure**: Use descriptive test names
3. **Edge cases**: Test boundary conditions and error cases
4. **Integration tests**: Test complete user workflows

Example test structure:

```typescript
describe('LiquidVault Loan Management', () => {
  it('should successfully create loan with valid collateral', () => {
    // Arrange
    const collateral = 200000000; // 2 BTC
    const loanAmount = 66666666666; // ~$66,666

    // Act
    const result = callPublicFunction(/* ... */);

    // Assert
    expect(result).toBeOk();
  });

  it('should reject loan with insufficient collateral', () => {
    // Test insufficient collateral scenario
  });
});
```

## Pull Request Guidelines

### Before Submitting

- [ ] Code follows project style guidelines
- [ ] Tests pass locally (`npm test`)
- [ ] Contract compiles without errors (`clarinet check`)
- [ ] Documentation updated (if applicable)
- [ ] CHANGELOG.md updated (if applicable)

### Pull Request Description

Include:

1. **Summary** of changes
2. **Motivation** for the change
3. **Testing** performed
4. **Breaking changes** (if any)
5. **Related issues** (use `Closes #123`)

### Review Process

1. **Automated checks** must pass
2. **Code review** by maintainers
3. **Testing** on testnet (for major changes)
4. **Approval** required before merge

## Documentation

### Code Documentation

- Use clear, concise comments
- Document function parameters and return values
- Explain complex algorithms or business logic
- Update README.md for user-facing changes

### API Documentation

When adding new public functions:

1. Document parameters and return types
2. Provide usage examples
3. List possible error conditions
4. Update the contract interface section

## Release Process

We follow semantic versioning (SemVer):

- **MAJOR**: Breaking changes
- **MINOR**: New features (backward compatible)
- **PATCH**: Bug fixes (backward compatible)

## Community

### Communication Channels

- **GitHub Issues**: Bug reports and feature requests
- **GitHub Discussions**: General questions and ideas
- **Discord**: Real-time community chat
- **Twitter**: Updates and announcements

### Getting Help

If you need help:

1. Check existing documentation and issues
2. Ask in GitHub Discussions
3. Join our Discord community
4. Tag maintainers in issues (for urgent matters)

## Recognition

Contributors are recognized in:

- CHANGELOG.md for their contributions
- README.md contributors section
- Special recognition for significant contributions

## License

By contributing to LiquidVault, you agree that your contributions will be licensed under the MIT License.

## Maintainers

Current maintainers:

- [@junior-k10](https://github.com/junior-k10) - Project Lead

## Questions?

Don't hesitate to ask questions! We're here to help you contribute successfully to LiquidVault.

Thank you for helping make LiquidVault better! 🚀
