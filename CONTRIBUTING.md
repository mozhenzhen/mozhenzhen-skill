# 参与贡献 / Contributing

欢迎为 **模真真（Mozhenzhen）** 官方 Agent Skill 与免密钥 MCP 文档仓提交改进！

## 仓库维护边界 / Repository Boundaries

1. **请勿直接修改 `skills/mozhenzhen/SKILL.md`**：该文件每日由 `.github/workflows/sync-skill.yml` 从官网权威源 `https://mozhenzhen.com/SKILL.md` 自动同步，手工修改会在下次同步时被覆盖。如需反馈 `SKILL.md` 内容或 MCP 工具本身的问题，请提交 Issue 或前往 <https://mozhenzhen.com/feedback>。
2. **欢迎提交 PR 的内容**：
   - 改进 `README.md` 中的客户端配置示例（Claude Code、Cursor、Codex、OpenClaw、Cherry Studio 等）
   - 补充或润色 `docs/i18n/` 下的 12 语种翻译
   - 修复失效链接或文档表述问题

## 口径与合规约定 / Style & Compliance Guidelines

- **品牌规范**：中文统一使用「模真真」，英文统一使用 `Mozhenzhen`；产品文案统一使用「中转服务商」或「中转站」。
- **中立透明**：坚持「对用户免费 · 自身不卖 AI 服务 · 排名不收钱 · 来源可核对」，避免夸大与极限化用语。
- **验真表述**：基于「多轮独立采样」与「官方基准样本」，严格区分「暂无验真样本」「无法判断」与「身份不符」，不对底层型号作无依据猜测。
- **零凭据原则**：不要在示例或 Issue 中包含真实 API Key、Token 或账号凭据。

## 提交步骤 / Pull Request Process

1. Fork 本仓库并从 `main` 拉取新分支。
2. 完成文档改动后，核对所有相对路径、代码块与外部链接有效。
3. 提交简洁清晰的 PR 说明改动背景与验证方式。
