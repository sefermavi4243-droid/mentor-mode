# Changelog

All notable changes to mentor-mode are listed here.

## Unreleased

### Added
- Contributing guide, issue templates and a pull request template.
- CI check that `portable/AGENTS.md` stays in sync with `hooks/teaching.ts`.
- Security policy for reporting write guard bypasses.
- Dependabot updates for GitHub Actions.
- `.editorconfig`, CI and license badges, and repository metadata in `package.json`.

### Changed
- CI runs with a read-only token and cancels superseded runs.

## 0.1.0 - 2026-10-20

### Added
- Write guard: the agent is blocked from writing the learner's code, including shell deletes and formatter rewrites.
- Hint ladder with a dated history of hints, reveals, solves and exams.
- `/mentor kata`: turn a real function from the repo into an exercise.
- `/mentor wrapped`: weekly card written to `.mentor/wrapped.html`.
- Portable `AGENTS.md` for agents without the plugin, generated from `hooks/teaching.ts`.
- Demo GIF in the README.

### Changed
- Line endings normalized to LF across platforms.
