# CLAUDE.md

This file provides guidance for AI assistants (Claude Code and others) working in this repository.

## Repository Status

**This repository is currently empty.** It was freshly initialized and contains no source code, configuration, or documentation beyond this file.

- **Remote**: `http://local_proxy@127.0.0.1:56726/git/takahumi83/Strategy1`
- **Primary development branch**: `claude/claude-md-mm5q83wpp67mlf11-kxHKn`

As files and structure are added, update this document to reflect the actual codebase.

---

## Project Overview

_To be filled in once the project purpose, tech stack, and structure are established._

---

## Repository Structure

_To be documented once directories and files are created._

```
Strategy1/
└── (empty — no files yet)
```

---

## Tech Stack

_To be determined. Update this section once languages, frameworks, and tools are chosen._

---

## Development Workflow

### Branch Conventions

- All Claude Code work happens on branches prefixed with `claude/`
- Feature branches should be descriptive: `feature/<short-description>`
- Bug fix branches: `fix/<short-description>`
- Never push directly to `main` or `master` without a pull request

### Commit Messages

Follow conventional commit format:

```
<type>(<scope>): <short summary>

[optional body]
```

Types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `style`, `perf`

Examples:
```
feat(auth): add JWT login endpoint
fix(parser): handle null values in config
docs: update CLAUDE.md with project structure
```

### Git Push

Always use:
```bash
git push -u origin <branch-name>
```

---

## Development Setup

_To be documented once the project has a defined setup process._

Typical setup steps (update when applicable):

```bash
# Clone the repo
git clone http://local_proxy@127.0.0.1:56726/git/takahumi83/Strategy1
cd Strategy1

# Install dependencies (update command based on stack)
# npm install       # Node.js
# pip install -e .  # Python
# cargo build       # Rust
# go mod download   # Go
```

---

## Running Tests

_To be documented once a testing framework is chosen._

```bash
# Example (update when applicable):
# npm test
# pytest
# cargo test
# go test ./...
```

---

## Linting & Formatting

_To be documented once linters and formatters are configured._

```bash
# Example (update when applicable):
# npm run lint
# ruff check . && ruff format .
# cargo fmt && cargo clippy
```

---

## Key Conventions (General)

These conventions apply regardless of stack:

1. **Keep this file updated** — whenever significant structural or workflow changes occur, update CLAUDE.md.
2. **Do not commit secrets** — never commit `.env` files, API keys, tokens, or credentials.
3. **Prefer small, focused commits** over large multi-concern commits.
4. **Write tests** for new functionality before or alongside implementation.
5. **Document non-obvious logic** with inline comments.
6. **Avoid over-engineering** — implement only what is currently needed.
7. **Check before deleting** — investigate unfamiliar files before removing them; they may be in-progress work.

---

## For AI Assistants

When working in this repository:

- **Read before editing** — always read a file before making changes.
- **Match existing style** — mirror the code style, naming conventions, and patterns already present.
- **Minimal footprint** — only modify what is directly necessary for the task.
- **Confirm destructive actions** — always ask before deleting files, dropping data, or force-pushing.
- **Update this file** — if you make significant changes to project structure or workflow, reflect those changes here.
- **Branch discipline** — develop on the designated `claude/` branch; never push to `main` without explicit instruction.

---

_Last updated: 2026-02-28 — Initial creation (empty repository)_
