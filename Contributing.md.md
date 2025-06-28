# 🤝 Contributing to CursorRIPER.sigma

Thank you for your interest in contributing to CursorRIPER.sigma! This guide will help you get started with contributing code, documentation, and other improvements to the project.

## 🚀 Quick Start for Contributors

### 1. 🍴 Fork and Clone
```bash
# Fork the repository on GitHub, then clone your fork
git clone https://github.com/YOUR_USERNAME/CursorRIPER.sigma.git
cd CursorRIPER.sigma

# Add upstream remote
git remote add upstream https://github.com/johnpeterman72/CursorRIPER.sigma.git
```

### 2. 📦 Setup Development Environment
```bash
# Install dependencies
npm install

# Install development tools
npm install -g @cursoriper/cli

# Run initial setup
npm run setup

# Verify installation
npm test
```

### 3. 🌿 Create a Branch
```bash
# Always create branches from main
git checkout main
git pull upstream main

# Create feature branch
git checkout -b feature/your-feature-name
# or
git checkout -b fix/issue-number-description
```

### 4. 🔧 Make Changes
- Write your code following our standards
- Add tests for new functionality
- Update documentation as needed
- Test your changes thoroughly

### 5. ✅ Submit Pull Request
```bash
# Commit your changes
git add .
git commit -m "feat: add your feature description"

# Push to your fork
git push origin feature/your-feature-name

# Open pull request on GitHub
```

---

## 📋 Types of Contributions

### 🐛 Bug Fixes
- Fix reported issues
- Improve error handling
- Resolve edge cases
- Performance improvements

### ✨ New Features
- Core framework enhancements
- New plugins and modules
- Developer tools and utilities
- Integration improvements

### 📚 Documentation
- API documentation
- Tutorials and guides
- Code examples
- Troubleshooting content

### 🧪 Testing
- Unit test coverage
- Integration tests
- Performance benchmarks
- Manual testing and QA

### 🛠️ Developer Experience
- CLI improvements
- Development tools
- IDE integrations
- Debugging utilities

---

## 🎯 Contribution Guidelines

### 📝 Before You Start

**Check for Existing Work:**
- Search existing issues and pull requests
- Join discussions if similar work is planned
- Coordinate with maintainers for large features

**Create an Issue First:**
- For new features or significant changes
- Discuss approach and get feedback
- Align with project roadmap and priorities

**Start Small:**
- First-time contributors should start with small fixes
- Get familiar with the codebase and process
- Build trust with incremental improvements

### 🎨 Coding Standards

**JavaScript/TypeScript Style:**
```javascript
// Use camelCase for variables and functions
const userController = new UserController();

// Use PascalCase for classes and constructors
class DatabaseManager {
  constructor(options) {
    this.config = options;
  }
}

// Use UPPER_SNAKE_CASE for constants
const MAX_RETRY_ATTEMPTS = 3;
const DEFAULT_PORT = 3000;

// Prefer const and let over var
const immutableValue = 'never changes';
let mutableValue = 'can change';

// Use arrow functions for short callbacks
const filtered = items.filter(item => item.active);

// Use async/await over Promises
async function fetchUserData(userId) {
  try {
    const user = await userService.getUser(userId);
    return user;
  } catch (error) {
    logger.error('Failed to fetch user:', error);
    throw error;
  }
}
```

**File Structure:**
```
src/
├── modules/              # Feature modules
│   ├── auth/
│   │   ├── index.js     # Module entry point
│   │   ├── controller.js # Route handlers
│   │   ├── service.js   # Business logic
│   │   ├── model.js     # Data models
│   │   └── tests/       # Module tests
├── plugins/              # Framework plugins
├── utils/                # Utility functions
├── config/               # Configuration files
└── tests/                # Global tests
```

**Documentation Standards:**
```javascript
/**
 * Creates a new user account with the provided information
 * @param {Object} userData - User registration data
 * @param {string} userData.email - User's email address
 * @param {string} userData.password - User's password (will be hashed)
 * @param {string} [userData.name] - User's display name (optional)
 * @returns {Promise<Object>} Created user object without password
 * @throws {ValidationError} When userData is invalid
 * @throws {ConflictError} When email already exists
 * @example
 * const user = await createUser({
 *   email: 'user@example.com',
 *   password: 'securePassword123',
 *   name: 'John Doe'
 * });
 */
async function createUser(userData) {
  // Implementation here
}
```

### 🧪 Testing Requirements

**Test Structure:**
```javascript
// tests/modules/auth/service.test.js
const { expect } = require('chai');
const AuthService = require('../../../src/modules/auth/service');

describe('AuthService', () => {
  let authService;

  beforeEach(() => {
    authService = new AuthService();
  });

  describe('createUser', () => {
    it('should create user with valid data', async () => {
      const userData = {
        email: 'test@example.com',
        password: 'password123'
      };

      const result = await authService.createUser(userData);

      expect(result).to.have.property('id');
      expect(result.email).to.equal(userData.email);
      expect(result).to.not.have.property('password');
    });

    it('should throw ValidationError for invalid email', async () => {
      const userData = {
        email: 'invalid-email',
        password: 'password123'
      };

      await expect(authService.createUser(userData))
        .to.be.rejectedWith('Invalid email format');
    });
  });
});
```

