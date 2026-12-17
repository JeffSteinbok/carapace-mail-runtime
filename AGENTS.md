# Agent instructions

- Use a pull request for every change. Never push directly to `main`, including force pushes.
- Never bypass branch protection or rulesets, or ask anyone to bypass them. Never use an admin merge or `--admin`.
- Wait for all required checks to pass before merging. Never enable auto-merge to skip the wait.
- Never commit secrets or tokens.

## Versions and releases

Never commit version changes to `main` by hand or push tags. Releases are made with the Release workflow (Actions tab): the next version is derived from the latest release, the version is set only in the CI runner, and the tag is created with the GitHub release. Nothing is pushed to `main`, so `package.json` on `main` may lag the released version.

## Local checks

Use Node.js 24 and run `npm ci`, `npm run build`, then `npm test`.
