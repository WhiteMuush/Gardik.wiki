# Development

How to contribute to Gardik and pass the gates CI enforces.

## Local gates

One command runs every quality gate, the same one CI runs:

```bash
npm run check                      # every gate below, under a minute
make check                         # npm run check, integration tests, schema drift, build
```

`npm run check` runs, and reports every failure in one pass:

- lint with zero warnings, code files capped at 200 lines (tests included),
  and type-aware promise rules: no floating or misused promise, and every
  `switch` over a union lists all its members. A promise handed to a JSX event
  prop is written `() => void handler()`, so the dropped promise is explicit;
- Prettier formatting (`npm run format` fixes it);
- type check and Prisma schema validation;
- unit tests with a coverage floor on `src/lib` (it can only go up);
- knip: unused files, exports, scripts and dependencies;
- version consistency: the Node major of `.nvmrc` everywhere, no hardcoded
  release number in the README;
- license gate, production `npm audit`, ASCII-only tree (the commit hook only
  sees added lines, and French comments, box-drawing separators and em dashes
  had slipped in before it existed);
- gitleaks over the whole git history, shellcheck over every shell script, and
  a Trivy config scan of the Dockerfiles (HIGH and CRITICAL). Trivy has no
  scanner for compose files, so `compose.yml` is not covered;
- the commit content checks of the hooks, re-run over the branch since
  `origin/develop`, so a commit made with `--no-verify` is still caught.

The scanners must be installed locally (`gitleaks`, `shellcheck`, `trivy`): a
missing one fails its gate rather than skipping it. CI installs pinned versions
in the quality job.

`make check` adds what needs the local database (`make db-up`):

- the integration tests (`npm run test:integration`, about 40 seconds), which
  read `.env.local` like `prisma.config.ts` does;
- the schema drift check (`scripts/check-schema-drift.mjs`): `prisma migrate
  diff` replays `prisma/migrations` in a `<database>_shadow` database it creates
  once, and fails when the result differs from `schema.prisma`, that is a schema
  change committed without its migration.

E2E and CodeQL stay in CI only, too heavy for a local run.

The license gate (`scripts/check-licenses.mjs`, `npm run licenses`) works this way:

- It reads `package-lock.json`, not `node_modules`: every lock entry carries its
  license, so the result needs no install and is the same on every platform,
  whereas `node_modules` holds different optional binaries on Linux and macOS.
- It covers the runtime tree only. Entries marked `dev: true` never reach a
  deployed artifact: a copyleft build tool is not a distribution problem, a
  copyleft runtime dependency is.
- It is an allowlist. A license nobody reviewed fails the check and must be
  added on purpose, so a new AGPL transitive stops a merge instead of landing
  unnoticed. `npm run licenses:write` regenerates `THIRD-PARTY-NOTICES.md`.

The **pre-push hook runs it**, so a push that would fail CI is stopped
locally. Do not bypass it with `--no-verify`.

Tests that need more than the unit suite:

```bash
npm run build                      # build without real secrets
npm run test:integration           # vitest integration tests (needs the DB)
npm run test:e2e                   # playwright end-to-end
```

Unit tests sit next to the code as `*.test.ts`; integration tests that need a
real database use `*.itest.ts` and run under a separate Vitest config.

Format with Prettier (`npm run format`); the check rejects unformatted files.
The pure formatting commit is listed in `.git-blame-ignore-revs`; run
`git config blame.ignoreRevsFile .git-blame-ignore-revs` once so local
`git blame` skips it too (GitHub already does).

## Conventions (from AGENTS.md)

- **Scope discipline:** fix only what is asked, no adjacent refactors, no
  premature abstractions, no feature flags or compat shims for removed code.
- **Comments:** only when the *why* is non-obvious, as one sentence on one
  line. The added-line checks block any longer comment block in JS, TS and
  shell scripts.
- **Error handling:** validate only at system boundaries (user input, external
  APIs); trust framework guarantees.
- **ASCII only** in source and docs. No em dash, no accented characters. The
  compliance workflow blocks non-ASCII.
- **Secrets:** never hardcode tokens/keys; never log passwords, tokens, or PII.
- **Dependencies:** do not add one without clear need; new deps must not
  introduce high/critical advisories. CI blocks on the production tree
  (`npm audit --audit-level=high --omit=dev`) and reports the full tree
  without blocking.

## Branches

Work lands on `develop` and reaches `main` by pull request. Both branches run
the full CI workflow and both are protected by the aggregate `ci` check.

## Commits and PRs

Follow [Conventional Commits](https://www.conventionalcommits.org/):

- Subject 50 characters or fewer.
- No `Co-Authored-By` lines.
- Body only when the *why* is not obvious from the diff.
- The **PR title** is the gate CI validates (squash merge uses it), so it must
  be a valid Conventional Commit.

## CI workflows

| Workflow | Trigger | Jobs |
| --- | --- | --- |
| **CI** (`ci.yml`) | push + PR to `main` and `develop` | quality (`npm run check`), build, integration (UTC and Europe/Paris), e2e (Playwright), aggregated `ci` gate |
| **Security** (`security.yml`) | push + PR + weekly | npm audit, license gate, Gitleaks, TruffleHog, dependency review |
| **Compliance** (`compliance.yml`) | PR to `main` and `develop` | PR-title check, added-line content checks, CODEOWNERS check |
| **CodeQL** (`codeql.yml`) | push + PR | static analysis |
| **Docker image** (`docker-publish.yml`) | `vX.Y.Z` tag, or manual for `edge` | waits for approval (`dockerhub` environment), then build, Trivy scan, push to Docker Hub with an SBOM attestation, and a check that the pushed layers are the scanned ones |
| **Image scan** (`image-scan.yml`) | daily, manual, or a PR that edits it | Trivy scan of the published `latest` image: findings go to the Security tab, and a fixable HIGH or CRITICAL fails the run |
| **Cache cleanup** (`cache-cleanup.yml`) | after each CI run on `main` or `develop`, daily, manual, or a PR that edits it | `scripts/cache-prune.sh`: deletes the Actions caches of closed pull requests and keeps only the newest key of each cache family per branch, so the repository stays under its 10 GB cache quota (`DRY_RUN=1` lists without deleting) |

The `ci` job is the aggregate status check; it is green only when quality,
build, integration and e2e all pass. The `protect-main-develop` ruleset requires it
on `main` and `develop`, so a red pull request cannot be merged.

Every action in the workflows is pinned to a full commit SHA, with its version in
a comment (`uses: actions/checkout@<sha> # v7.0.1`). The repository setting that
requires it is on, so a workflow that references an action by tag or branch fails
before it starts. Dependabot keeps the SHA and the comment up to date.

## Git hooks

`npm install` runs `prepare` (`.githooks/install.sh`), wiring local hooks that
mirror the CI compliance checks (commit-message validation, added-line content
scans). This catches issues before you push.

## Project conventions worth knowing

- Node is pinned to 26 (`.nvmrc` and `engines`). The `make`
  targets select it automatically via nvm, so they work even when your shell's
  default Node differs; otherwise run `nvm use`.
- The seed and re-encryption scripts load `.env.local` through Node's own
  `--env-file-if-exists` flag. Shell variables
  still win over the file, and a missing file is not an error.
- The Prisma client regenerates on `npm install` (`postinstall`).
- `npm run dev` only **warns** about pending migrations; it never applies them.
  Run `npm run db:migrate` yourself after pulling a new migration. The Docker
  path (`make up`) applies migrations and seeds on every start.

See [[Getting Started]] for environment setup and [[Configuration]] for
variables.
