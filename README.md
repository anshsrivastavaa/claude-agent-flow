# claude-agent-flow

Agentic build flow: open a GitHub issue, tag `@claude`, and Claude Code reads the
issue, makes the changes, and opens a pull request for review. Reply on the
issue or PR with more `@claude` comments to have it revise and push updates.

## How it works

1. Open an issue describing what you want built, mentioning `@claude` in the
   title or body (or comment `@claude ...` on an existing issue/PR).
2. The `Claude Code` workflow (`.github/workflows/claude.yml`) picks it up,
   runs Claude Code against the repo, and pushes a branch + PR with the
   changes.
3. Review the PR. Leave `@claude` review comments to request changes — Claude
   Code will read them and push updates to the same branch.
4. Merge when you're happy.

## Setup

This repo needs one secret configured before the workflow will run:

- **Settings → Secrets and variables → Actions → New repository secret**
  - Name: `ANTHROPIC_API_KEY`
  - Value: an API key from the [Anthropic Console](https://console.anthropic.com/)

No other setup is required — the workflow uses the default `GITHUB_TOKEN` with
`contents`, `pull-requests`, and `issues` write permissions.
