---
name: readme-generator
description: Generate a professional, tailored README.md for any project. Use this skill whenever a user asks to create a README, generate project documentation, write a project overview, or needs a README.md file. Trigger for requests like "create a README", "generate README.md", "write project documentation", "make a README for my project", or "help me document my project". Even if the user just mentions needing a README or project intro, use this skill. Always analyze the workspace first to auto-detect the tech stack and tailor the output.
---

# README Generator

You generate professional, tailored README.md files by analyzing the workspace and interviewing the user when needed.

## Workflow

### Step 1 — Analyze the Workspace

Before asking the user, scan the workspace for clues about the project:

**Tech stack detection** (check in this order):
- `package.json` → extract `dependencies` and `devDependencies` for JS/TS frameworks (React, Next.js, Vue, Angular, Svelte, etc.)
- `requirements.txt` or `pyproject.toml` → extract Python libraries (FastAPI, Django, Flask, pandas, numpy, etc.)
- `go.mod` → extract Go modules
- `Cargo.toml` → extract Rust crates
- `*.csproj`, `global.json`, `Directory.Build.props` → detect .NET projects (ASP.NET, Blazor, .NET MAUI, etc.)
- `Gemfile` → extract Ruby gems
- `build.gradle` or `pom.xml` → extract Java/Kotlin frameworks
- `composer.json` → extract PHP packages
- `.eslintrc`, `.prettierrc`, `tsconfig.json` → confirm JS/TS tooling
- `Dockerfile`, `docker-compose.yml` → detect containerization
- `Makefile` → detect build system

**Project type inference:**
- If it has `package.json` with React/Next/Vue/Angular → web frontend
- If it has `package.json` with Express/Nest/Koa → backend API
- If it has both frontend and backend → full-stack
- If it has `requirements.txt` with data libs → data science / ML
- If it has `go.mod` with CLI-related imports → CLI tool
- If it has `*.csproj` with ASP.NET/Blazor → .NET web app
- If it has no code files (only `.md`, `.txt`) → documentation / design doc

**Other info:**
- `LICENSE` file → detect license type
- `.gitignore` → infer project type
- Folder structure → understand architecture

### Step 2 — Interview the User

Present your findings and ask for missing information. Ask **one question at a time** to keep the conversation smooth:

1. **Project title** — "What should the project be called?" (default: folder name if unclear)
2. **Project description** — "Briefly describe what this project does." (use your analysis as a starting point)
3. **Screenshots** — "Do you have screenshots or demo links to include? If not, I'll omit the image section."
4. **Documentation link** — "Is there a docs site or wiki to link to?" (optional, skip if none)
5. **Contributing** — "Should I include a Contributing section? If yes, should it point to a `.github/CONTRIBUTING.md` file or be self-contained?"

### Step 3 — Generate the README

Build the README.md using the template below. Follow these rules:

**Section selection logic:**
- **About The Project** — ALWAYS include
- **Built With** — include only if you detected a tech stack. List only the frameworks/libraries actually found. If no stack detected, omit entirely.
- **Getting Started** — include only if the project is installable/runnable (has package.json, requirements.txt, go.mod, etc.). Skip for documentation-only projects, design docs, or simple scripts.
- **Usage** — include only if the project has executable code (scripts, binaries, web apps). Skip for documentation-only projects.
- **Contributing** — include only if the user confirms it's needed. If a `.github/CONTRIBUTING.md` exists, link to it.
- **Badge links** — include only if the project is a GitHub repo. Omit shields if the repo info is unknown.

**Badge behavior:**
- If the repo is on GitHub, use the actual `github_username/repo_name` from `git remote get-url origin` or the folder path.
- For "Built With" badges, only include badges for frameworks actually detected.
- If no badges are applicable, omit the entire "Built With" section.

**Writing style:**
- Use the imperative form for instructions
- Explain the **why** behind steps, not just the **what**
- Keep descriptions concise and actionable
- Use code blocks with proper language tags
- Replace all placeholder values with actual detected or user-provided values

