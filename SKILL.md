---
name: release-publish
description: Prepare releases, choose versions, create hosted releases, publish artifacts, or verify published releases. Use for release workflows, not general repository setup or development.
---

# Release and publish workflow

## Establish intent and target

Identify whether the user wants to prepare a release, bump a version, create a
tag or hosted release, publish an artifact, or verify an existing release.
Treat these as separate actions. A request to prepare a release or bump a
version does not authorize publication. Do not publish or update an installed
copy unless the user explicitly requests that action or names the installation
as the task target.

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
convention, and requested action. For a registry package, inspect the exact
package contents and required metadata with the ecosystem's existing packing
preview or equivalent. Validate an executable entrypoint only when the artifact
publishes a CLI. Add release notes or changelog entries only when the project
convention calls for them. Run repository-required release gates and focused
checks relevant to the included changes. Do not add scanners, CI, metadata,
documentation, or checks solely because a release is planned.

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

## Planning model

Use this model to keep the requested action, target, checks, and authorization
clear. It describes planning state; it does not define an API or require adding
code to the repository.

```ts
type ReleaseIntent = {
  action: 'prepare' | 'version-bump' | 'create-release' | 'publish' | 'verify';
  target: string;
  version?: string;
  explicitExternalAction: boolean;
  artifactChecks: readonly string[];
  authorizationConfirmed: boolean;
  postPublishChecks: readonly string[];
};
```

## Decision flow

```mermaid
flowchart TD
 A[Identify requested release action and target] --> B[Inspect existing repository release convention]
 B --> C[Choose version and artifact-specific preparation]
 C --> D[Verify artifact contents, relevant checks, and authorization]
 D --> E{Is external publication explicitly requested?}
 E -- No --> F[Stop after preparation; report ready state]
 E -- Yes --> G{Target and permissions are clear and checks pass?}
 G -- No --> H[Stop before publication; report exact blocker]
 G -- Yes --> I[Publish only requested artifact]
 I --> J[Verify exact published version and useful artifact behavior]
 J --> K[Update local installation only if separately requested]
```
