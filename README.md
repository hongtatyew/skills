# Architecture Designer Workspace

This repository contains the implementation and evaluation framework for the `architecture-designer` skill. It is designed to benchmark the skill's ability to design software architectures across various scenarios.

## Project Structure

- `skills/`: Contains the implementation of the `architecture-designer` skill.
    - `architecture-designer/`: The core skill implementation, including `SKILL.md` and associated evaluations.
- `architecture-designer-workspace/`: A collection of evaluation workspaces.
    - `iteration-X/`: Specific iterations of evaluation runs.
        - `[scenario-name]/`: A specific software design scenario (e.g., `fitness-mobile-uncertain-backend`, `python-etl-existing`, `restaurant-saas-new-project`).
            - `with_skill/`: Results and metrics when the `architecture-designer` skill was used.
            - `without_skill/`: Baseline results and metrics without the skill.

## Evaluation Scenarios

The workspace includes several scenarios to test different architectural challenges:

- **Fitness Mobile (Uncertain Backend):** Tests design under backend uncertainty.
- **Python ETL (Existing):** Tests design/refactoring for an existing ETL pipeline.
- **Restaurant SaaS (New Project):** Tests greenfield project design for a SaaS application.

## How to Use

This repository is primarily used for running and analyzing evaluations of the architecture design skill. Detailed instructions for running specific evaluations can be found within the respective iteration directories.
