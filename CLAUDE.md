# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

## Repository Status

This repository is newly initialized and currently empty. This CLAUDE.md serves as a
starting point for documenting the codebase as it grows.

---

## General Conventions

When contributing to this repository, follow these conventions unless the project
establishes its own:

### Code Style
- Prefer readability over cleverness.
- Keep functions small and focused on a single responsibility.
- Use descriptive variable and function names.
- Delete dead code rather than commenting it out.

### Commits
- Write commit messages in the imperative mood: "Add feature" not "Added feature".
- Keep the subject line under 72 characters.
- Reference issue numbers where applicable.

### Branching
- Feature branches: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`
- Documentation: `docs/<short-description>`
- AI-generated work: `claude/<short-description>`

---

## For AI Assistants

### Behavior Guidelines
- **Read before editing.** Always read a file before modifying it.
- **Minimal changes.** Only change what is necessary to complete the task.
- **No speculative additions.** Do not add features, error handling, or abstractions
  that weren't requested.
- **No unnecessary files.** Do not create README, documentation, or helper files
  unless explicitly asked.
- **Security first.** Never introduce SQL injection, XSS, command injection, or other
  OWASP Top 10 vulnerabilities.
- **Verify before destructive actions.** Confirm with the user before deleting files,
  force-pushing, or other irreversible operations.

### Git Workflow
- Develop on the branch specified at the start of the session.
- Always push with `git push -u origin <branch-name>`.
- Do NOT create pull requests unless explicitly asked.
- Do NOT push to `main`/`master` directly.

### When the Codebase Grows
Update this file to include:
- **Project overview**: What the project does and its tech stack.
- **Directory structure**: Key folders and what they contain.
- **Setup instructions**: How to install dependencies and run locally.
- **Development workflow**: How to run tests, linters, and builds.
- **Architecture notes**: Key design decisions and patterns in use.
- **Environment variables**: Required vars and where to find `.env.example`.
- **Deployment**: How the project is deployed and to where.
