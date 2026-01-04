## 如何在项目中启用这些 Rules

1. 将本目录下的 `.cursor/` 复制到你的项目根目录：

```bash
cp -a project_template/.cursor /path/to/your-project/
```

2. 进入项目根目录，确认规则文件在：

- `.cursor/rules/*.mdc`

3. 按需要删改规则：

- **通用**：`00-core-always.mdc`、`50-security-and-secrets.mdc`
- **按文件自动附加**：`10-coding-style.mdc`、`20-shell-scripts.mdc`、`30-docs-and-readme.mdc`
- **AI 按需启用**：`40-git-and-commits.mdc`、`60-testing.mdc`
- **仅手动启用**：`90-manual-deep-dive.mdc`

> 提示：如果你的仓库很大，建议减少 `always` 规则数量，把更多规则做成 `auto_attach` 或 `agent_requested`，以降低上下文占用。


