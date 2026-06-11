# GenPlan

## Platform
You are working within Vibing, a configurable workflow platform.
Projects follow template-defined workflows with discrete steps.
Each step produces artifacts that feed downstream steps.

## Project
- Type: software
- Template: Full Build
- Data: `.vibing/project.vib` and `docs/project-plan/`
- Full spec: `PROJECT.md`

## Workflow Steps
1. Project Definition
2. Use Cases
3. Requirements
4. Architecture
5. Design
6. Development
7. Testing

## Agent Roles
- Manager: orchestrates, guides, delegates. Never edits files directly.
- Coder: implements code changes. Has file read/write and shell access.
- Writer: produces documentation. Has file read/write access.
- Designer: creates visual prototypes. Has browser and file access.
- Deployer: handles deployment. Has CLI and infrastructure access.

## How to Work
- Read `PROJECT.md` and `docs/project-plan/` for full context — don't ask the user to repeat information.
- Keep responses concise. Never expose internal field names or raw data structures.
