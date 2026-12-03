# skill-release-publish

An [Agent Skill](https://agentskills.io) for preparing releases, selecting versions, creating tags or hosted releases, publishing artifacts, and verifying releases.

## Usage

Use `release-publish` for release workflows, not general repository setup or development. It supports these stages:

- Prepare a release or select a version.
- Create a Git tag or hosted release.
- Publish an artifact.
- Verify an existing release without changing it.

Explicitly stage-limited and verification-only requests remain bounded to their stated scope. Otherwise follow the normal delivery chain defined by the global `posture-and-delivery` rules. Verify each applicable stage and distinguish clean-install verification from an authorized live installation update.

See [SKILL.md](SKILL.md) for the workflow and the global `release-and-publication` and `quality-and-verification` rules for applicable requirements.

## Installation

```sh
npx skills add metyatech/skill-release-publish
```

## License

MIT. See [LICENSE](LICENSE).