**Testing Commands:**
```bash
# Run all tests
npm test

# Run tests with coverage
npm run test:coverage

# Run specific test file
npm test -- --grep "AuthService"

# Run tests in watch mode
npm run test:watch

# Run integration tests
npm run test:integration
```

**Coverage Requirements:**
- **Unit tests**: Minimum 80% code coverage
- **Integration tests**: All critical user journeys
- **End-to-end tests**: Major feature workflows
- **Performance tests**: For performance-critical code

### 📤 Commit Message Format

We follow [Conventional Commits](https://www.conventionalcommits.org/) specification:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `perf`: Performance improvements
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples:**
```bash
feat(auth): add JWT token refresh functionality

fix(database): resolve connection pool exhaustion issue

docs(api): update authentication endpoints documentation

test(bmad): add unit tests for business model validation

chore(deps): update dependencies to latest versions
```

**Scope Examples:**
- `auth` - Authentication module
- `bmad` - BMAD Enterprise features
- `docker` - Docker integration
- `api` - API-related changes
- `cli` - Command line interface
- `docs` - Documentation
- `config` - Configuration

---

## 🔍 Pull Request Process

### 📋 PR Checklist

Before submitting your pull request, ensure:

- [ ] **Code follows style guidelines** and passes linting
- [ ] **Tests are written** for new functionality
- [ ] **All tests pass** locally
- [ ] **Documentation is updated** (API docs, README, etc.)
- [ ] **Commit messages follow conventions**
- [ ] **PR description** clearly explains changes
- [ ] **Breaking changes** are documented
- [ ] **Issue is linked** if applicable

### 📝 PR Template

```markdown
## Description
Brief description of changes and motivation.

## Type of Change
- [ ] Bug fix (non-breaking change that fixes an issue)
- [ ] New feature (non-breaking change that adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update

## How Has This Been Tested?
- [ ] Unit tests
- [ ] Integration tests
- [ ] Manual testing
- [ ] Performance testing

## Screenshots (if applicable):

## Checklist:
- [ ] My code follows the style guidelines
- [ ] I have performed a self-review
- [ ] I have commented my code, particularly in hard-to-understand areas
- [ ] I have made corresponding changes to the documentation
- [ ] My changes generate no new warnings
- [ ] I have added tests that prove my fix is effective or that my feature works
- [ ] New and existing unit tests pass locally
```

### 🔄 Review Process

**What to Expect:**
1. **Automated checks** run (tests, linting, security scans)
2. **Code review** by maintainers and contributors
3. **Feedback and discussion** on implementation
4. **Requested changes** if needed
5. **Approval and merge** when ready

**Review Timeline:**
- **Small fixes**: 1-2 days
- **New features**: 3-7 days
- **Large changes**: 1-2 weeks
- **Breaking changes**: May require longer discussion

**Responding to Feedback:**
- Address all feedback promptly
- Ask questions if feedback is unclear
- Make requested changes in new commits
- Resolve conversations when addressed
- Be open to suggestions and alternative approaches

---

## 🛠️ Development Workflow

### 🏗️ Local Development Setup

**Prerequisites:**
- Node.js 18.0.0+ (recommend using nvm)
- npm 8.0.0+ or yarn 1.22.0+
- Git 2.25.0+
- Docker (optional, for integration testing)

**IDE Setup:**
```json
// .vscode/settings.json
{
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "eslint.workingDirectories": ["src"],
  "editor.defaultFormatter": "esbenp.prettier-vscode"
}
```

**Environment Configuration:**
```bash
# Copy example environment file
cp .env.example .env

# Edit with your local settings
nano .env
```

### 🧰 Development Commands

```bash
# Start development server
npm run dev

# Run linting
npm run lint
npm run lint:fix

# Format code
npm run format

# Type checking (if using TypeScript)
npm run type-check

# Build for production
npm run build

# Clean build artifacts
npm run clean

# Generate documentation
npm run docs:generate

# Run security audit
npm audit
npm run security:check
```

### 🔧 Debugging

**VS Code Debug Configuration:**
```json
// .vscode/launch.json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug Framework",
      "type": "node",
      "request": "launch",
      "program": "${workspaceFolder}/bin/www",
      "env": {
        "NODE_ENV": "development",
        "DEBUG": "framework:*"
      },
      "console": "integratedTerminal",
      "restart": true,
      "runtimeArgs": ["--inspect"]
    }
  ]
}
```

**Logging for Development:**
```javascript
const debug = require('debug')('framework:module-name');

// Use debug instead of console.log
debug('Processing user request:', { userId, action });

// For errors, still use proper error logging
logger.error('Failed to process request:', error);
```

---

## 📊 Performance Considerations

### ⚡ Performance Guidelines

**Code Performance:**
- Avoid blocking operations in the main thread
- Use async/await for I/O operations
- Implement proper error handling
- Cache expensive computations
- Use efficient data structures

**Database Performance:**
- Add appropriate indexes
- Use connection pooling
- Avoid N+1 queries
- Implement query optimization
- Use transactions for consistency

**Memory Management:**
- Clean up event listeners
- Close database connections
- Clear timers and intervals
- Avoid memory leaks
- Monitor memory usage

### 📈 Performance Testing

```javascript
// Example performance test
const { performance } = require('perf_hooks');

async function performanceTest() {
  const start = performance.now();
  
  // Your code here
  await someOperation();
  
  const end = performance.now();
  const duration = end - start;
  
  console.log(`Operation took ${duration} milliseconds`);
  
  // Assert performance requirements
  expect(duration).to.be.lessThan(100); // Should complete in < 100ms
}
```

---

## 🔒 Security Considerations

### 🛡️ Security Guidelines

**Input Validation:**
```javascript
const Joi = require('joi');

const userSchema = Joi.object({
  email: Joi.string().email().required(),
  password: Joi.string().min(8).required(),
  name: Joi.string().max(100).optional()
});

const { error, value } = userSchema.validate(userData);
if (error) {
  throw new ValidationError(error.details[0].message);
}
```

**Authentication & Authorization:**
```javascript
// Always verify permissions
async function updateUser(userId, updateData, requestingUser) {
  // Check if user can update this resource
  if (!await hasPermission(requestingUser, 'user.update', userId)) {
    throw new ForbiddenError('Insufficient permissions');
  }
  
  // Proceed with update
  return await userService.update(userId, updateData);
}
```

**Secure Coding Practices:**
- Sanitize all user inputs
- Use parameterized queries
- Implement rate limiting
- Hash passwords properly
- Use HTTPS in production
- Keep dependencies updated
- Follow OWASP guidelines

### 🔍 Security Testing

```bash
# Run security audit
npm audit

# Check for vulnerabilities
npm run security:check

# OWASP dependency check
npm run security:deps

# Static security analysis
npm run security:static
```

---

## 📚 Documentation Standards

### 📖 Documentation Types

**API Documentation:**
- Use JSDoc for inline documentation
- Generate API docs automatically
- Include request/response examples
- Document error conditions

**User Guides:**
- Step-by-step tutorials
- Real-world examples
- Troubleshooting guides
- Best practices

**Developer Documentation:**
- Architecture decisions
- Development setup
- Contribution guidelines
- Code standards

### ✍️ Writing Style

**Technical Writing Guidelines:**
- Use clear, concise language
- Write for your audience (beginner vs. expert)
- Include practical examples
- Use consistent terminology
- Structure content logically
- Test all code examples

**Markdown Standards:**
```markdown
# Main Title (H1) - Only one per document

## Section Title (H2)

### Subsection Title (H3)

**Bold text** for emphasis
*Italic text* for subtle emphasis
`inline code` for commands and variables

```code blocks
should include language specification
```

> Quote blocks for important notes

- Bullet points for lists
- Use consistent formatting
- Include links to related content
```

---

## 🎯 Getting Help

### 💬 Communication Channels

**For Contributors:**
- **Development Questions**: [GitHub Discussions](https://github.com/johnpeterman72/CursorRIPER.sigma/discussions)
- **Code Review Help**: Comment on your PR
- **Architecture Decisions**: Create RFC in discussions
- **Real-time Chat**: Discord #contributors channel (Coming Soon)

**For Maintainers:**
- **Maintainer Sync**: Every other Friday
- **Security Issues**: security@cursoriper.com
- **Urgent Issues**: maintainers@cursoriper.com

### 📚 Learning Resources

**Framework Knowledge:**
- [Architecture Guide](Core-Concepts/Architecture.md)
- [Plugin Development](Reference/Plugin-API.md)
- [Testing Strategies](Guides/Testing-Strategies.md)
- [Performance Guide](Guides/Performance.md)

**External Resources:**
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)
- [JavaScript Style Guide](https://github.com/airbnb/javascript)
- [Testing Best Practices](https://github.com/goldbergyoni/javascript-testing-best-practices)

---

## 🏆 Recognition

### 🌟 Contributor Levels

**New Contributor:**
- First merged PR
- Contributor badge
- Welcome package

**Regular Contributor:**
- 5+ merged PRs
- Listed in contributors
- Invited to contributor events

**Core Contributor:**
- 20+ merged PRs
- Significant feature contributions
- Code review privileges
- Direct repository access

**Maintainer:**
- Long-term commitment
- Technical leadership
- Community involvement
- Merge privileges

### 🎁 Rewards and Recognition

- GitHub contributor badges
- Annual contributor awards
- Conference speaking opportunities
- Maintainer nomination consideration
- Swag and merchandise
- Direct access to project leads

---


*This contributing guide is a living document. Help us improve it by suggesting changes!*

*Last Updated: June 28, 2025*  
*Framework Version: CursorRIPER.sigma v1.0+*

**Thank you for contributing to CursorRIPER.sigma! 🚀**
