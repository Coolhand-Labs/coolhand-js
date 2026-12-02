# Contributing to CoolhandJS

Thank you for your interest in contributing to CoolhandJS!

## Guidelines

- **Open an issue first** for significant changes to discuss your approach
- **Keep PRs focused** - one feature or fix per pull request
- **Write tests** for new functionality and ensure existing tests pass
- **Follow the code style** - run `pnpm run lint` and `pnpm run format` before committing
- **Update documentation** if your changes affect the public API

## Local Build

```bash
# Clone the repository
git clone https://github.com/coolhandlabs/coolhand-js.git
cd coolhand-js

# Install dependencies (pnpm is pinned via Corepack: run `corepack enable` once)
pnpm install

# Build the library
pnpm run build

# Output will be in dist/coolhand.min.js
```

## Development

### Setup

The pnpm version is pinned by the `packageManager` field in `package.json`; run `corepack enable` once per machine and Corepack uses that version.

```bash
pnpm install
```

pnpm 11 needs Node 22.13 or newer. The published package still supports the older Node versions listed in CI: `test.yml` installs with a current Node, then runs the tests and build on each matrix Node by calling the Jest and webpack binaries directly instead of through `pnpm run`.

### Commands

```bash
# Development server (http://localhost:3333)
pnpm run dev

# Build production version
pnpm run build

# Build development version
pnpm run build:dev

# Type checking
pnpm run typecheck

# Linting
pnpm run lint
pnpm run lint:fix

# Formatting
pnpm run format
pnpm run format:check

# Run tests
pnpm test
pnpm run test:watch
pnpm run test:coverage

# Clean dist folder
pnpm run clean
```

### Testing

Open `examples/index.html` after running `pnpm run dev` to test the widget with various content types. The dev server runs on `http://localhost:3333`.

Unit tests use Jest with jsdom. Run `pnpm test` to execute the test suite.

#### HTTPS for Local Development (macOS)

If you need to test secure cookies (fingerprinting) locally, you can enable HTTPS:

1. Install mkcert: `brew install mkcert`
2. Run the setup script: `./setup-https.sh`
3. Start the dev server: `pnpm run dev`
4. Access via: `https://localhost:3333`

The dev server automatically detects the presence of `localhost.pem` and `localhost-key.pem` certificates and enables HTTPS.

## Feature Documentation

Feature internals (API payload/field reference, fingerprinting cookie format, auto-highlight behavior, widget placement CSS architecture, TypeScript usage) live under [`docs/`](docs/) — see the [Documentation section](README.md#documentation) in the README for the full list.

## Releasing

Releases are published to npm automatically by [`.github/workflows/publish.yml`](.github/workflows/publish.yml) when a `vX.Y.Z` tag is pushed, using npm Trusted Publishing (OIDC) with provenance — there is no `NPM_TOKEN` and maintainers should **not** run `npm publish` locally, since that would race or double-publish against CI.

To cut a release:

1. Run the `/prep-release` Claude Code skill (`.claude/skills/prep-release/SKILL.md`). It triages open PRs and merges the ones you choose, then opens a `release/vX.Y.Z` PR containing the changelog entry, the version bump (`package.json` and the version strings in the README and `docs/`), and a security review, after running the full lint/typecheck/test/build/bundle/a11y gate. Feature and fix PRs never edit `CHANGELOG.md` or `package.json`'s version — this step owns both.
2. Review and merge that release PR into `main`.
3. Tag the merge commit `vX.Y.Z` and push only that tag: `git tag vX.Y.Z && git push origin vX.Y.Z`. (Avoid `git push --tags`, which pushes every local tag and would trigger a publish run for any stray one.) The `publish` job waits on the `npm-publish` environment, which has a 15-minute wait timer (no required reviewer), so it starts on its own after that.
4. `publish.yml` builds, tests, and verifies the tag matches `package.json`'s version before publishing — a mismatch fails the workflow instead of publishing. [`release.yml`](.github/workflows/release.yml) runs independently off the same tag to cut the GitHub Release with build artifacts attached.

Steps 2–4 plus the hand-written release notes can be done by the `/finish-release` Claude Code skill (`.claude/skills/finish-release/SKILL.md`) once you've reviewed the release PR: it checks the PR, version strings and CI are all green, squash-merges, pushes only the tag, waits for `release.yml` to create the GitHub Release, and puts the notes above GitHub's generated list. It never runs `npm publish`; CI does.

### One-time setup (already done for this repo)

Publishing depends on registry- and repo-side configuration that isn't part of the workflow file itself:

- An npm Trusted Publisher configured for the `coolhand` package, pointing at this repo and the `publish.yml` workflow.
- A GitHub Environment named `npm-publish` (referenced by the workflow's `publish` job) protecting the publish step.
