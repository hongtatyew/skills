---
name: contributing-guide-creator
description: Create a comprehensive CONTRIBUTING.md file in the .github folder. This skill analyzes the existing codebase to suggest defaults and interviews the user step-by-step to define style guides, branching strategies, commit message formats, and testing guidelines.
---

# Contributing Guide Creator

This skill helps you establish clear contribution guidelines for your project by generating a professional `CONTRIBUTING.md` file located in the `.github/` directory.

## Workflow

Follow these steps precisely to ensure the guide is tailored to the project's actual needs.

### 1. Codebase Analysis
Before asking the user, analyze the current workspace to gather context:
- **Language & Framework**: Identify primary languages (e.g., TypeScript, Python, Rust).
- **Linting/Formatting**: Check for `.eslintrc`, `.prettierrc`, `pyproject.toml`, or similar config files.
- **Testing Frameworks**: Look for `jest.config.js`, `pytest.ini`, `go.mod` tests, etc.
- **Version Control**: Check if a `.gitignore` exists to understand project structure.

### 2. User Interview (Step-by-Step)
Interview the user one question at a time. For each section, present your findings from the analysis and ask for confirmation or specific preferences.

**Section A: Style Guide**
- **Analysis**: "I see you're using [Language] with [Linter/Formatter]."
- **Question**: "Would you like to stick with these defaults, or do you have specific style requirements (e.g., indentation size, naming conventions)?"

**Section B: Branching Strategy**
- **Analysis**: (Usually cannot be detected from files).
- **Question**: "What branching strategy should we document? Common options include Trunk-based development, GitFlow, or a simple feature-branch model."

**Section C: Commit Messages**
- **Analysis**: Check for `.commitlintrc` or existing commit history.
- **Question**: "Do you have a preferred commit message format? (e.g., Conventional Commits like `feat:`, `fix:`, or a custom internal standard)."

**Section D: Testing Guidelines**
- **Analysis**: "I detected [Test Framework] in your project."
- **Question**: "How should contributors run tests, and what are the requirements for new PRs (e.g., 'all tests must pass', 'minimum 80% coverage')?"

### 3. Generation & Placement
Once all preferences are gathered:
1. Generate a professional Markdown document.
2. Ensure it includes clear headings for each of the four sections above.
3. Save the file to `.github/CONTRIBUTING.md`. If the `.github` folder doesn't exist, create it first.

## Output Template

The generated `CONTRIBUTING.md` should follow this general structure:

# Contributing to [Project Name]

Thank you for your interest in contributing! To keep the project maintainable, please follow these guidelines.

## Style Guide
[Detailed instructions on coding style, linting, and formatting]

## Branching Strategy
[Instructions on how to create branches and the workflow for merging changes]

## Commit Messages
[Examples and rules for commit messages]

## Testing
[How to run tests and requirements for submission]

---

## Writing Patterns

- **Be Specific**: Instead of "Follow the style guide," write "Run `npm run lint` before committing."
- **Use Examples**: For commit messages, provide a concrete example: `feat(auth): add JWT validation`.
- **Clear Instructions**: Use imperative language (e.g., "Create a branch," "Run the tests").
