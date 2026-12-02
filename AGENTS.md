# coolhand-js

## Setup

```bash
corepack enable # once per machine; pnpm's version is pinned by `packageManager` in package.json
pnpm install
```

pnpm 11 needs Node 22.13+. `test.yml` installs with Node 24 and runs the tests and build on the Node 18/20/22 matrix by calling `node_modules/.bin/jest` and `node_modules/.bin/webpack` directly, not through `pnpm run`. If you change a test or build script's flags in `package.json`, change them in `test.yml` too.

## Verify before committing

```bash
pnpm run lint && pnpm run typecheck && pnpm test
```

This mirrors what CI runs (`.github/workflows/lint.yml` and `test.yml` run lint+typecheck and tests as separate jobs). A green run of all three means a green CI run. Before a release, also run `pnpm run test:bundle` and `pnpm run test:a11y` — `release.yml` builds and tests the actual bundle, and the accessibility suite isn't part of the default `pnpm test` gate.

For an iterative review-and-fix pass over a branch's diff, use `/loop-review`. For the release event itself (triage open PRs, merge, changelog/version, red-team, validate, open the release PR), use `/prep-release`. Once the release PR is reviewed, `/finish-release` merges it, tags, and adds the release notes (the tag push is what publishes to npm).

## Changelog and versioning

Do not add `CHANGELOG.md` entries or bump `package.json`'s `version` field on feature/fix branches or in PRs. The `/prep-release` skill is the sole owner of both — it writes changelog entries for the PRs actually shipping in a release and bumps the version once, at release time.

Per-PR changelog edits create merge conflicts across concurrent branches for no benefit, since the entries get rewritten from the final, user-approved set of merged PRs anyway. Leave `CHANGELOG.md` and `package.json`'s `version` alone in your PR.

## Running individual tools

```bash
pnpm run dev # Dev server at http://localhost:3333 (open examples/index.html to test)
pnpm run build # Production build -> dist/coolhand.min.js
pnpm run build:dev # Development build (unminified)
pnpm run typecheck # TypeScript type check (tsc --noEmit)
pnpm run lint # ESLint on src/
pnpm run lint:fix # ESLint with auto-fix
pnpm run format # Prettier --write on src/**/*.ts
pnpm run format:check # Prettier --check
pnpm test # Full Jest test suite (jsdom)
pnpm test path/to/test # Run a single test file
pnpm run test:watch # Jest in watch mode
pnpm run test:coverage # Jest with coverage report
pnpm run test:a11y # Accessibility-only tests (jest-axe)
pnpm run test:bundle # Smoke test the built dist/coolhand.min.js bundle
pnpm run clean # Remove dist/ and coverage/
```

For secure-cookie (fingerprinting) testing locally, see the HTTPS setup steps in `CONTRIBUTING.md`.

## README and docs philosophy

The README is a landing page — install, quick start, what it supports, where to go next. Keep it scannable. When in doubt, link rather than expand.

**Three rules:**

- **Auto-attach**: the one-line "just add the `coolhand-feedback` attribute" pitch and the basic `init()`/`attach()`/`detach()` API reference belong in the README. The MutationObserver mechanics — and critically, **the fact that it never retries an element that was already scanned but gains content later** — belong in `docs/attaching.md`. Do not let this limitation drift back out of the docs: it shipped undocumented once already (see #45) precisely because it lived only in implementation comments, not in either the README or `docs/`.
- **Feedback API**: the basic payload shape belongs in the README only if directly relevant to the surrounding section; the full field table, PATCH/update flow, and endpoint reference go in `docs/feedback-api.md`.
- **Fingerprinting, auto-highlight, widget placement, styling**: a short intro plus one basic code example belongs in the README. Cookie formats, edge-case tables, CSS architecture (`:host()` vs class selectors), and other implementation internals go in their own `docs/*.md` file.

**Anything requiring more than one code block to explain goes in `docs/`, not the README.** If you're adding a new feature section and it's outgrowing a single example, that's the signal to create `docs/<feature>.md` and link it from the README's `## Documentation` section rather than letting the README grow.

**Align with coolhand-node and coolhand-ruby.** Those SDKs follow this same README-vs-docs split. When adding a README section that has an equivalent there (Related Packages, the Documentation section format, Requirements/Browser Support style), match their structure and tone — the SDK family's docs should feel like siblings even though coolhand-js is a frontend widget rather than a server-side monitoring SDK.

## Discoverability (SEO / AEO)

The README is indexed by search engines and consumed by AI agents doing package research. Write headings, the package description, and feature bullets with this in mind: use full, keyword-rich terms — "AI feedback widget", "LLM output feedback", "human feedback collection", "human-in-the-loop feedback UI" — rather than abbreviations, matching the `package.json` keywords (`feedback`, `widget`, `llm`, `ai`, `human feedback`, `accessibility`). The goal is that both humans and AI agents searching for "JavaScript AI feedback widget" or "collect human feedback on LLM output" land here.
