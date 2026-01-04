## Cursor Rules 模板库（项目级）

这个目录用于存放 **Cursor 最新 Project Rules** 的模板。Cursor 建议将项目规则放在项目根目录的：

- **`.cursor/rules/`**
- 每条规则一个 **`.mdc`** 文件

`.mdc` 文件由两部分组成：

- **元数据区**：例如 `type` / `description` / `globs`
- **正文区**：用 `---` 分隔，写具体规则内容

### 快速使用

1. 进入你要启用规则的项目根目录
2. 复制本模板目录到项目：
   - 复制：`project_template/.cursor/` → 你的项目根目录下的 `.cursor/`
3. 按项目需要删改 `.cursor/rules/*.mdc`

### 规则类型（type）

- **always**：总是注入到模型上下文
- **auto_attach**：当你引用匹配 `globs` 的文件时自动注入
- **agent_requested**：AI 可按需选择是否注入（必须写 `description` 说明用途）
- **manual**：只有你显式提到该规则时才注入

> 说明：用户级的“全局规则”一般在 Cursor Settings 里配置（通常是纯文本），不放在项目 `.cursor/rules` 中。


