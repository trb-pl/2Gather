# CLAUDE.md - AI Assistant Guide for 2Gather

This document provides comprehensive guidance for AI assistants working on the 2Gather project.

**Last Updated:** 2025-11-14
**Repository:** trb-pl/2Gather
**Status:** New/Initial Setup

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Repository Structure](#repository-structure)
3. [Technology Stack](#technology-stack)
4. [Development Workflow](#development-workflow)
5. [Coding Conventions](#coding-conventions)
6. [Git Workflow](#git-workflow)
7. [Testing Guidelines](#testing-guidelines)
8. [Documentation Standards](#documentation-standards)
9. [AI Assistant Guidelines](#ai-assistant-guidelines)
10. [Common Tasks](#common-tasks)

---

## Project Overview

**Project Name:** 2Gather

### Purpose
*To be defined as the project develops*

### Key Features
*To be documented as features are implemented*

### Target Users
*To be defined*

---

## Repository Structure

```
2Gather/
├── .git/                 # Git repository metadata
├── CLAUDE.md            # This file - AI assistant guide
└── (structure to be defined as project develops)
```

### Expected Structure (Template)
As the project develops, the structure may include:

```
2Gather/
├── src/                 # Source code
├── tests/              # Test files
├── docs/               # Documentation
├── config/             # Configuration files
├── scripts/            # Build and utility scripts
├── .github/            # GitHub workflows and templates
├── package.json        # Node.js dependencies (if applicable)
├── requirements.txt    # Python dependencies (if applicable)
├── README.md           # User-facing documentation
└── CLAUDE.md          # This file
```

---

## Technology Stack

**Current Status:** Not yet determined

When implementing the tech stack, update this section with:
- **Language(s):**
- **Framework(s):**
- **Database:**
- **Build Tools:**
- **Package Manager:**
- **Testing Framework:**
- **Deployment Platform:**

---

## Development Workflow

### Initial Setup

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd 2Gather
   ```

2. **Install dependencies:**
   *To be defined based on chosen tech stack*

3. **Set up environment:**
   *To be defined*

### Development Process

1. **Create a feature branch** (follow naming conventions below)
2. **Implement changes** following coding conventions
3. **Write tests** for new functionality
4. **Run tests** locally before committing
5. **Commit changes** with clear, descriptive messages
6. **Push to remote** and create pull request
7. **Address review feedback** if applicable

---

## Coding Conventions

### General Principles

- **DRY (Don't Repeat Yourself):** Avoid code duplication
- **KISS (Keep It Simple, Stupid):** Prefer simple, readable solutions
- **YAGNI (You Aren't Gonna Need It):** Don't add functionality prematurely
- **Single Responsibility:** Each function/class should have one clear purpose

### Code Style

*To be defined based on chosen language(s):*

**For JavaScript/TypeScript:**
- Use ESLint/Prettier for consistent formatting
- Prefer `const` over `let`, avoid `var`
- Use arrow functions for callbacks
- Follow camelCase for variables, PascalCase for classes

**For Python:**
- Follow PEP 8 style guide
- Use Black for formatting
- Use type hints where appropriate
- Follow snake_case naming convention

### File Organization

- **One component/class per file** (unless tightly coupled)
- **Group related files** in directories
- **Use index files** for clean imports (if applicable)
- **Separate concerns:** business logic, UI, data access

### Error Handling

- **Always handle errors** explicitly
- **Provide meaningful error messages**
- **Log errors** appropriately
- **Fail fast** for critical errors
- **Graceful degradation** where appropriate

### Security Best Practices

- **Never commit secrets** (API keys, passwords, tokens)
- **Use environment variables** for sensitive configuration
- **Validate all inputs** (especially user-provided data)
- **Sanitize outputs** to prevent XSS
- **Use parameterized queries** to prevent SQL injection
- **Follow OWASP Top 10** guidelines
- **Keep dependencies updated** for security patches

---

## Git Workflow

### Branch Naming Convention

```
<type>/<short-description>
```

**Types:**
- `feature/` - New features
- `fix/` - Bug fixes
- `refactor/` - Code refactoring
- `docs/` - Documentation updates
- `test/` - Test additions or modifications
- `chore/` - Maintenance tasks
- `claude/` - AI assistant branches (auto-generated)

**Examples:**
- `feature/user-authentication`
- `fix/login-button-crash`
- `refactor/database-queries`
- `docs/api-documentation`

### Commit Message Format

```
<type>: <subject>

[optional body]

[optional footer]
```

**Types:** feat, fix, docs, style, refactor, test, chore

**Examples:**
```
feat: add user registration endpoint

Implement POST /api/users endpoint with email validation
and password hashing using bcrypt.

Closes #123
```

```
fix: resolve null pointer in user profile

Check for null values before accessing user.profile.avatar
to prevent application crash.
```

### Commit Best Practices

- **Atomic commits:** Each commit should be a single logical change
- **Clear messages:** Explain what and why, not how
- **Reference issues:** Include issue numbers when applicable
- **Test before commit:** Ensure code works before committing
- **No broken commits:** Every commit should leave the code in a working state

---

## Testing Guidelines

### Testing Philosophy

- **Write tests first** (TDD) when appropriate
- **Test behavior, not implementation**
- **Maintain high coverage** (aim for 80%+ for critical code)
- **Keep tests fast** and independent
- **Test edge cases** and error conditions

### Test Organization

*To be defined based on testing framework:*

```
tests/
├── unit/              # Unit tests
├── integration/       # Integration tests
├── e2e/              # End-to-end tests
└── fixtures/         # Test data and mocks
```

### Test Naming

```
test_<function_name>_<scenario>_<expected_result>
```

Example: `test_user_login_with_invalid_password_returns_401`

### What to Test

- **Happy paths:** Normal, expected usage
- **Edge cases:** Boundary conditions, empty inputs
- **Error cases:** Invalid inputs, network failures
- **Security:** Authentication, authorization, input validation
- **Performance:** For critical paths (if applicable)

---

## Documentation Standards

### Code Documentation

**Inline Comments:**
- Explain **why**, not what (code should be self-explanatory)
- Keep comments up-to-date with code changes
- Use TODO/FIXME/NOTE tags for future work

**Function/Method Documentation:**
```
/**
 * Brief description of what the function does
 *
 * @param {Type} paramName - Description of parameter
 * @returns {Type} Description of return value
 * @throws {ErrorType} Description of when/why error is thrown
 */
```

### File Headers

Include file headers for complex modules:
```
/**
 * Module: <module-name>
 * Purpose: <brief description>
 * Dependencies: <key dependencies>
 */
```

### README Updates

Update README.md when:
- Adding new features
- Changing setup/installation process
- Modifying API endpoints
- Changing configuration requirements

---

## AI Assistant Guidelines

### Task Approach

1. **Understand before acting:** Read relevant code before making changes
2. **Use search tools:** Find existing patterns before inventing new ones
3. **Follow existing patterns:** Match the codebase style and structure
4. **Ask when uncertain:** Clarify requirements before implementing
5. **Test your changes:** Verify functionality before committing

### Code Generation Best Practices

**DO:**
- ✅ Follow existing code patterns and conventions
- ✅ Write secure, production-quality code
- ✅ Include error handling and input validation
- ✅ Add tests for new functionality
- ✅ Update documentation when changing behavior
- ✅ Use meaningful variable and function names
- ✅ Keep functions small and focused

**DON'T:**
- ❌ Introduce security vulnerabilities (XSS, SQL injection, etc.)
- ❌ Hard-code sensitive information
- ❌ Copy-paste code without understanding it
- ❌ Leave commented-out code
- ❌ Create unnecessary files
- ❌ Ignore existing conventions
- ❌ Make breaking changes without discussion

### File Operations

**Preference Order:**
1. **Edit existing files** (preferred)
2. **Create new files** (only when necessary)
3. **Delete files** (only when explicitly requested)

### Search Strategy

When working with the codebase:
1. **Use Glob** for finding files by pattern
2. **Use Grep** for finding code by content
3. **Use Task/Explore** for broad codebase exploration
4. **Read relevant files** before making changes

### Security Checklist

Before committing code, verify:
- [ ] No hard-coded secrets or API keys
- [ ] User inputs are validated and sanitized
- [ ] SQL queries use parameterized statements
- [ ] Authentication and authorization are properly implemented
- [ ] Error messages don't leak sensitive information
- [ ] Dependencies don't have known vulnerabilities
- [ ] File uploads are properly validated (if applicable)
- [ ] CORS is properly configured (if applicable)

---

## Common Tasks

### Adding a New Feature

1. Create feature branch: `git checkout -b feature/feature-name`
2. Explore existing code for similar patterns
3. Implement feature following conventions
4. Write tests for the feature
5. Update documentation
6. Commit changes with clear message
7. Push and create PR

### Fixing a Bug

1. Create fix branch: `git checkout -b fix/bug-description`
2. Locate the bug in the codebase
3. Write a failing test that reproduces the bug
4. Fix the bug
5. Verify the test now passes
6. Commit with descriptive message
7. Push and create PR

### Refactoring Code

1. Create refactor branch: `git checkout -b refactor/what-youre-refactoring`
2. Ensure existing tests pass
3. Make incremental refactoring changes
4. Run tests after each change
5. Commit atomic changes
6. Document any behavior changes
7. Push and create PR

### Updating Documentation

1. Create docs branch: `git checkout -b docs/what-youre-documenting`
2. Update relevant documentation files
3. Ensure examples are accurate and tested
4. Check for broken links
5. Commit changes
6. Push and create PR

---

## Project-Specific Notes

*This section will be updated as project-specific patterns, gotchas, and important notes emerge.*

### Known Issues
*To be documented*

### Performance Considerations
*To be documented*

### Deployment Notes
*To be documented*

### Third-Party Integrations
*To be documented*

---

## Questions or Issues?

For questions about this guide or the project:
1. Check existing documentation
2. Search closed issues/PRs for context
3. Ask the project maintainers
4. Create an issue with the question label

---

## Changelog

### 2025-11-14
- Initial CLAUDE.md created for new repository
- Established basic structure and guidelines
- Template sections for future development

---

*This document should be updated regularly as the project evolves. AI assistants should keep this file current when making significant changes to project structure, conventions, or workflows.*
