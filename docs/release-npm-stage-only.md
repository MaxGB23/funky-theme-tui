# Publishing the TUI channel to npm: stage in CI, approve by human

Status: **plan, not yet implemented.** This document is written before the work starts, from the model
`funky-secure` and `funky-forge` shipped on 2026-11-07, and it is meant to be read next to
[`release-channels.md`](release-channels.md), which it partially supersedes for the npm channel.

## What changes from the current decision

`release-channels.md` decides a **manual** model — `npm stage publish` locally, `npm stage approve` with
2FA — and states its tradeoff honestly: *"manual publishes get NO Sigstore provenance badge (provenance
requires trusted-publishing OIDC from CI)"*.

That premise is correct and the conclusion no longer follows. A **trusted publisher restricted to
`npm stage publish`** gives both properties at once:

- CI stages the tarball over OIDC, so the registry attests the build with SLSA provenance;
- a maintainer still approves with 2FA, and no token exists in CI.

Measured on two packages: `funky-secure@0.10.2` and `funky-forge@0.1.0`. The attestation survives the
approval and its `resolvedDependencies` names `git+https://github.com/<owner>/<repo>@refs/tags/<tag>` with
the exact `gitCommit`, which is the only link between a commit and the bytes a user installs.

Cost of the change: one workflow, one tag filter, and a publisher to configure once per package.

## What this repository needs that the two reference packages did not

**1. The tag shape does not start with `v`.** The family uses `tui-v0.x.x`. A release workflow copied
verbatim triggers on `v*` and would never fire. Filter on `tui-v*`, and the tag guard needs a prefix
(`--prefix tui-v`) instead of assuming `^v`.

**2. There is no suite, so the gate has to be defined before the workflow.** The stage-only model rests
on one property: whatever CI stages already passed the gate. Here that gate is the prototype build
(`node prototypes/build-prototypes.mjs`), the validator (42 checks as of `0e21022`), and a packed-set
assertion — not `node --test`. Write it into `prepublishOnly`, so the gate runs inside the stage and
cannot be skipped by invoking the pipeline differently.

**3. `files` is the hard part.** Only consumables ship: `prototypes/templates/` must never be packed, and
the per-agent trees have to be mapped to the published `themes/` layout in a `prepack` step. A packed-set
check that names every expected path is the only thing that catches a regression in that mapping — a
missing directory is invisible until someone installs the package.

**4. `repository.url` must be exact, in object form,** before the first OIDC stage. Trusted publishing
compares it against the repository the workflow runs in. The manifest in `release-channels.md` still
carries an `<owner>` placeholder.

**5. No committed lockfile today.** Irrelevant while the package has no dependencies — the
`npm install --global npm@^11.15.0` in the workflow is not a project install. It becomes required the
moment CI runs `npm ci`.

## Two corrections to `release-channels.md`

1. **The npm floor.** Its "if the model flips to CI" list says `npm CLI ≥11.5.1`. That is the *trusted
   publishing* floor; `npm stage publish` arrived in **11.15.0**. With 11.5.1 the command does not exist.
   And Node 24.16 bundles npm 11.13.0, so the workflow must install npm explicitly.
2. **The 2-day expiry does apply under this model.** The current text says the trusted-publisher
   first-publish expiry "never applies to us". It does: a publisher is configured on a package that must
   exist first, so the first publication is a bootstrap, and the window runs until the first successful
   stage.

## The first publication, in order

1. Workflow, gate and guard land on `main` **before** anything touches the registry.
2. Claim the name: `npm login`, then `npm stage publish --access public` from a **detached** worktree of
   the release commit, with the manifest set to a version that will **never** ship (`0.0.1`). A staged
   version occupies the same semver index as a published one, so claiming with the release version would
   make it impossible to stage from CI.
3. Configure the trusted publisher while the package exists: GitHub Actions · this repository ·
   `release.yml` · environment empty · **`npm stage publish` only**, with `npm publish` and
   `npm dist-tag` unticked. Set publishing access to *Require 2FA and disallow tokens*.
4. Push the tag. CI runs the guard, then stages over OIDC and reports the id in the step summary.
5. Review the candidate (`npm stage download`, then read its file list against the contract) and approve
   with 2FA.
6. Verify `npm view <name> version`, `dist.integrity`, `dist.attestations` — the SLSA payload must name
   the tag and commit — and install it once as a user.
7. **Only now** reject the throwaway candidate.
8. Enable release immutability **before** creating the GitHub Release, then create it with the tagged
   commit, the `dist.integrity` and the provenance URL.

## Traps already paid for

- **Rejecting the only content of a placeholder-only package unpublishes the package** and destroys its
  trusted publisher; every later run then fails with `E401 Unable to authenticate`, which reads like a
  wrong field.
- The **24-hour lockout** after an unpublish is recoverable afterwards: stage from an **old tag whose
  number is already spent**, never the release version.
- `npm stage reject` asks for **2FA**, exactly like `approve`, so it needs a live session. A `npm login`
  session lasts two hours and expires on its own; there is no logout step.
- The `--tag` of a staged candidate is **immutable**; a different dist-tag needs a reject and a re-stage.
- **An unapproved candidate blocks that version indefinitely.** Approve or reject it deliberately; leaving
  it queued costs the version slot and leaves a tag that published nothing.
- `npm stage list` shows `validating` before `staged`. Do not approve before validation completes.
- **The stage id lives in `--json`, keyed under the package name**, and `prepublishOnly` inherits stdio,
  so the gate's output lands in the same file before npm's payload. Read that report with a module that
  has fixtures, never with an inline heredoc.
- **If the report step fails, the stage still happened**: `npm stage list` recovers the id. Do not re-push
  the tag and do not reject to "clean up".
- Do not verify releases with `npm audit signatures` — those are registry ECDSA signatures, a different
  mechanism. Verification is `dist.attestations` and the tarball itself.

## Reuse, not a third copy

`release-guard.js`, `stage-report.js`, `release.yml` and the trap list now exist twice. A third copy makes
the next last-mile fix land once and rot in the other two, silently. Put them in one place and sync them
with a `--check` that fails when a copy diverges; the reasoning is the same one `funky-secure` recorded in
its decision I-64: two copies of a fact is how two answers start to differ.
