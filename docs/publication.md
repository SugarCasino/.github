# Coordinating public releases

SugarCasino maintains three public repositories:

- [ts-sdks](https://github.com/SugarCasino/ts-sdks) contains the public npm packages `@sugarcasino/sdk`, `@sugarcasino/mcp`, `@sugarcasino/passkey-wallet`, `@sugarcasino/suifrens-display-system` and `@sugarcasino/codemod`.
- [agent-skills](https://github.com/SugarCasino/agent-skills) contains the full skills and their references. It is installed through the skills CLI, not published as an npm package.
- [.github](https://github.com/SugarCasino/.github) contains organization community files and the public profile. It has no npm release.

## Before publishing npm packages

1. Merge the matching skills into `agent-skills/main`. Each package except the codemod includes a small skill entry, which the version PR pins to the current `agent-skills` commit. Before merging the version PR, check that the pinned commit includes the skills that match the release.
2. Merge the matching community/profile updates into `.github/main`. Public links use the default `main` branch, not a temporary PR branch. Package documentation links become available when the SDK workspace lands on `ts-sdks/main`.
3. In `ts-sdks`, include changesets for all changed public packages and pass the package checks and publication identity check before merging. The Changesets workflow creates a version PR or publishes from main. Check the active prerelease mode and npm dist-tag: a beta release must be installed using its beta tag or exact version until a stable latest release exists.
4. After npm publication, verify package availability and the skill URLs. The MCP Registry and codemod registry workflows run only when Changesets reports that their package was published.

## Public contributions

For `SugarCasino/.github`, see [the identity policy](git-publication-privacy.md).

`ts-sdks` and `agent-skills` retain their own contribution policies, allowing external contributors to use their own Git names and emails while requiring recognized members to use GitHub noreply addresses. Publication checks do not grant merge approval, write access, or publishing rights.
