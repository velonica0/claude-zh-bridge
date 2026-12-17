中文 | [English](README.en.md)

# zh-bridge

一个 Claude Code [mod](https://code.claude.com/docs/en/plugins/mods/overview)，让你用中文输入和阅读，同时让 Claude 保持英文交互。

- **输入**：中文提示在到达 Claude（和 transcript）之前先被翻译成英文，模型只会看到英文。
- **输出**：每条 assistant 消息下方都会放一行 Markdown 渲染的中文译文——包括工具调用之间的简短进度说明，不只是最终回答。英文消息照常显示在上方。表格、标题、列表、代码块保持原有结构。译文行仅用于显示：transcript 和模型上下文仍保留英文原文。
- 如果终端无法绘制 placed rows，最终回答会退回到回答下方的一行中文提示。

## 翻译方式

主路径：通过 `$.model.complete` 调用当前会话正在使用的模型（即你在 `/model` 里选择的，例如 Opus 5.5、Fable 等），配合严格提示词保留 Markdown、表格、代码围栏、行内代码、URL 和技术术语。该调用计入会话用量；中文结果仅用于显示。

回退路径：公共 Google Translate 网页接口（`translate.googleapis.com`，无需 API key），通过 `curl` 访问，遵循 `https_proxy` / `http_proxy`。

翻译结果会校验目标语言。如果模型返回的内容仍像源语言，就视为失败：拆分块重试，然后使用 Google 回退。`hooks/register.js` 中的 `TRANSLATOR_MODEL` 默认是 `'session'`（跟随当前会话模型）；设为 `'haiku'` 可改用更便宜的 Haiku；设为 `null` 则强制只使用 Google。

## 安装

### 方式一 —— `~/.claude/skills/` 自动加载

```bash
git clone https://github.com/velonica0/claude-zh-bridge.git ~/.claude/skills/zh-bridge
```

下次会话自动加载为 `zh-bridge@skills-dir`。禁用：`claude plugin disable zh-bridge@skills-dir`。

### 方式二 —— 仅本次会话

```bash
git clone https://github.com/velonica0/claude-zh-bridge.git
claude --plugin-dir ./claude-zh-bridge
```

已打开的会话执行 `/reload-plugins` 生效。

## 环境要求

- Claude Code 2.1.314 及以上（支持 placed rows；在 2.1.348 / 2.1.351 上测试）。
- `curl` 在 `PATH` 中。
- 如果网络无法访问 Google Translate，请在启动 `claude` 的 shell 中导出 `https_proxy` / `http_proxy`。

## 仓库结构

```text
.claude-plugin/plugin.json   manifest
hooks/hooks.json             指向 mod 模块
hooks/register.js            mod 实现：prompt.submit、MessageDisplay、turn.complete、
                             SessionStart/PostCompact、ui.render
```

`.claude-plugin/types/` 和 `tsconfig.json` 由 Claude Code 加载时自动生成，已加入 gitignore。

## 说明

- 斜杠命令和不含中文字符的提示不会改写。
- 在 Google 回退路径中，代码围栏、行内代码、URL 和全大写技术标识符（`M`、`A`、`RV32I`、`ISA`、`GCC`、`RISC-V` 等）会用占位符保护，不会被翻译。模型路径依赖提示词本身。
- 翻译失败时保留原文，并显示一行 `zh-bridge:` 提示。
- 翻译结果按会话持久化在插件的 `$.store` 中，所以 placed rows 在 `/reload-plugins` 后仍存在。压缩或 `--resume` 后会重新放置（最近 20 条）。
- 中文译文行只在交互式终端显示。在 `claude -p` 中模型仍收到英文提示，但不会绘制译文行。
- 用 `ctrl+o` 打开详细视图可查看带英文原文的 transcript。

## 许可证

MIT
