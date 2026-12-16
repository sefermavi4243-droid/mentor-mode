# Security policy

## Supported versions

Only the latest release on `main` receives fixes.

## Reporting a vulnerability

The write guard in `hooks/guard.ts` is the core promise of this plugin. If you find a way
for the agent to write, delete or rewrite a learner's files while mentor mode is on, treat
it as a security issue.

Please report it privately through
[GitHub security advisories](https://github.com/sefermavi4243-droid/mentor-mode/security/advisories/new)
instead of a public issue. Include the tool call or shell command that got through and the
mentor mode state at the time. You can expect a first reply within a week.
