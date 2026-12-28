---
id: ADR-0011
title: Merging a new version to main publishes it to npm
status: proposed
date: "2026-12-28"
prd: PRD-0002
---

# ADR-0011: Merging a new version to main publishes it to npm

## Context

PRD-0002 publishes the script to npm as `whatwhy`. Until now a release was
`npm publish` run by hand from a laptop after the version bump merged. That
step is easy to forget, depends on one person's npm login, and leaves no link
between a published version and the commit it was built from. No release has a
git tag.

The version already lives in two places that a test keeps equal:
`package.json` and the script itself. A version bump is therefore always a
reviewed pull request, which makes the merge the natural release decision.

Every file here is inherited by repositories made from the template
(ADR-0006), and a long-lived npm token in repository secrets is a credential
to rotate and to leak.

## Decision

- `.github/workflows/publish.yml` runs on every push to `main`. If the
  version in `package.json` is not on npm, it runs `npm publish`, then creates
  the GitHub release and tag `v<version>` at that commit. Otherwise it does
  nothing.
- A release is made by merging a pull request that changes the version.
  Nobody publishes by hand.
- The workflow authenticates with npm trusted publishing (OIDC). The npm
  package trusts this repository and this workflow file; no npm token is
  stored anywhere.
- `prepublishOnly` still runs the tests and `whatwhy check` before anything
  is published.
- The job only runs in `conorluddy/whatwhy`. `ADOPT.md` lists the file among
  those to delete.

## Consequences

- Merging a version bump is publishing. Review of that pull request is the
  last gate, and a published version cannot be taken back.
- Each npm version carries provenance and has a matching tag and release.
- Renaming the workflow file or the repository breaks publishing until the
  trusted publisher on npmjs.com is updated to match.
- A prerelease version fails to publish, because npm refuses one without a
  dist-tag. Publishing one needs a change to the workflow.
- If the publish succeeds and the release step fails, a rerun skips both; the
  release is then created by hand.
