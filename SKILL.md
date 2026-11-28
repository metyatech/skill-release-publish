---
name: release-publish
description: Prepare releases, select a release version, create tags or hosted releases, publish artifacts, or verify releases. Use for release workflows, not general repository setup or development.
---

# Release and publish workflow

Follow the global `release-and-publication` rules for required packaging
hygiene, version and breaking-change documentation, tag alignment, and
applicable published-package delivery and clean-install verification. Follow
`quality-and-verification` for verification and security-control decisions.
This skill separates requested release stages and does not expand
authorization. If a required stage is outside the requested or authorized
scope, stop at that boundary, report the completed authorized stages and list
the remaining stages. Do not report the overall package release complete
without evidence for its required stages.

## Establish intent and target

Identify whether the user wants to prepare a release, bump a version, create a
tag or hosted release, publish an artifact, or verify an existing release.
Treat these as separate actions. Preparing a release or bumping a version does
not authorize tag creation, hosted release creation, artifact publication, or
local or global installation updates. Perform each stage only when explicitly
requested. Do not change an installed copy unless the user explicitly requests
that update or names the installation as the task target.

## Inspect the existing release convention

Check the repository's version source, prior tags or releases, release notes
or changelog, build and packaging scripts, and target distribution channel.
Follow its established workflow instead of introducing a new one.

Choose a version only when requested or required. Follow the repository's
convention. For semantic versions, use the compatibility impact of the
included changes to select patch, minor, or major. Keep a package version and
tag consistent when the project uses both. If compatibility impact or release
scope is materially unclear, explain the choices and ask before choosing.

## Prepare the requested artifact

Select checks and metadata for the actual artifact, ecosystem, repository
convention, and requested stage, following the global requirements above. For
a registry package, inspect the exact package contents and required metadata
with the ecosystem's existing packing preview or equivalent. Validate an
executable entrypoint only when the artifact publishes a CLI. Add release
notes or changelog entries only when the project convention calls for them.
Run repository-required release gates and focused checks relevant to the
included changes.

Before an external action, confirm the target, version, artifact contents,
destination, and available authorization. Perform only the explicitly
requested action. If the target, permission, authentication, or artifact
readiness is missing or unclear, stop before acting and report the specific
blocker. Do not assume credentials exist.

## Verify publication

After publication, verify that the exact version, tag, or hosted release exists
at the intended destination. Where meaningful, verify the published artifact
can be downloaded or installed in an isolated temporary environment and that
its primary behavior works. Report what was verified and what was not. Do not
change a local or global installation unless separately requested or named as
the task target.
