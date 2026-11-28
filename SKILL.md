---
name: release-publish
description: Prepare releases, select a release version, create tags or hosted releases, publish artifacts, or verify releases. Use for release workflows, not general repository setup or development.
---

# Release and publish workflow

All applicable global `release-and-publication` requirements govern packaging,
versioning and breaking-change documentation, tags, trusted publishing where
applicable, and end-to-end delivery and clean-install verification.
`quality-and-verification` governs required checks and security-control
decisions. This skill separates requested release stages and does not expand
authorization. If a required stage falls outside the requested or authorized
scope, stop at that boundary, report completed authorized stages, and list
remaining stages. Do not report the overall package release complete without
evidence for its required stages.

## Establish intent and target

Identify whether the user wants to prepare a release, bump a version, create a
tag or hosted release, publish an artifact, or verify an existing release.
Treat these as separate actions. Preparing a release or bumping a version does
not authorize tag creation, hosted release creation, artifact publication, or
local or global installation updates. Treat installation updates as a separate
stage. Perform each stage only when explicitly requested. Do not change an
installed copy unless the user explicitly requests that update or names the
installation as the task target.

## Inspect the existing release convention

Inspect only the conventions and sources relevant to the requested stage.
Check the version source when selecting a version; inspect tags or hosted
releases when creating or verifying those objects. Inspect build or packaging
scripts and package contents when artifact preparation or publication
requires them. Check the distribution destination's conventions when relevant,
and follow the repository's existing workflow instead of introducing a new one.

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

Before each requested external mutation, confirm that stage's target, required
inputs, destination, authorization, and available permission or authentication.
Check artifact contents and readiness when preparing or publishing an
artifact; do not impose those checks on tag-only actions. Perform only the
explicitly requested stage. If a required value or access is missing or
unclear, stop before mutation and report the specific blocker. Do not assume
credentials exist.

## Verify an existing release

For a verification-only request, inspect the exact requested version, tag,
hosted release, or artifact at the intended destination. Compare its identity
and contents with the repository's expected release where available. Report
verified facts and gaps without mutation. Verification does not authorize
repair, republishing, or installation changes.

## Verify requested release stages

After each requested external stage, verify that exact result at the intended
destination. For tag creation, confirm the exact tag points to the intended
commit. For hosted release creation, confirm the exact release refers to the
intended tag and includes any requested or expected assets. For publication,
confirm the exact target and version. Installable published packages must meet
the global clean-install and behavior-verification requirements. For
non-installable artifacts, verify retrieval and the expected format or behavior
as applicable; do not require an inapplicable installation check. A tag-only or
hosted-release-only task does not require publication. Report what was verified
and any remaining required stages. Update a local or global installation only
when explicitly requested or named as the task target, then verify that
installation.
