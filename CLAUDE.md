# CLAUDE.md - AI Assistant Guide for bucket Repository

**Last Updated:** 2026-01-22
**Repository:** Abraxas-357/bucket
**Status:** New/Initializing

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflows](#development-workflows)
4. [Coding Conventions](#coding-conventions)
5. [Git Workflow](#git-workflow)
6. [Testing Strategy](#testing-strategy)
7. [Dependencies Management](#dependencies-management)
8. [AI Assistant Guidelines](#ai-assistant-guidelines)
9. [Common Tasks](#common-tasks)
10. [Troubleshooting](#troubleshooting)

---

## Repository Overview

### Current State
This repository is newly initialized and ready for development. As code is added, this document should be updated to reflect the actual structure, patterns, and conventions used.

### Purpose
**[TO BE UPDATED]** - Describe the main purpose and goals of this repository.

### Technology Stack
**[TO BE UPDATED]** - List primary languages, frameworks, and tools once they are chosen.

Example sections to populate:
- **Primary Language:** (e.g., Python, JavaScript/TypeScript, Go, Rust)
- **Framework:** (e.g., React, Django, Express, etc.)
- **Build Tools:** (e.g., Webpack, Vite, Cargo, etc.)
- **Package Manager:** (e.g., npm, pip, cargo, etc.)
- **Testing Framework:** (e.g., Jest, pytest, go test, etc.)

---

## Codebase Structure

### Directory Layout

As the codebase develops, document the directory structure here:

```
bucket/
├── src/                    # Source code (update path as needed)
│   ├── components/        # Reusable components
│   ├── services/          # Business logic and services
│   ├── utils/             # Utility functions
│   └── config/            # Configuration files
├── tests/                 # Test files
├── docs/                  # Documentation
├── scripts/               # Build and utility scripts
├── .github/               # GitHub workflows and templates
└── [other directories]    # Add as they are created
```

### Key Files

Document important files and their purposes:

- **[TO BE ADDED]** - Main entry points
- **[TO BE ADDED]** - Configuration files
- **[TO BE ADDED]** - Package/dependency manifests

---

## Development Workflows

### Initial Setup

```bash
# Clone the repository
git clone http://local_proxy@127.0.0.1:51295/git/Abraxas-357/bucket
cd bucket

# [TO BE ADDED] - Install dependencies
# Example: npm install, pip install -r requirements.txt, etc.

# [TO BE ADDED] - Setup development environment
```

### Build Process

**[TO BE UPDATED]** - Document how to build the project once build tools are in place.

```bash
# Example commands to be added:
# npm run build
# make build
# cargo build
```

### Running Locally

**[TO BE UPDATED]** - Document how to run the application locally.

```bash
# Example commands to be added:
# npm run dev
# python manage.py runserver
# cargo run
```

### Running Tests

**[TO BE UPDATED]** - Document test execution once testing framework is set up.

```bash
# Example commands to be added:
# npm test
# pytest
# go test ./...
```

---

## Coding Conventions

### General Principles

1. **Simplicity First:** Write simple, readable code. Avoid over-engineering.
2. **No Premature Abstraction:** Don't create abstractions until they're clearly needed.
3. **Consistency:** Follow the established patterns in the codebase.
4. **Self-Documenting Code:** Write clear code that doesn't need excessive comments.

### Code Style

**[TO BE UPDATED]** - Define code style guidelines once a language is chosen.

Areas to cover:
- Naming conventions (camelCase, snake_case, PascalCase)
- File naming patterns
- Function/method size guidelines
- Comment style and when to use them
- Import/module organization

### Project-Specific Patterns

**[TO BE UPDATED]** - Document any specific patterns, architectures, or conventions used in this project.

Examples:
- Error handling patterns
- Async/await usage
- State management approach
- API design patterns
- Database access patterns

---

## Git Workflow

### Branch Strategy

#### Feature Branches

All development work should be done on feature branches:

- **Naming Convention:** `claude/claude-md-<session-id>-<identifier>`
- **Current Branch:** `claude/claude-md-mkq0dhu2569fmnjz-GyFkz`

#### Main Branch

- **[TO BE UPDATED]** - Document the name of the main branch (main, master, develop)

### Commit Guidelines

#### Commit Message Format

```
<type>: <short summary>

<optional detailed description>

<optional footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks
- `perf`: Performance improvements

#### Good Commit Examples

```
feat: add user authentication system

Implements JWT-based authentication with login and logout endpoints.
Includes middleware for protected routes.

fix: resolve memory leak in data processing

Properly cleanup event listeners in component unmount lifecycle.

docs: update API documentation for v2 endpoints
```

### Push Guidelines

```bash
# Always push to the designated feature branch
git push -u origin <branch-name>

# CRITICAL: Branch must start with 'claude/' and match session ID
# Network failures: retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s)
```

### Pull Request Process

**[TO BE UPDATED]** - Document PR review process and requirements.

---

## Testing Strategy

### Test Organization

**[TO BE UPDATED]** - Document test structure once testing is set up.

Areas to cover:
- Unit tests location and naming
- Integration tests
- E2E tests
- Test coverage requirements
- Mocking/stubbing patterns

### Running Specific Tests

**[TO BE UPDATED]** - Add commands for running specific test suites.

---

## Dependencies Management

### Adding Dependencies

**[TO BE UPDATED]** - Document the process for adding new dependencies.

Considerations:
- When to add a new dependency vs. implementing in-house
- Vetting process for new packages
- Prefer established, well-maintained packages
- Consider bundle size/performance impact

### Updating Dependencies

**[TO BE UPDATED]** - Document dependency update procedures.

---

## AI Assistant Guidelines

### Before Making Changes

1. **Always Read First:** Never propose changes to code you haven't read
2. **Understand Context:** Read related files to understand the full context
3. **Check Existing Patterns:** Follow established patterns in the codebase
4. **Plan Complex Tasks:** Use TodoWrite tool for multi-step tasks

### Making Changes

#### Do's

✅ Make focused, minimal changes that address the specific request
✅ Follow existing code style and patterns
✅ Test changes before committing
✅ Write clear commit messages
✅ Update documentation when changing functionality
✅ Consider edge cases and error scenarios
✅ Validate at system boundaries (user input, external APIs)

#### Don'ts

❌ Over-engineer solutions
❌ Add features beyond what was requested
❌ Refactor code unnecessarily
❌ Add comments to unchanged code
❌ Create premature abstractions
❌ Add error handling for impossible scenarios
❌ Make backwards-compatibility hacks for unused code
❌ Guess at URLs or external resources
❌ Commit files with secrets (.env, credentials)

### Security Considerations

Always check for common vulnerabilities:

- **Command Injection:** Sanitize shell commands
- **XSS:** Escape user input in web contexts
- **SQL Injection:** Use parameterized queries
- **Path Traversal:** Validate file paths
- **CSRF:** Implement proper CSRF protection
- **Secrets:** Never commit API keys, passwords, tokens

### File Operations

- **Reading:** Use Read tool for reading files
- **Editing:** Use Edit tool for modifying existing files
- **Creating:** Use Write tool (only when necessary)
- **Searching:** Use Grep for content search, Glob for file patterns
- **DO NOT:** Use bash commands (cat, sed, awk) for file operations

### Communication

- Be concise and clear in terminal-appropriate format
- Use GitHub-flavored markdown for formatting
- Output text directly to user, not through bash echo
- Avoid emojis unless explicitly requested
- Include file references as `file_path:line_number`

---

## Common Tasks

### Task: Adding a New Feature

1. **Plan:** Use TodoWrite to break down the task
2. **Research:** Read relevant existing code
3. **Implement:** Make focused changes
4. **Test:** Verify the feature works
5. **Commit:** Write clear commit message
6. **Push:** Push to feature branch

### Task: Fixing a Bug

1. **Reproduce:** Understand the bug
2. **Locate:** Find the problematic code
3. **Fix:** Make minimal fix
4. **Test:** Verify fix works
5. **Commit:** Describe what was fixed and why

### Task: Refactoring (Only When Requested)

1. **Understand:** Read all code to be refactored
2. **Plan:** Document the refactoring approach
3. **Refactor:** Make changes incrementally
4. **Test:** Ensure behavior hasn't changed
5. **Commit:** Explain the refactoring benefit

### Task: Creating Git Commits

When asked to commit:

1. Run `git status` to see changes
2. Run `git diff` to review changes
3. Check `git log` for commit message style
4. Draft commit message (focus on "why" not "what")
5. Add relevant files
6. Create commit with message
7. Verify with `git status`

**Important:**
- Never skip hooks (--no-verify)
- Never force push to main/master
- Only use --amend if user explicitly requests it
- Don't commit likely secrets (.env, credentials.json)

---

## Troubleshooting

### Common Issues

**[TO BE UPDATED]** - Document common issues and solutions as they arise.

### Getting Help

- Review this CLAUDE.md document
- Check existing documentation in `/docs`
- Review recent commits for patterns: `git log --oneline -20`
- Search codebase for similar implementations

### Debugging Tips

**[TO BE UPDATED]** - Add project-specific debugging approaches.

---

## Updating This Document

This CLAUDE.md file should be treated as living documentation. Update it when:

- Project structure changes
- New patterns or conventions are established
- Technology stack evolves
- New workflows are introduced
- Common issues are discovered

**How to Update:**
1. Read the current version
2. Make specific, focused updates
3. Keep formatting consistent
4. Update "Last Updated" date at top
5. Commit with message: `docs: update CLAUDE.md - <what changed>`

---

## Quick Reference

### Essential Commands

```bash
# [TO BE ADDED] - Most commonly used commands once tech stack is chosen
# Examples:
# Install dependencies: [command]
# Run dev server: [command]
# Run tests: [command]
# Build for production: [command]
# Lint code: [command]
# Format code: [command]
```

### Important Paths

- **Main Entry Point:** [TO BE ADDED]
- **Configuration:** [TO BE ADDED]
- **Tests:** [TO BE ADDED]
- **Documentation:** `/docs` (when created)

### Key Contacts/Resources

**[TO BE UPDATED]** - Add relevant documentation links, team contacts, or resources.

---

*This document is specifically designed for AI assistants (like Claude Code) to understand and work effectively with the bucket repository. Keep it updated as the project evolves.*
