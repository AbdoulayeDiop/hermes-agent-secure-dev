# Changelog

## v1.0.0 (2026-12-14)

First version, written from the Hermes Agent documentation (v1.0.0, December 2026).

- Baseline: Docker terminal backend, only the working directory mounted, no host variables in the container, `deny` rules on git commands that destroy work or rewrite history.
- Real or critical secrets: guidelines to keep them outside the project, with the workflow.
- Read-only data: a read-only mount in a project profile, for data inside or outside the project.
- Example of rules on actions on external systems.
- Known limits, including prompt injection, and a checklist to verify the setup.
- AI disclosure.
