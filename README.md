中文 | [English](README.en.md)

# zh-bridge

一个 Claude Code [mod](https://code.claude.com/docs/en/plugins/mods/overview)，让你用中文输入和阅读，同时让 Claude 保持英文交互。

- **输入**：中文提示在到达 Claude（和 transcript）之前先被翻译成英文，模型只会看到英文。
- **输出**：每条 assistant 消息下方都会放一行 Markdown 渲染的中文译文——包括工具调用之间的简短进度说明，不只是最终回答。英文消息照常显示在上方。表格、标题、列表、代码块保持原有结构。译文行仅用于显示：transcript 和模型上下文仍保留英文原文。
- **AskUserQuestion**：问题和选项标签会在对话框上方以紧凑的中文块显示。对话框本身和你选择的答案仍保持英文，因此中文不会进入模型上下文。
- 如果终端无法绘制 placed rows，最终回答会退回到回答下方的一行中文提示。

## 翻译方式

翻译只由 Google 服务完成，不会调用任何 Claude 模型，所以中文永远不会到达 Anthropic：

- 默认：公共 Google Translate 网页接口（`translate.googleapis.com`，无需 API key），通过 `curl` 访问，遵循 `https_proxy` / `http_proxy`。
- 可选：启动 `claude` 时若设置了 `GEMINI_API_KEY`（或密钥放在 `~/.config/zh-bridge/gemini.key`），会优先使用 Gemini API（默认模型 `gemini-flash-lite-latest`，可用 `ZH_BRIDGE_GEMINI_MODEL` 或 `~/.config/zh-bridge/gemini.model` 覆盖）；遇到配额错误会依次尝试其他 Flash/Flash-Lite 模型（各自独立的免费配额），最后才回退 Google Translate。

输入在发送前先翻译成英文；回答的中文译文只绘制在屏幕上（仅用于显示，不会写入模型上下文）。如果输入无法翻译，prompt 会被丢弃而不是发送。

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
- 代码围栏、行内代码、URL 和全大写技术标识符（`M`、`A`、`RV32I`、`ISA`、`GCC`、`RISC-V` 等）会用占位符保护，不会被翻译。单字母只在表格单元或用逗号、斜杠分隔的列表中保护，所以句中的 `I`、`A` 仍能正常翻译。
- 如果输入提示无法翻译，它会被丢弃（不发送），保证中文不会到达模型；同时显示一行 `zh-bridge:` 提示。
- 英文译文必须完全不含中文字符；否则提示不会发送。
- 翻译结果按会话持久化在插件的 `$.store` 中，所以 placed rows 在 `/reload-plugins` 后仍存在。压缩或 `--resume` 后会重新放置（最近 20 条）。
- 中文译文行只在交互式终端显示。在 `claude -p` 中模型仍收到英文提示，但不会绘制译文行。
- 内置 `/btw` 侧问浮层是引擎内部的，mods 无法介入。插件注册了 `/zh-btw` 作为替代：在右侧打开自己的面板（类似 `/btw`），带中文输入框；问题译成英文后用当前会话上下文提问，面板同时显示发给模型的英文问答和中文译文（仅显示，不进入模型上下文）。也可以直接用 `/zh-btw <问题>` 提问。
- 每轮结束时有一行暗色诊断，报告本轮用的是哪个翻译器，例如 `translation: Gemini gemini-flash-lite-latest` 或 `translation: Google Translate (<原因>)`。
- 用 `ctrl+o` 打开详细视图可查看带英文原文的 transcript。

## 许可证

MIT
