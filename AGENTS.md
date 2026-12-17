# Agent instructions

- Use a pull request for every change. Never push directly to `main`, including force pushes.
- Never bypass branch protection or rulesets, or ask anyone to bypass them. Never use an admin merge or `--admin`.
- Wait for all required checks to pass before merging. Never enable auto-merge to skip the wait.
- Never commit secrets or tokens.

## Versions

Change package versions only through a normal pull request. The manual
[Release workflow](.github/workflows/release.yml) currently pushes a version
commit and tag directly, then publishes to npm and drafts a GitHub release.
Do not run it to change the version.

## Local checks

Use Node.js 24 and run `npm ci`, `npm run build`, then `npm test`.
