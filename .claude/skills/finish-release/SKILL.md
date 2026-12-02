---
name: finish-release
description: |
  Finishes a release from its open release-prep PR (from /prep-release):
  squash-merges that PR, creates and pushes the vX.Y.Z tag on the merge
  commit, waits for the Release workflow to create the GitHub Release, then
  adds hand-written release notes above GitHub's generated list. Pushing the
  tag triggers the Publish workflow (npm Trusted Publishing), so this is the
  step that ships the package. Use when the user types /finish-release, asks
  to "merge and tag the release", "publish the release notes", "ship
  v0.x.y", or has just reviewed the release-prep PR.
user_invocable: true
version: 1.0.0
---

# Finish Release

The counterpart to `/prep-release`. That skill stops at an open release PR and
never merges, tags or publishes; this one starts once the user has reviewed
that PR. **Invoking `/finish-release` is the user's authorization to merge the
release PR, tag, and publish.** Four steps, in this order: **merge, tag, wait
for the GitHub Release, release notes**.

coolhand-js is a browser widget published to npm as `coolhand` and built with
webpack into a UMD bundle. There is no `src/version.ts` and no lockfile
version: `webpack.config.mjs` injects the version from `package.json` at build
time, `pnpm-lock.yaml` does not record the package's own version, and a few
docs hardcode it (see Phase 1).

**What pushing the tag does.** Two independent workflows start on the same tag:

- `.github/workflows/publish.yml` (tags matching `v*.*.*`): typecheck, tests,
  build and bundle smoke test, a check that the tag matches `package.json`'s
  `version`, then `npm publish --provenance --ignore-scripts` (Trusted
  Publishing, OIDC) from the verified build artifact, in the `npm-publish`
  environment. That environment has a **15-minute wait timer** and no required
  reviewer, so it proceeds on its own.
- `.github/workflows/release.yml` (tags matching `v*`): tests, build, bundle
  smoke test, then `softprops/action-gh-release` **creates the GitHub Release**
  with `generate_release_notes: true` and attaches `dist/coolhand.js`,
  `coolhand.min.js` and their `.map` files. This skill therefore never runs
  `gh release create`: it waits for that release and edits its notes.

The ruleset "only maintainers can tag" is active, and `main` requires review,
which is what `--admin` in Phase 2 covers.

## Phase 1: Preconditions (abort on any failure, change nothing)

1. `git fetch origin main --tags`.
2. Find the release PR: `gh pr list --state open --json
   number,title,headRefName,isDraft,mergeStateStatus,url` and pick the one whose
   head is `release/vX.Y.Z` (title `chore: release vX.Y.Z`). Zero or several
   candidates: stop and ask. If none is open but a merged one exists
   (`gh pr list --state merged --search "release vX.Y.Z" --json
   number,mergeCommit`), the user merged it by hand: skip Phase 2 and use its
   merge commit. If the tag already exists, confirm it is on that merge commit,
   then resume at Phase 4 (or Phase 5 if the release notes are already written).
3. Read everything from the PR head, not the working tree:
   `git fetch origin release/vX.Y.Z`, then `git show
   origin/release/vX.Y.Z:package.json`. Call its `version` `X.Y.Z`; the tag is
   `vX.Y.Z`. On a resume path (PR already merged), read from the merge commit
   instead, and skip the checks that no longer apply.
4. Check all of these, and stop and tell the user which one failed:
   - `X.Y.Z` is greater than the latest tag (`git describe --tags --abbrev=0
     origin/main`), and `npm view coolhand@X.Y.Z version` finds nothing (an
     npm version can never be republished).
   - Every hardcoded copy of the version on the PR head says `X.Y.Z`. CI only
     compares the tag to `package.json`, so a missed one would ship silently.
     Check with `git show origin/release/vX.Y.Z:<file>`: in `README.md` the
     pinned jsDelivr URL `coolhand@X.Y.Z`, the GitHub release-download URL
     `releases/download/vX.Y.Z/`, the `CoolhandJS.version` example and the
     "SDK version string (e.g. `"X.Y.Z"`)" line; in `docs/feedback-api.md` the
     example `"collector": "coolhand-js-X.Y.Z"`. Then `git grep -n
     "<previous version>" origin/release/vX.Y.Z -- . ':!CHANGELOG.md'
     ':!pnpm-lock.yaml'` must find nothing that refers to this package's
     version. The unpinned `cdn.jsdelivr.net/npm/coolhand/...` URL stays
     unpinned.
   - `CHANGELOG.md` on the PR head has a `## [X.Y.Z] - YYYY-MM-DD` heading and
     no `[Unreleased]` heading left open.
   - The PR is open, not a draft, `mergeable` is `MERGEABLE` (no conflicts),
     and `gh pr checks <n>` shows **every check passed** on the PR's current
     head sha: `lint` and `test (18.x)`, `test (20.x)`, `test (22.x)`. **An
     empty list ("no checks reported") is a stop, not a pass**: it means CI
     never ran on this head (a GitHub Actions outage, a dropped event), and
     nothing else verifies the release. Check githubstatus.com, tell the user,
     and do not proceed until the checks exist and pass. Pending or failing is
     also a stop. `mergeStateStatus` may be `BLOCKED` by the required-review
     rule; that is what Phase 2's `--admin` covers. Anything else non-clean
     (`DIRTY`, `BEHIND` with conflicts) is a stop.
   - The tag does not exist locally (`git tag -l vX.Y.Z`) or on the remote
     (`git ls-remote --tags origin 'vX.Y.Z*'`), and `gh release view vX.Y.Z`
     fails.

