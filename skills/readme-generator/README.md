# README Generator

A Claude Code skill that generates professional, tailored `README.md` files by analyzing the workspace and interviewing the user.

## Installation

You can install and run this skill using [npx skills](https://github.com/vercel-labs/skills).

### From GitHub

```bash
npx skills add hongtatyew/agentic-skills --skill readme-generator
```

### From local path

```bash
npx skills add ./skills/readme-generator
```

## About this skill

The `readme-generator` skill analyzes your project's workspace to auto-detect the tech stack, then interviews you for missing details, and produces a polished `README.md` — no more copy-pasting placeholder templates.

**What it does:**
- Auto-detects your tech stack (React, Next.js, Python, Go, Rust, .NET, Docker, and more)
- Infers the project type (web app, CLI tool, data science, full-stack, etc.)
- Asks only the questions it can't answer from the workspace
- Conditionally includes sections — skips "Getting Started" for docs-only projects, omits "Built With" if no stack is detected
- Generates Shields.io badges for every framework found
- Saves the result as `README.md` in the workspace root

**Triggers:** "create a README", "generate README.md", "write project documentation", "make a README for my project"

## Example

```
User: "Generate a README for my project"
Skill: Analyzes workspace → detects React + Next.js + TypeScript
       Asks: "What's the project title and description?"
Output: A complete README.md with badges, install steps, and usage examples
```

## License

This project is licensed under the terms of the license applied to this repository.
