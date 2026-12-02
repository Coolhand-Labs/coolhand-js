# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [0.6.2] - 2026-12-02

Hardening fixes from a whole-package security review, plus dependency and CI-action updates and a switch of the contributor tooling from npm to pnpm. No public API or option changes.

### Security

- A stored partial-feedback entry (`data-coolhand-partial-feedbacks`) with a negative, fractional, or inverted (`startOffset` greater than `endOffset`) range is now dropped instead of reaching `Range.setStart`. Previously such an entry on any element threw an `IndexSizeError` out of `init()`, which stopped the remaining elements from attaching and left the auto-attach `MutationObserver` uninstalled for the page. Migration note: entries with invalid offsets are now ignored rather than restored.
- Calling `init()` again without `clientUniqueId` or `creatorUniqueId` now clears the values from the earlier call, matching how the other options already reset. Previously a previous user's IDs stayed attached to new feedback after a logout/login in a single-page app that re-initializes the widget.
- A `FeedbackWidget`'s document-level `click` and `keydown` listeners are now removed when the widget is destroyed (`detach()` or re-init). Previously they kept the destroyed widget and its element alive and could still act on them.

### Fixed

- `destroy()` now also drops the destroyed partial-feedback managers, so a later `attachPartialFeedback()` on the same element creates a fresh manager instead of returning the destroyed one.

### Changed

- Contributor tooling and CI now use pnpm (`packageManager` is pinned in `package.json`; `package-lock.json` is replaced by `pnpm-lock.yaml`). The published package and its install instructions are unchanged, and the build output is byte-identical. Contributors need Node 22.13 or newer to run pnpm; the package itself is still tested on Node 18, 20 and 22 (#102)
- Development tooling now needs newer Node versions: ESLint 10 requires Node 20.19 or newer, and webpack-dev-server 6 (`pnpm run dev`) requires Node 22.15 or newer. Neither affects the shipped bundle or the supported browser and consumer environments (#111, #107)

### Internal

- Bumped dev dependencies: jest, prettier, `@babel/core`, terser, eslint 10 with typescript-eslint 8.74 (the lockfile's old typescript-eslint blocked ESLint 10, so the two are bumped together and `@eslint/js` is now declared explicitly), webpack-dev-server 6.1, and transitive dev-server and build packages (http-proxy-middleware, fast-uri, launch-editor, follow-redirects, compression, handlebars, proxy-addr, shell-quote, cross-spawn, qs, express, websocket-driver, webpack-dev-middleware). Several of these clear high and critical advisories in the dev-server toolchain; none are shipped dependencies (#103, #98, #97, #96, #95, #94, #93, #92, #87, #86, #73, #105, #106, #107, #108, #109, #110, #111)
- Bumped the `actions/setup-node`, `actions/upload-artifact`, `actions/download-artifact` and `softprops/action-gh-release` GitHub Actions (still pinned by commit SHA) (#100, #91, #90, #89)
- Reformatted `src/` with prettier 3.9.8 (formatting only)

### Documentation

- Renamed the contributor instructions file `CLAUDE.md` to `AGENTS.md` and updated references (#84)
- The `prep-release` skill now credits outside and first-time contributors (#99)

## [0.6.1] - 2026-09-19

Security and robustness fixes to the widget, plus the publish pipeline, CI hardening, and dependency updates. No public API or option changes.

### Security

- Stored explanation text is no longer interpolated into `innerHTML` when the summary or partial-feedback edit panel reopens. Previously a value containing `</textarea><img onerror=...>` in the `data-coolhand-explanation` or `data-coolhand-partial-feedbacks` attribute (host-writable, and persisted from user-typed text) re-parsed as live markup. It is now set through `textarea.value`.
- Feedback IDs are URL-encoded when building PATCH URLs, so an ID from an API response or attribute can no longer add path segments or a query string to a request that carries the `X-API-Key` header.

### Fixed

- Malformed entries in the `data-coolhand-partial-feedbacks` attribute (`null`, missing `range`, unknown `feedbackType`, non-string `explanation`) are now dropped with a warning instead of throwing out of `init()` and silently disabling auto-attach for the page. Migration note: entries that lack a valid `feedbackType` are now ignored rather than restored.
- Reading or writing `document.cookie` in a context that blocks it (for example a sandboxed iframe) no longer throws; the fingerprint is skipped, as documented.
- Calling `init()` again now disconnects the previous auto-attach `MutationObserver` instead of leaving it running, and `init()` returns `false` with a warning when there is no `document` (server-side rendering) instead of throwing.

### Added

- npm Trusted Publishing (OIDC) workflow that publishes with provenance when a `vX.Y.Z` tag is pushed, after verifying the tag matches `package.json`'s version (#53)
- `SECURITY.md` vulnerability reporting policy, `.github/CODEOWNERS`, and weekly Dependabot updates for npm and GitHub Actions (#53)

### Changed

- CI workflows now declare least-privilege `permissions:`, pin every GitHub Action by commit SHA, and run `npm audit --omit=dev --audit-level=high` in the lint job (#53)

### Documentation

- Documented the release process in `CONTRIBUTING.md` and `CLAUDE.md`, and added the `/loop-review` and `/prep-release` maintainer skills (#71)

### Internal

- Updated dev dependencies and GitHub Actions: `actions/checkout` 7.0.1, `actions/setup-node` 7.0.0, `actions/upload-artifact` 7.0.1, `actions/download-artifact` 8.0.1, `softprops/action-gh-release` 3.0.2, `ts-loader` 9.6.2, `jest-environment-jsdom` 30.4.1, plus transitive lockfile bumps (`shell-quote`, `fast-uri`, `@humanfs/node`, `browserslist`, `baseline-browser-mapping`, `js-yaml`, `brace-expansion`) (#52, #54, #55, #56, #57, #58, #60, #61, #66, #67, #68, #69, #70, #72)

## [0.6.0] - 2026-07-20

### Added

- Feedback regions support (#18, #19)
- `apiUrl` config option to override the feedback API endpoint (#36)
- `data-coolhand-manual-attach` attribute to opt out of auto-attach scanning (#43, #49)

### Fixed

- Declared exports now match the UMD runtime (default export only) (#37)

### Changed

- Auto-attach empty-content skips now log at `console.debug` instead of a louder level (#44, #48)

### Documentation

- Documented auto-attach's retry limitation and split docs into `docs/` (#45, #46)
- Documented HTTPS local-dev setup (#16)

## [0.5.0] - 2026-01-25

Initial tracked release in this changelog.
