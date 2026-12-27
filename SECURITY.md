# Security policy

## Reporting a concern

Thanks for helping keep the pack safe to use. Please report security concerns privately rather than in a public issue.

Use [Report a vulnerability](https://github.com/murphytrueman/design-system-ops/security/advisories/new) on GitHub.

Include what you did, what happened, and the version from `.claude-plugin/plugin.json`.

## What to report

- A skill or command that runs code, installs a package, makes a network request or writes outside the project without asking
- Text in an inspected repository or Figma file that changes what a skill does
- A secret copied into a report or generated file
- Anything unexpected in the release workflow or the published bundle

## Supported versions

Fixes go into the latest release.

## Working with unfamiliar repositories

Skills can write files while they run, so it's good practice to review what a run changed before committing it.
