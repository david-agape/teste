# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Repository Overview

**Repository:** `david-agape/teste`

This repository is currently in its initial state with no source code committed yet. This file serves as a foundational guide to be updated as the project evolves.

## Repository Structure

```
teste/
└── CLAUDE.md        # This file — AI assistant guidance
```

As the project grows, update this section to reflect the actual directory layout.

## Development Workflow

### Branching Strategy

- Feature branches should be named descriptively (e.g., `feature/my-feature`, `fix/bug-description`)
- AI assistant branches use the convention: `claude/<session-id>`
- Never push directly to `main` without review

### Git Conventions

```bash
# Create and switch to a new branch
git checkout -b feature/my-feature

# Stage changes
git add <specific-files>   # prefer specific files over git add -A

# Commit with a descriptive message
git commit -m "feat: add user authentication module"

# Push and set upstream
git push -u origin feature/my-feature
```

**Commit message format:**
- `feat:` — new feature
- `fix:` — bug fix
- `refactor:` — code restructuring without behavior change
- `docs:` — documentation updates
- `test:` — adding or updating tests
- `chore:` — maintenance tasks

### Making Changes

1. Read existing code before modifying it
2. Keep changes focused and minimal — avoid unnecessary refactoring
3. Do not add features beyond what is requested
4. Prefer editing existing files over creating new ones

## Code Conventions

Since the language/framework has not yet been determined, the following general rules apply. Update this section once the tech stack is established.

- Follow the style and conventions already present in the codebase
- Do not add comments unless the logic is non-obvious
- Avoid over-engineering; prefer the simplest solution that works
- Do not add error handling for scenarios that cannot happen

## Testing

Document the test commands here once a test framework is set up. Example:

```bash
# Run all tests
npm test          # Node.js / JavaScript
pytest            # Python
go test ./...     # Go
cargo test        # Rust
```

Always run tests before committing. Do not commit if tests are failing.

## Environment & Setup

Document environment setup steps here as the project grows. Example:

```bash
# Install dependencies (update per actual stack)
npm install       # Node.js
pip install -r requirements.txt   # Python
```

## Key Conventions for AI Assistants

1. **Read before editing** — always read a file before modifying it
2. **Minimal changes** — only change what is necessary for the task
3. **No speculative improvements** — do not refactor, add docstrings, or clean up unrelated code
4. **Security first** — never introduce XSS, SQL injection, command injection, or other OWASP vulnerabilities
5. **Confirm destructive actions** — always confirm before deleting files, force-pushing, or resetting branches
6. **Branch discipline** — develop on the designated branch; never push to a different branch without explicit permission
7. **Commit and push** — when implementing changes, always commit with a clear message and push to the feature branch

## Updating This File

Update `CLAUDE.md` whenever:
- The tech stack or framework is established
- New tooling or scripts are added
- Coding conventions are agreed upon
- The directory structure changes significantly
