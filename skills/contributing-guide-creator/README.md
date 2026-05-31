# Contributing Guide Creator

A Claude Code skill that helps you establish clear contribution guidelines for your project by generating a professional `CONTRIBUTING.md` file in the `.github/` directory.

## Installation

You can install and run this skill using [npx skills](https://github.com/vercel-labs/skills).

### From GitHub

```bash
npx skills add hongtatyew/agentic-skills --skill contributing-guide-creator
```

### From local path

```bash
npx skills add ./skills/contributing-guide-creator
```

## About this skill

The `contributing-guide-creator` skill analyzes your codebase and interviews you step-by-step to generate a tailored `CONTRIBUTING.md` covering:

- **Style Guide** — coding style, linting, and formatting defaults
- **Branching Strategy** — how to create branches and merge changes
- **Commit Messages** — conventions and examples for commit formatting
- **Testing** — how to run tests and requirements for pull requests

It automatically detects your language, framework, linter, formatter, and testing tools, then walks you through each section to confirm or customize the defaults.
