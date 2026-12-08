# Contributing to @vllnt/convex-buckets

Thanks for your interest in contributing!

## Development Setup

```bash
pnpm install
pnpm build
pnpm typecheck
pnpm lint
pnpm test:coverage
```

Use `pnpm build:codegen` only when you need to regenerate checked-in Convex
`_generated` files and have access to the selected Convex project.

## Testing

Tests use [`convex-test`](https://docs.convex.dev/testing) with the
`@edge-runtime/vm` environment:

```bash
pnpm test           # single run
pnpm test:watch     # watch mode
pnpm test:coverage  # enforced 100% on covered files
```

Coverage is gated at 100% (`vitest.config.mts`). Every public method needs a
happy-path test **and** at least one adversarial test (auth-denied, invalid
input, boundary).

## Code Style

- Prettier + ESLint (run `pnpm lint` before submitting)
- `convexNode` from `@vllnt/eslint-config/convex-node` enforces: namespace
  separation, snake_case filenames, no bare `v.any()`, require returns
  validators, no N+1 queries
- No `any` — use `unknown` + type guards
- Explicit return types on public APIs
- Mutations in `mutations.ts`, queries in `queries.ts`, validators in
  `validators.ts`

## Pull Requests

- Target `main`
- One logical change per PR
- Include tests for new behavior or bug fixes
- Ensure all checks pass:
  `pnpm typecheck && pnpm lint && pnpm test:coverage && pnpm build`

## Dependencies

Dependency updates are a manual pass under the 7-day rule: pnpm installs no
release younger than 7 days (`minimumReleaseAge` in `pnpm-workspace.yaml`,
`@vllnt/*` excluded). No update bot runs on this repository; GitHub's own
security alerts stay on.

## Releases

Maintainers only. Every publish runs in `.github/workflows/publish.yml` with npm
trusted publishing and provenance; nothing is published from a local machine.

- Canary (`@canary`): every push to `main` publishes one; you can also run the
  workflow manually on `main`.
- Stable (`@latest`): merge a PR that sets `package.json` `version` and adds a
  matching `## [X.Y.Z]` entry to `CHANGELOG.md`, then push the tag `vX.Y.Z` on
  that `main` commit.

If a stable run fails after the npm publish step, re-run it after fixing the
cause: the publish step skips versions that already exist. Never move or delete
a pushed tag, and never bump the version to hide a partial release. If npm holds
a version whose tarball differs from the tagged commit, stop and verify
integrity first.

## Reporting Issues

Use [GitHub Issues](https://github.com/vllnt/convex-buckets/issues). For
security vulnerabilities, see [SECURITY.md](./SECURITY.md).