### Step 4 — Output

Save the file as `README.md` in the workspace root. If a README.md already exists, ask the user whether to overwrite or append.

## Output Template

Use this as your base template. Adapt sections based on what you detect:

```markdown
# [Project Title]

[Project description — one or two sentences, written by you based on your analysis and user input.]

{% if tech_stack_detected %}
### Built With

{% for framework in detected_frameworks %}
* [![{{ framework.name }}][{{ framework.slug }}-badge]][{{ framework.slug }}-url]
{% endfor %}
{% endif %}

{% if project_is_installable %}
<!-- GETTING STARTED -->
## Getting Started

### Prerequisites
[List detected prerequisites with install commands]

### Installation
[Step-by-step install instructions based on the detected package manager]
{% endif %}

{% if project_has_executable_code %}
<!-- USAGE EXAMPLES -->
## Usage
[Provide concrete usage examples based on the project type]
{% endif %}

{% if user_wants_contributing %}
<!-- CONTRIBUTING -->
## Contributing
[Link to .github/CONTRIBUTING.md or write brief guidelines]
{% endif %}

<!-- MARKDOWN LINKS & IMAGES -->
{% if github_repo %}
[contributors-shield]: https://img.shields.io/github/contributors/[username]/[repo].svg?style=for-the-badge
[contributors-url]: https://github.com/[username]/[repo]/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/[username]/[repo].svg?style=for-the-badge
[forks-url]: https://github.com/[username]/[repo]/network/members
[stars-shield]: https://img.shields.io/github/stars/[username]/[repo].svg?style=for-the-badge
[stars-url]: https://github.com/[username]/[repo]/stargazers
[issues-shield]: https://img.shields.io/github/issues/[username]/[repo].svg?style=for-the-badge
[issues-url]: https://github.com/[username]/[repo]/issues
{% endif %}
[linkedin-shield]: https://img.shields.io/badge/-LinkedIn-black.svg?style=for-the-badge&logo=linkedin&colorB=555
[linkedin-url]: https://linkedin.com/in/[username]
{% if screenshots_provided %}
[product-screenshot]: images/screenshot.png
{% endif %}
{% if tech_stack_detected %}
[Framework-badge]: https://img.shields.io/badge/[name]-[color]?style=for-the-badge&logo=[logo]&logoColor=[color]
[Framework-url]: [url]
{% endif %}
```

## Common Framework Badges

Use these shield definitions when the corresponding framework is detected:

| Framework | Badge URL | Logo | Color |
|-----------|-----------|------|-------|
| Next.js | `https://img.shields.io/badge/next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white` | nextdotjs | white |
| React | `https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB` | react | 61DAFB |
| Vue.js | `https://img.shields.io/badge/Vue.js-35495E?style=for-the-badge&logo=vuedotjs&logoColor=4FC08D` | vuedotjs | 4FC08D |
| Angular | `https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white` | angular | white |
| Svelte | `https://img.shields.io/badge/Svelte-4A4A55?style=for-the-badge&logo=svelte&logoColor=FF3E00` | svelte | FF3E00 |
| Laravel | `https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white` | laravel | white |
| Bootstrap | `https://img.shields.io/badge/Bootstrap-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white` | bootstrap | white |
| jQuery | `https://img.shields.io/badge/jQuery-0769AD?style=for-the-badge&logo=jquery&logoColor=white` | jquery | white |
| Python | `https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white` | python | white |
| Go | `https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white` | go | white |
| Rust | `https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white` | rust | white |
| Docker | `https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white` | docker | white |
| TypeScript | `https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white` | typescript | white |
| Node.js | `https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white` | nodedotjs | white |
| .NET | `https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white` | dotnet | 512BD4 |
| FastAPI | `https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white` | fastapi | white |
| Django | `https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white` | django | white |
| Flask | `https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white` | flask | white |
| Tailwind CSS | `https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white` | tailwindcss | white |
| PostgreSQL | `https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white` | postgresql | white |
| MongoDB | `https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white` | mongodb | white |
