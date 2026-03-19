# CLAUDE.md — Goldratewisget

This file provides guidance for AI assistants (Claude and others) working in this repository.

---

## Project Overview

**Goldratewisget** is a Gold Rate Widget — a lightweight, embeddable web component that displays live or cached gold price data. It is intended to be integrated into websites, dashboards, or financial portals.

> **Note:** This repository is currently in its initial state. As code is added, this document should be updated to reflect the actual structure, conventions, and workflows.

---

## Repository Structure

```
Goldratewisget/
├── CLAUDE.md               # This file — AI assistant guidance
├── README.md               # User-facing documentation (to be created)
├── package.json            # Project manifest and scripts
├── src/                    # Source code
│   ├── index.ts            # Main entry point / public API
│   ├── widget.ts           # Core widget component
│   ├── api.ts              # Gold rate data fetching logic
│   └── types.ts            # Shared TypeScript types
├── tests/                  # Test files (mirror src/ structure)
│   └── widget.test.ts
├── dist/                   # Build output (not committed)
├── .github/
│   └── workflows/          # CI/CD pipelines
└── .gitignore
```

---

## Development Workflow

### Prerequisites

- Node.js >= 18
- npm >= 9

### Setup

```bash
npm install
```

### Common Commands

| Command | Description |
|---|---|
| `npm run dev` | Start development server with hot reload |
| `npm run build` | Compile and bundle for production |
| `npm test` | Run the test suite |
| `npm run lint` | Lint source files |
| `npm run format` | Auto-format with Prettier |
| `npm run typecheck` | Run TypeScript type checking without emitting |

### Branch Strategy

- `main` — stable, production-ready code; protected, no direct pushes
- `dev` — integration branch for completed features
- `feature/<description>` — individual feature branches, branched from `dev`
- `fix/<description>` — bug fix branches
- `claude/<description>` — AI-assisted development branches

### Commit Convention

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <short summary>

[optional body]
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`

Examples:
```
feat(widget): add currency toggle for USD/EUR display
fix(api): handle network timeout with exponential backoff
docs: update CLAUDE.md with API conventions
```

### Pull Request Process

1. Branch off `dev` (or `main` for hotfixes)
2. Write tests before or alongside changes
3. Ensure `npm test`, `npm run lint`, and `npm run typecheck` all pass
4. Open a PR with a clear description of what changed and why
5. Squash-merge into target branch after review

---

## Code Conventions

### Language and Tooling

- **Language:** TypeScript (strict mode)
- **Bundler:** Vite or Rollup (TBD once scaffold is added)
- **Testing:** Vitest or Jest
- **Linting:** ESLint with `@typescript-eslint`
- **Formatting:** Prettier (auto-format on save; enforced in CI)

### TypeScript Guidelines

- Enable `strict: true` in `tsconfig.json`
- Prefer `interface` over `type` for object shapes
- Use explicit return types on exported functions
- Avoid `any`; use `unknown` with type guards when input is untyped
- Prefer named exports over default exports (easier to refactor)

### File and Naming Conventions

- Files: `kebab-case.ts`
- Classes: `PascalCase`
- Functions/variables: `camelCase`
- Constants: `UPPER_SNAKE_CASE`
- Test files: `*.test.ts` co-located with source or in `tests/`

### API / Data Fetching

- All external HTTP calls go through `src/api.ts`
- Use `fetch` (native) with typed response wrappers
- Always handle error states explicitly; never silently swallow errors
- Cache responses where appropriate to avoid rate-limiting by gold rate providers

### Error Handling

- Prefer explicit error returns over thrown exceptions in business logic
- Only throw at system boundaries (unrecoverable states)
- Log errors with enough context to debug (timestamp, endpoint, status code)

---

## Testing Guidelines

- Aim for meaningful coverage, not 100% coverage for its own sake
- Unit test pure functions and data transformers thoroughly
- Integration tests for API interactions (use mocks for external services)
- Snapshot/visual tests for rendered widget states if applicable
- Run `npm test` before every commit (or configure a pre-commit hook)

---

## AI Assistant Instructions

When working in this repository:

1. **Read before modifying.** Always read existing files before editing them.
2. **Stay scoped.** Only change what is necessary for the task. Do not refactor unrelated code.
3. **No speculative features.** Do not add logging, error handling, or validation for scenarios not described in the task.
4. **Follow conventions.** Match the naming, style, and structure already present in the codebase.
5. **Update tests.** Any functional change should be accompanied by updated or new tests.
6. **Update this file.** If codebase structure, tooling, or conventions change, update CLAUDE.md accordingly.
7. **Commit on the correct branch.** Use the branch specified in the task context. Never push to `main` directly.
8. **Descriptive commits.** Write conventional commit messages that explain *why*, not just *what*.

---

## Environment Variables

| Variable | Description | Required |
|---|---|---|
| `GOLD_API_KEY` | API key for gold rate data provider | Yes (production) |
| `GOLD_API_BASE_URL` | Base URL for the gold price API | No (has default) |
| `CACHE_TTL_SECONDS` | How long to cache rate data (default: 300) | No |

Store secrets in `.env.local` (not committed). See `.env.example` for the required shape.

---

## External Dependencies (Expected)

| Package | Purpose |
|---|---|
| TypeScript | Type safety |
| Vite / Rollup | Build and bundle |
| Vitest / Jest | Testing framework |
| ESLint | Code linting |
| Prettier | Code formatting |

---

*Last updated: 2026-03-19. This document should be kept in sync with the actual state of the repository.*
