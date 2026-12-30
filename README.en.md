# OpenCode Sequential Thinking Reminder

[简体中文](README.md) · English

When reasoning parts accumulate in an OpenCode session without a Sequential Thinking call, the plugin displays a terminal reminder. Each session has its own counter, which resets when the tool is called. The plugin never calls the tool for you.

## Installation

1. Use OpenCode 2.6.6 or a later 2.x version.
2. Name the Sequential Thinking MCP server `sequential-thinking` so the tool ID is `sequential-thinking_sequentialthinking`.
3. Append the package to `plugins` in `opencode.jsonc`, keeping your existing plugins. One entry enables both the server and terminal components.

```json
{
  "plugins": ["@infituit/opencode-sequential-thinking-reminder@0.1.0-alpha.2"]
}
```

If you installed the plugin manually, remove the local copy or symlink to avoid duplicate reminders.

## Local checks

With Node.js, npm and Bun installed, run these commands from the repository root:

```sh
npm ci
npm test
npm run typecheck
npm run check:package
```

## Releases

Use `vMAJOR.MINOR.PATCH-phase.serial` with an optional `-mark`. For example, to publish `v0.1.0-alpha.2`:

1. Set the version in `package.json` and `package-lock.json` to `0.1.0-alpha.2`. Add release notes in both `support-files/changelog/zh` and `support-files/changelog/en`.
2. Once CI passes on `master`, run **Create Tag** in GitHub Actions with the full tag.
3. The workflow creates the tag and starts **Release**, which uploads the tarball and `SHA256SUMS` to GitHub Releases. The npm job verifies and publishes the same tarball. Until the first stable release, newer `alpha`, `beta`, and `rc` builds without an extra suffix also update `latest` after download verification. After that, only `release` updates `latest`. Enable **Allow npm dist-tag** for the `release.yml` trusted publisher.

To retry a `latest` update, select `master` in Actions → Release → Run workflow and enter an existing tag (e.g. `v0.1.0-beta.1`) in `sync_latest`. This compares the GitHub and npm tarballs and updates only `latest` without republishing. Leave the field empty for normal releases.

## License

[AGPL-3.0-or-later](LICENSE)
