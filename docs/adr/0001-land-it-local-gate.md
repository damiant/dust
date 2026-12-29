# 1. land-it runs a local gate before the commit

Date: 2026-12-29

## Status

Accepted

## Context

The `land-it` skill (`.agents/skills/land-it/SKILL.md`) commits the current work and opens a PR. It is based on the Tarsk `land-it` skill, which does no local checks because its pre-commit hook runs the checks.

The Git hooks do not run in Dust. Husky is version 9 (`core.hooksPath` is `.husky/_`), but the hooks are set in the Husky 4 `"husky": { "hooks": ... }` block in `package.json`. Husky 9 ignores that block, and there is no `.husky/pre-commit` file. So lint-staged, lint, and Prettier do not run on commit.

CI (`.github/workflows/app.yml`) runs `bun run lint`, `bun run test --run`, and `bun run build-prod` on each PR. Lint and tests take a short time on a local machine. A CI failure costs a full round trip.

There is no image hosting for PR screenshots in this repo.

## Decision

- Before the commit, land-it runs `bunx lint-staged`, `bun run lint` (0 errors), and `bun run test --run`.
- land-it does not run `bun run build-prod`, because it needs `SENTRY_AUTH_TOKEN` and uploads source maps. CI runs it.
- In the agent sandbox, `ng` commands use a scratch `HOME`, because the sandbox cannot load `~/.angular-config.json`.
- UI screenshots stay in the Tarsk conversation. The PR body says where they are.
- land-it does not change version numbers or `changelog.md`. A release is separate work.

## Consequences

- If someone repairs the Husky 9 hooks later (a `.husky/pre-commit` file), the land-it gate runs the same checks two times. Then remove the lint-staged and lint steps from land-it and update this ADR.
- If the repo gets image hosting, change step 4.3 of land-it to upload the screenshots and put them in the PR body.
