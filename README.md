# skill-release-publish

An [Agent Skill](https://agentskills.io) for preparing releases, selecting versions, creating tags or hosted releases, publishing artifacts, and verifying releases.

## Usage

Use `release-publish` for release workflows, not general repository setup or development. Request the specific stage you need:

- Prepare a release or select a version.
- Create a Git tag or hosted release.
- Publish an artifact.
- Verify an existing release without changing it.

Preparing a release or bumping a version does not authorize subsequent publication or installation changes. Each stage is performed only when requested. Verification depends on the artifact and requested stage; installation checks apply to installable published packages, and local or global installation updates require explicit authorization.

See [SKILL.md](SKILL.md) for the workflow and the global `release-and-publication` and `quality-and-verification` rules for applicable requirements.

## Installation

```sh
npx skills add metyatech/skill-release-publish
```

## License

MIT. See [LICENSE](LICENSE).
