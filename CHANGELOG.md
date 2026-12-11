# Changelog

## v1.0.0 (2026-12-11)

First version, written from the Hermes Agent documentation (v1.0.0, December 2026).

- Baseline: Docker terminal backend, only the working directory mounted, no host variables in the container, `deny` rules on git commands that destroy work or rewrite history, approval needed for memory saves.
- Guidelines for real or critical secrets: keep them outside the project.
- Profile for read-only data, with kernel-enforced read-only mounts.
- Example of team rules on actions on external systems.
- Example of administrator-pinned rules (managed scope).
- All configs shown in the README.
