---
name: release-publish
description: Prepare releases, select a release version, create tags or hosted releases, publish artifacts, or verify releases. Use for release workflows, not general repository setup or development.
---

# Release and publish workflow

Use global `posture-and-delivery` to determine the authorized scope and normal
delivery chain; `release-and-publication` and `quality-and-verification` govern
release and verification gates. If a required stage falls outside authorization,
stop at that boundary and report the completed and remaining stages.

## Establish intent and target

Identify the intended delivery outcome and relevant stages: preparation, version,
tag/hosted release, publication, verification and deployment. Respect an
explicitly stage-limited or verification-only request; otherwise follow the
in-scope delivery chain without requiring separate approval for each stage.
Clean-install verification does not authorize changes to a live installation;
change it only when within the authorized delivery scope.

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
Compare delivery inputs and behavior against the last delivered revision;
include generated artifacts and their inputs, package contents, and deployment
configuration. Determine which delivery stages are necessary before selecting a
version or starting a release. For reusable verification evidence, identify
the verified revision, relevant inputs, dependencies, conditions, and result.
Run any remaining release-specific checks and mandatory gates; do not substitute
a different artifact or environment for required evidence.

Before each authorized external mutation, confirm its target, required inputs,
destination and available permission/authentication. Check artifact contents
and readiness for preparation/publication, not tag-only actions. If a required
value or access is missing or unclear, stop before mutation and report the
specific blocker. Do not assume credentials exist.

## Verify an existing release

For a verification-only request, inspect the exact requested version, tag,
hosted release, or artifact at the intended destination. Compare its identity
and contents with the repository's expected release where available. Report
verified facts and gaps without mutation. Verification does not authorize
repair, republishing, or installation changes.

## Verify completed release stages

After each external stage, verify that exact result at the intended
destination. For tag creation, confirm the exact tag points to the intended
commit. For hosted release creation, confirm the exact release refers to the
intended tag and includes any requested or expected assets. For publication,
confirm the exact target and version. Installable published packages must meet
the global clean-install and behavior-verification requirements. For
non-installable artifacts, verify retrieval and the expected format or behavior
as applicable; do not require an inapplicable installation check. A tag-only or
hosted-release-only task does not require publication. Report what was verified
and any remaining required stages. Verify the actual installation when its
update is within the delivery scope.
