 Contributing to ChainGuard Insurance

Thank you for your interest in contributing to ChainGuard Insurance! This document provides guidelines and instructions for contributing to the project.

 Table of Contents

1. [Code of Conduct](#code-of-conduct)
2. [Getting Started](#getting-started)
3. [Development Workflow](#development-workflow)
4. [Coding Standards](#coding-standards)
5. [Testing Guidelines](#testing-guidelines)
6. [Commit Messages](#commit-messages)
7. [Pull Request Process](#pull-request-process)
8. [Issue Reporting](#issue-reporting)

 Code of Conduct

We are committed to providing a welcoming and inclusive environment for all contributors. Please be respectful and professional in all interactions.

 Our Standards

- Use welcoming and inclusive language
- Be respectful of differing viewpoints and experiences
- Gracefully accept constructive criticism
- Focus on what is best for the community
- Show empathy towards other community members

 Getting Started

 Prerequisites

- Node.js 18+ and npm
- Python 3.10+
- Docker and Docker Compose
- Git
- PostgreSQL 15+ (or use Docker)
- Redis 7+ (or use Docker)

 Setup Development Environment

1. **Fork the repository**
   ```bash
   # Fork on GitHub, then clone your fork
   git clone https://github.com/YOUR_USERNAME/chainguard-insurance.git
   cd chainguard-insurance
   ```

2. **Add upstream remote**
   ```bash
   git remote add upstream https://github.com/your-org/chainguard-insurance.git
   ```

3. **Install dependencies**
   ```bash
   npm install
   npm run install:all
   ```

4. **Set up environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

5. **Start infrastructure services**
   ```bash
   docker-compose up -d postgres redis kafka
   ```

6. **Run database migrations**
   ```bash
   npm run migrate
   ```

7. **Start development servers**
   ```bash
   npm run dev
   ```

 Development Workflow

 Branch Naming Convention

- `feature/` - New features (e.g., `feature/add-multi-currency-support`)
- `bugfix/` - Bug fixes (e.g., `bugfix/fix-clawback-retry-logic`)
- `hotfix/` - Critical production fixes (e.g., `hotfix/security-patch`)
- `refactor/` - Code refactoring (e.g., `refactor/improve-event-processor`)
- `docs/` - Documentation updates (e.g., `docs/update-api-guide`)
- `test/` - Test additions or updates (e.g., `test/add-integration-tests`)

 Workflow Steps

1. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes**
   - Write code following our coding standards
   - Add tests for new functionality
   - Update documentation as needed

3. **Run tests and linting**
   ```bash
   npm run lint
   npm run test
   npm run typecheck
   ```

4. **Commit your changes**
   ```bash
   git add .
   git commit -m "feat: add your feature description"
   ```

5. **Keep your branch up to date**
   ```bash
   git fetch upstream
   git rebase upstream/main
   ```

6. **Push to your fork**
   ```bash
   git push origin feature/your-feature-name
   ```

7. **Create a Pull Request**
   - Go to GitHub and create a PR from your fork
   - Fill out the PR template
   - Link any related issues

 Coding Standards

 TypeScript/JavaScript

- Use TypeScript for all new code
- Follow the [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
- Use ESLint and Prettier (configured in the project)
- Prefer `const` over `let`, avoid `var`
- Use async/await over promises when possible
- Use meaningful variable and function names

**Example:**
```typescript
// Good
async function createShipment(request: CreateShipmentRequest): Promise<Shipment> {
  const shipment = await shipmentRepository.create(request)
  await eventPublisher.publish('shipment.created', shipment)
  return shipment
}

// Bad
async function create(req: any): Promise<any> {
  const s = await repo.create(req)
  await pub.pub('created', s)
  return s
}
```

 Python

- Follow [PEP 8](https://pep8.org/) style guide
- Use type hints for function parameters and return values
- Use docstrings for all public functions and classes
- Use Black for code formatting
- Use pylint for linting

**Example:**
```python
# Good
def evaluate_damage_conditions(
    shipment_id: str,
    sensor_data: List[SensorReading]
) -> DamageAssessment:
    """
    Evaluate damage conditions based on sensor data.
    
    Args:
        shipment_id: The unique identifier of the shipment
        sensor_data: List of sensor readings to evaluate
        
    Returns:
        DamageAssessment with detected damage and confidence score
    """
    # Implementation
    pass

# Bad
def eval(id, data):
    # Implementation
    pass
```

 File Organization

- One component/class per file
- Group related files in directories
- Use index files for clean imports
- Keep files under 300 lines when possible

 Naming Conventions

- **Files**: kebab-case (e.g., `clawback-orchestrator.ts`)
- **Classes**: PascalCase (e.g., `ClawbackOrchestrator`)
- **Functions**: camelCase (e.g., `executeClawback`)
- **Constants**: UPPER_SNAKE_CASE (e.g., `MAX_RETRY_ATTEMPTS`)
- **Interfaces**: PascalCase with `I` prefix (e.g., `IShipmentService`)
- **Types**: PascalCase (e.g., `ShipmentStatus`)

 Testing Guidelines

 Test Coverage

- Aim for 90%+ code coverage
- All new features must include tests
- Bug fixes should include regression tests

 Test Types

1. **Unit Tests**
   - Test individual functions and components
   - Mock external dependencies
   - Fast execution (< 1 second per test)

2. **Integration Tests**
   - Test service interactions
   - Use test database
   - Test API endpoints

3. **Property-Based Tests**
   - Test invariants and properties
   - Use fast-check (JS) or Hypothesis (Python)

4. **E2E Tests**
   - Test complete user workflows
   - Use real services (in test environment)

 Writing Tests

**Unit Test Example:**
```typescript
describe('ClawbackOrchestrator', () => {
  let orchestrator: ClawbackOrchestrator
  let mockBlockchainService: jest.Mocked<BlockchainService>

  beforeEach(() => {
    mockBlockchainService = createMockBlockchainService()
    orchestrator = new ClawbackOrchestrator(mockBlockchainService)
  })

  it('should execute clawback when claim is eligible', async () => {
    const claim = createMockClaim({ eligible: true })
    mockBlockchainService.executeClawback.mockResolvedValue({
      success: true,
      transactionHash: 'abc123'
    })

    const result = await orchestrator.initiateClawback(claim)

    expect(result.success).toBe(true)
    expect(mockBlockchainService.executeClawback).toHaveBeenCalledWith(
      expect.objectContaining({
        amount: claim.claimAmount
      })
    )
  })
})
```

 Running Tests

```bash
# Run all tests
npm test

# Run specific test file
npm test -- path/to/test.spec.ts

# Run with coverage
npm run test:coverage

# Run in watch mode
npm test -- --watch
```

 Commit Messages

We follow the [Conventional Commits](https://www.conventionalcommits.org/) specification.

# Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, no logic change)
- `refactor`: Code refactoring
- `perf`: Performance improvements
- `test`: Adding or updating tests
- `chore`: Maintenance tasks
- `ci`: CI/CD changes

### Examples

```bash
# Feature
git commit -m "feat(clawback): add retry logic for failed transactions"

# Bug fix
git commit -m "fix(api): resolve race condition in claim processing"

# Documentation
git commit -m "docs(readme): update installation instructions"

# Breaking change
git commit -m "feat(api)!: change shipment status enum values

BREAKING CHANGE: ShipmentStatus enum values changed from snake_case to UPPER_CASE"
```

## Pull Request Process

### Before Submitting

1.  All tests pass
2.  Code is linted and formatted
3.  Documentation is updated
4.  Commit messages follow conventions
5.  Branch is up to date with main

### PR Template

When creating a PR, fill out the template:

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Related Issues
Closes #123

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Manual testing completed

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] No new warnings
- [ ] Tests pass locally
```

### Review Process

1. At least one approval required
2. All CI checks must pass
3. No merge conflicts
4. Maintainer will merge when ready

### After Merge

- Delete your feature branch
- Update your local main branch
- Close related issues

## Issue Reporting

### Bug Reports

Use the bug report template and include:

- **Description**: Clear description of the bug
- **Steps to Reproduce**: Detailed steps
- **Expected Behavior**: What should happen
- **Actual Behavior**: What actually happens
- **Environment**: OS, Node version, etc.
- **Screenshots**: If applicable
- **Logs**: Relevant error logs

### Feature Requests

Use the feature request template and include:

- **Problem**: What problem does this solve?
- **Solution**: Proposed solution
- **Alternatives**: Alternative solutions considered
- **Additional Context**: Any other relevant information

### Questions

For questions:
- Check existing documentation
- Search existing issues
- Ask in Discord channel
- Create a discussion (not an issue)

## Development Tips

### Debugging

```bash
# Debug API Gateway
DEBUG=chainguard:* npm run dev:api

# Debug with VS Code
# Use the provided launch.json configurations
```

### Database Migrations

```bash
# Create new migration
npm run migrate:create -- --name add_new_column

# Run migrations
npm run migrate

# Rollback last migration
npm run migrate:rollback
```

### Docker Tips

```bash
# Rebuild specific service
docker-compose build api-gateway

# View logs for specific service
docker-compose logs -f api-gateway

# Execute command in container
docker-compose exec api-gateway sh
```

## Getting Help

- **Documentation**: Check the [docs](./docs) directory
- **Discord**: Join our Discord server
- **Issues**: Search existing issues
- **Email**: dev@chainguard.io

## Recognition

Contributors will be recognized in:
- README.md contributors section
- Release notes
- Annual contributor report

Thank you for contributing to ChainGuard Insurance! 🚀
