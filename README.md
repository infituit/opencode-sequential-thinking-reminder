# OpenCode Sequential Thinking Reminder

Shows session-specific terminal reminders when reasoning parts accumulate without a Sequential Thinking call. It does not call the tool for you.

## Setup

Use OpenCode 2.6.6 or later in the 2.x series. Configure your Sequential Thinking MCP server as `sequential-thinking` so its tool ID is `sequential-thinking_sequentialthinking`.

After publication, add the package once to `plugins` in `opencode.jsonc` for both the server and terminal:

```json
{
  "plugins": ["@infituit/opencode-sequential-thinking-reminder@0.1.0-alpha.1"]
}
```

Remove any local copy before enabling the package to avoid duplicate notifications.

## Development

With Node.js, npm and Bun installed, run `npm ci`, `npm test`, `npm run typecheck` and `npm run check:package`.

## Releases

Use `vMAJOR.MINOR.PATCH-phase.serial` with an optional `-mark`. Match the unprefixed version in both npm manifests and add notes under `support-files/changelog/{zh,en}`. After CI passes on `master`, push the annotated version tag to build the GitHub Release. The npm workflow verifies the release tarball and publishes it under the phase name (`release` maps to `latest`).

## License

[AGPL-3.0-or-later](LICENSE)