## Phase 2: Merge

1. Save the PR's current description outside the repo:
   `gh pr view <n> --json body --jq .body > /tmp/release-pr-body-vX.Y.Z.md`.
2. `gh pr merge <n> --squash --delete-branch --subject "release vX.Y.Z
   (#<n>)" --body-file /tmp/release-pr-body-vX.Y.Z.md`. The squash title has no
   `chore:` prefix (the PR's own title does); `--subject` is used verbatim, so
   keep the `(#<n>)` suffix. The default squash body would be the commit list,
   hence the explicit PR body. Add no AI attribution. Add `--admin` (the
   Phase 1 gate already established `mergeable` is `MERGEABLE` and every check
   passed, so this only overrides the required-review block). Never use it to
   get past a conflict or a failing, pending or missing check; if the merge is
   still refused, stop and report. (`--delete-branch` may print an error about
   a local branch checked out in another worktree; the remote branch is still
   deleted. Confirm with `gh pr view <n> --json state,mergeCommit`.)
3. `git fetch origin main --tags`. Get the merge commit with `gh pr view <n>
   --json mergeCommit --jq .mergeCommit.oid` and confirm it is on
   `origin/main`. Re-read `package.json`, the README pins, `docs/feedback-api.md`
   and the CHANGELOG heading at that sha (`git show <sha>:...`): they must
   still say `X.Y.Z`.

## Phase 3: Tag

1. `git tag vX.Y.Z <merge commit sha>`. Tag the merge commit, not `origin/main`
   HEAD, in case `main` moved. Lightweight, like the previous tags.
2. `git push origin refs/tags/vX.Y.Z`. Push only that ref, never `--tags`: a
   stray local tag from an aborted release would trigger its own publish run.
   Never run `npm publish` locally; CI publishes. If the push is refused by
   the "only maintainers can tag" ruleset, stop and report; do not work
   around it.
3. Verify with `git ls-remote --tags origin 'vX.Y.Z*'`. The `git push` output
   can be swallowed by the shell's output filter, so don't trust its silence;
   the line must show the merge commit.
4. Confirm both workflows actually started on the tag:
   `gh run list --event push --limit 6 --json
   name,status,headBranch,headSha`, looking for `Publish` and `Release` runs
   whose `headBranch` is `vX.Y.Z`. If neither appears after a couple of
   minutes, check githubstatus.com; a missing run is an outage or dropped
   event, not success. Tell the user and stop rather than re-pushing the tag.

## Phase 4: Release notes

`release.yml` creates the release itself, so this phase edits it; it never
creates one.

1. Wait for the Release workflow: find its run for the tag (`gh run list
   --workflow release.yml --limit 3 --json databaseId,headBranch,status,conclusion`)
   and `gh run watch <id> --exit-status`. It takes a few minutes and is not
   held back by the 15-minute publish wait timer. If it fails, stop and report
   the failing step; do not create the release by hand (the user can re-run the
   failed job). Then confirm with `gh release view vX.Y.Z --json
   name,tagName,isDraft,isPrerelease,assets,body`: not a draft, not a
   prerelease, and the assets are `coolhand.js`, `coolhand.js.map`,
   `coolhand.min.js`, `coolhand.min.js.map`.
2. Fetch the previous release as the format template: `gh release view
   v<previous> --json body --jq .body`. The convention (see v0.6.1) is the
   CHANGELOG section for the version, hand-written for the Releases page,
   followed by GitHub's generated `## What's Changed` list and `**Full
   Changelog**` link, which `release.yml` already put in the body. Build the
   hand-written part as:
   - No `## [X.Y.Z] - date` heading line; the release title is already
     `vX.Y.Z`. Start with the changelog's lead paragraph.
   - `## ` sections taken from the changelog's `### ` sections, in changelog
     order, only those with content: `Security`, `Fixed`, `Added`, `Changed`,
     `Breaking Changes`, `Deprecated`, `Documentation`, and `Thanks` last.
     Write them in plain English for someone upgrading, not as a copy of the
     changelog's terse bullets; keep migration notes verbatim in meaning.
   - Leave out `### Internal` (dependency and CI-action bumps): the generated
     `What's Changed` list below already carries each of those PRs.
   - If a release has only maintenance changes, say so in one or two
     sentences instead of padding sections.
3. **Verify every claim and every link before publishing.** Check that each
   `#N` referenced exists (`gh pr view <n>` / `gh issue view <n> --json
   state`), that every option, method, `data-coolhand-*` attribute and doc
   path named (for example `docs/attaching.md`) exists at the tag, and that
   anything marked as fixed really is. Don't describe a behavior you haven't
   read in the code or the PR. A release note that misstates scope is worse
   than a short one.
4. **Check contributor credit too.** For every `#N` PR in the changelog
   section, `gh pr view N --json author`; for each author that is neither a
   bot nor a team member (`gh api repos/{owner}/{repo}/pulls/N --jq
   .author_association` is not `MEMBER`, `OWNER` or `COLLABORATOR`), the
   changelog entry must carry `thanks @login` and the section must end with a
   `### Thanks` naming them. If that author had no commit on `main` before
   this release (`gh api
   "repos/{owner}/{repo}/commits?author=<login>&until=<previous-tag-date>"`
   is `[]`), the thanks must also say it is their first contribution. Carry
   the credit into the notes (the re-heading must not drop it). If it is
   missing from the changelog, stop and tell the user before editing the
   release, since the notes are what the contributor sees; don't edit the
   tagged changelog silently. (GitHub's generated list also `@mention`s each
   author and adds "New Contributors", which stays below your text.)
5. Write the new body to `/tmp/release-notes-vX.Y.Z.md`, outside the repo:
   your hand-written part, a blank line, then the release's **current** body
   unchanged (the generated `What's Changed` / `Full Changelog` block). If the
   current body does not start with `## What's Changed` (someone already
   edited it), stop and ask instead of overwriting.
6. `gh release edit vX.Y.Z --notes-file /tmp/release-notes-vX.Y.Z.md`. Keep
   the title, the assets and the not-a-draft, not-a-prerelease state. Confirm
   with `gh release view vX.Y.Z --json name,tagName,isDraft,isPrerelease,assets,url`
   and that `gh release list --limit 1` shows it as Latest.

## Phase 5: Report

State, in the final message:
- The merged PR number and its merge commit (or that the user had already
  merged it), and the tag on that commit.
- The release URL and its attached assets.
- Outside and first-time contributors credited in the release notes, by
  `@login` and PR (or that there were none).
- The Publish workflow run (`gh run list --workflow publish.yml --limit 1`):
  it waits 15 minutes in `npm-publish`, then publishes. Never publish by
  another route. If asked whether it's live, check `gh run view <id>` and
  `npm view coolhand version` (should print `X.Y.Z`). Once it prints `X.Y.Z`,
  the README's install links should resolve: `curl -sI
  https://cdn.jsdelivr.net/npm/coolhand@X.Y.Z/dist/coolhand.min.js` and
  `curl -sIL https://github.com/Coolhand-Labs/coolhand-js/releases/download/vX.Y.Z/coolhand.min.js`
  should both return 200 (jsDelivr can lag a few minutes behind npm). Report
  these as pending, not failed, if the publish hasn't finished.

## Rationalizations to resist

- *"The version in my working tree says X.Y.Z, close enough."* Read it from the
  PR head, then re-check at the merge commit. Tagging a stale checkout
  publishes the wrong code.
- *"No checks are listed, so nothing failed."* An empty list means CI never
  ran. Nothing else verifies the release, and a GitHub Actions outage looks
  exactly like this. Stop.
- *"The checks are probably green."* Run `gh pr checks` and read it, against
  the PR's current head sha.
- *"CI checks the version, so I can skip the consistency check."* CI compares
  the tag to `package.json` only. The README's CDN pin and download URL, and
  the `collector` string in `docs/feedback-api.md`, would ship stale, and npm
  versions can't be republished.
- *"I'll use the default squash message."* The title and body are the record of
  the release. Use `release vX.Y.Z (#N)` and the PR description.
- *"I'll tag `origin/main` HEAD, it's the same thing."* Not if `main` moved.
- *"I'll run `gh release create` to be safe."* `release.yml` creates the
  release, with the build artifacts attached. A second one fails or replaces
  it and loses the assets. Wait for the workflow and edit the notes.
- *"The changelog is already written, I'll paste it as the notes."* Check it
  against the merged PRs, drop the Internal bullets that the generated list
  already carries, and confirm every link and doc path exists.
- *"`git push` printed nothing, so it probably worked."* Run `git ls-remote`.
- *"Publish is slow, I'll publish locally."* The 15-minute wait is by design.
  Never run `npm publish` from a machine.
