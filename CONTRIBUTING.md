# Contributing to laravel-follow-unfollow

Thank you for your interest in contributing to laravel-follow-unfollow! We welcome contributions from everyone.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [How to Contribute](#how-to-contribute)
- [Development Setup](#development-setup)
- [Coding Standards](#coding-standards)
- [Testing](#testing)
- [Pull Request Process](#pull-request-process)
- [Reporting Issues](#reporting-issues)

## Code of Conduct

This project and everyone participating in it is governed by our [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code.

## Getting Started

1. Fork the repository
2. Clone your fork: `git clone https://github.com/YOUR_USERNAME/laravel-follow-unfollow.git`
3. Create a new branch: `git checkout -b feature/your-feature-name`
4. Make your changes
5. Test your changes
6. Submit a pull request

## How to Contribute

### Reporting Bugs

Before creating a bug report, please check the [existing issues](https://github.com/RasimAghayev/laravel-follow-unfollow/issues) to avoid duplicates.

When creating a bug report, please include:
- A clear and descriptive title
- Steps to reproduce the issue
- Expected behavior
- Actual behavior
- Screenshots (if applicable)
- Environment details (OS, version, etc.)

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion, please include:
- A clear and descriptive title
- A detailed description of the proposed enhancement
- Any relevant use cases or examples
- Possible implementation approaches

### Documentation Improvements

Documentation improvements are always welcome! Please submit a PR with your changes.

## Development Setup

### Prerequisites

- Git
- PHP, Laravel, Node.js, Vite, Tailwind CSS development environment

### Installation

```bash
# Clone the repository
git clone https://github.com/RasimAghayev/laravel-follow-unfollow.git
cd laravel-follow-unfollow

# Install dependencies
composer install
npm install
```

### Running Tests

```bash
./vendor/bin/phpunit
npm test
```

## Coding Standards

- Follow the existing code style in the project
- Use meaningful variable and function names
- Write comments for complex logic
- Keep functions small and focused
- Follow the project's linting rules

### Language-Specific Guidelines

### PHP/Laravel

- Follow PSR-12 coding standards
- Use PHPStan/Psalm for static analysis
- Write PHPUnit/Pest tests for new functionality
- Use Laravel's built-in validation and Eloquent ORM
- Follow Laravel best practices

### TypeScript/JavaScript

- Use TypeScript for all new code
- Follow the project's ESLint configuration
- Use Prettier for formatting
- Prefer `const` over `let`, avoid `var`
- Use async/await over promises
- Write unit tests for new functionality

## Testing

- All new code must include tests
- Run the full test suite before submitting a PR
- Aim for high test coverage
- Write both unit and integration tests where appropriate

## Pull Request Process

1. Ensure your code follows the coding standards
2. Update documentation if needed
3. Add tests for new functionality
4. Ensure all tests pass
5. Update the CHANGELOG.md with your changes
6. Submit the PR with a clear description

### PR Requirements

- Clear title and description
- Reference related issues
- Include screenshots for UI changes
- Pass all CI checks
- Get at least one approval from a maintainer

## Reporting Issues

Please use the issue templates provided:
- [Bug Report](.github/ISSUE_TEMPLATE/bug.md)
- [Feature Request](.github/ISSUE_TEMPLATE/feature.md)
- [Documentation](.github/ISSUE_TEMPLATE/docs.md)

## Security

Please review our [Security Policy](SECURITY.md) for reporting security vulnerabilities.

## License

By contributing, you agree that your contributions will be licensed under the MIT License.