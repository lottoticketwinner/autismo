# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

## Repository Status

This repository is newly initialized and currently empty. No source code, build system, or configuration files have been added yet.

## Git Configuration

- **Remote origin**: configured via a local proxy server
- **Development branch convention**: feature branches must be prefixed with `claude/` (e.g., `claude/<description>-<session-id>`)

## Development Workflow

### Branch Strategy

- Never commit directly to `main` or `master`
- All work happens on feature branches following the `claude/<description>-<session-id>` naming convention
- Push with tracking: `git push -u origin <branch-name>`

### Commit Messages

Use clear, descriptive commit messages that explain *why* a change was made, not just *what* changed. Prefer the imperative mood (e.g., "Add authentication module" not "Added authentication module").

### Push Guidelines

- Always use `git push -u origin <branch-name>`
- If a push fails due to network errors, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s)
- Branches must start with `claude/` — pushes to other branch names will fail with HTTP 403

## Project Setup (To Be Completed)

As the project evolves, update the following sections:

### Language & Framework

> To be determined once project files are added.

### Install Dependencies

```bash
# Add install command here (e.g., npm install, pip install -r requirements.txt)
```

### Run the Project

```bash
# Add run command here
```

### Build

```bash
# Add build command here
```

### Tests

```bash
# Add test command here
```

### Lint / Format

```bash
# Add lint/format commands here
```

## Conventions

As conventions are established, document them here:

- **Code style**: TBD
- **Testing approach**: TBD
- **Directory structure**: TBD
- **Environment variables**: TBD (never commit secrets; use `.env.example` for templates)

## AI Assistant Notes

- Read all relevant files before proposing or making changes
- Prefer editing existing files over creating new ones
- Avoid over-engineering — implement only what is explicitly requested
- Do not add comments, docstrings, or type annotations to code you did not change
- Keep solutions minimal and focused on the task at hand
