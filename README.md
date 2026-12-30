# OpenCode Sequential Thinking Reminder

简体中文 · [English](README.en.md)

当 OpenCode 在同一会话中连续产生推理片段，却没有调用 Sequential Thinking 时，插件会在终端显示提醒。每个会话独立计数，调用工具后重置。插件不会替你调用工具。

## 安装

1. 使用 OpenCode 2.6.6 或更新的 2.x 版本。
2. 将 Sequential Thinking MCP 服务命名为 `sequential-thinking`，确保工具 ID 为 `sequential-thinking_sequentialthinking`。
3. 在 `opencode.jsonc` 的 `plugins` 数组中追加以下包，保留已有插件。只需配置一次即可启用服务端和终端功能。

```json
{
  "plugins": ["@infituit/opencode-sequential-thinking-reminder@0.1.0-alpha.2"]
}
```

如果之前手动安装过该插件，请移除本地副本或软链接，避免重复提醒。

## 本地验证

安装 Node.js、npm 和 Bun 后，在仓库根目录运行：

```sh
npm ci
npm test
npm run typecheck
npm run check:package
```

## 发布

版本标签格式为 `v主版本.次版本.补丁-阶段.序号`，可追加 `-标记`。例如，发布 `v0.1.0-alpha.2` 时：

1. 将 `package.json` 和 `package-lock.json` 的版本同步为 `0.1.0-alpha.2`，在 `support-files/changelog/zh` 和 `en` 下分别添加变更记录。
2. 等待 `master` 的 CI 通过，在 GitHub Actions 中运行 **Create Tag**，输入完整标签。
3. 工作流创建标签并启动 **Release**，将安装包和 `SHA256SUMS` 上传至 GitHub Release。npm 发布任务校验后发布同一份安装包。首次正式发布前，较新的无附加标记的 `alpha`、`beta`、`rc` 版本通过下载校验后也会更新 `latest`。此后只有 `release` 更新 `latest`。请为 `release.yml` 的 Trusted Publisher 启用 **Allow npm dist-tag**。

如需补同步 `latest`，在 Actions → Release → Run workflow 选择 `master`，将 `sync_latest` 填为已发布的标签（如 `v0.1.0-beta.1`）。工作流比对 GitHub 和 npm 的安装包后仅更新 `latest`，不会重新发布。正常发版请留空。

## 许可证

[AGPL-3.0-or-later](LICENSE)
