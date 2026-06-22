# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

## Repository status

This repository is currently a **fresh, near-empty project**. As of the latest
analysis it contains only:

```
.
├── README.md       # Single-line title placeholder
└── CLAUDE.md       # This file
```

There is no source code, build system, dependency manifest, test suite, or CI
configuration yet. The sections below describe the structure that exists today
and the conventions to follow as the codebase grows. **Keep this file updated**
whenever you add tooling, languages, or structure — it should always reflect the
real state of the repo, not aspirations.

## Working in this repo

### Before adding code

When introducing the first real code, also add the supporting scaffolding and
document it here:

- A dependency manifest (e.g. `package.json`, `pyproject.toml`, `go.mod`,
  `Cargo.toml`) appropriate to the chosen language.
- A way to build and run the project.
- A test runner, plus at least a smoke test.
- A linter/formatter configuration.
- A `.gitignore` covering build artifacts and local environment files.

Once these exist, replace the placeholders below with the actual commands.

### Common commands

_None defined yet._ Update this section as soon as a build/test/lint setup
exists. Use the form:

```
# Install dependencies
<command>

# Run the app
<command>

# Run tests
<command>

# Lint / format
<command>
```

## Git workflow & conventions

- **Default branch:** `main`.
- **Feature work:** develop on a dedicated feature branch; do not commit
  directly to `main`. The current active development branch is
  `claude/claude-md-docs-cr5fb0`.
- **Commits:** write clear, descriptive, imperative-mood messages
  (e.g. "Add user login endpoint", not "added stuff").
- **Pushing:** push with `git push -u origin <branch-name>`.
- **Pull requests:** after pushing a branch, open a PR (as a draft by default)
  if one does not already exist. Keep PRs focused and reviewable.

## Conventions for AI assistants

- Match the style, naming, and structure of surrounding code once code exists.
- Do not fabricate structure or commands in this file — only document what is
  actually present and working.
- Keep this document current: when you add a language, framework, build step, or
  test command, update the relevant section in the same change.
- Prefer small, verifiable changes and confirm behavior (run builds/tests) where
  tooling allows.
