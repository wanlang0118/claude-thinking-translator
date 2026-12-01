# Claude Thinking Translator

**让 Claude Code 的思考说中文。**

Claude Code 的思考过程默认是英文的。这个插件把 Claude 的**思考内容**实时翻译成中文（简体 / 繁体 / 任意语言），译文显示在思考块下方，**终端和桌面 App 通用**，默认免费、无需 API Key。

[![Release](https://img.shields.io/github/v/release/wanlang0118/claude-thinking-translator?style=flat-square&color=2ea44f)](https://github.com/wanlang0118/claude-thinking-translator/releases)
[![License](https://img.shields.io/github/license/wanlang0118/claude-thinking-translator?style=flat-square)](LICENSE)

![效果预览：上方为英文思考原文，下方是插件追加的中文译文](assets/demo.png)

## 特性

- 思考原文保留不动，译文显示在思考块下方，用 **Markdown** 渲染（列表、表格、代码块都正常）
- 后台预翻译，不阻塞思考和回答的显示；点「展开思考译文」即可查看
- **默认使用微软免费翻译，无需 API key，不花钱**
- 代码块、日志、堆栈、JSON、diff 等技术内容不送翻，原样保留
- 支持 `/translate` 开关，状态会保存
- 没有外部依赖，翻译接口通过 `curl` 直连

> 说明：Claude Code 会把模型签名过的原始思考块写进转录，插件无法改写它。因此本插件不改写思考块，而是在它下方追加一个属于插件自己的译文块。这是目前唯一能稳定显示思考译文的方式。

## 环境要求

- Claude Code v2.1.287 或更高（`claude --version`）
- 系统自带 `curl`（Windows 10+、macOS、Linux 都有，无需额外安装）

## 安装

```bash
claude plugin marketplace add wanlang0118/claude-thinking-translator
claude plugin install thinking-translator@claude-thinking-translator
```

重启 Claude Code，或新开一个会话后生效。

开发时可以直接加载本地目录：

```bash
claude --plugin-dir ./claude-thinking-translator
```

## 使用

| 命令 | 作用 |
|---|---|
| `/translate` | 显示或隐藏思考译文 |
| `/translate on` / `off` | 启用或关闭翻译服务（关闭时会取消进行中的请求） |

翻译在原文绑定到消息后自动开始；完成前按钮显示「思考翻译中…」，完成后变为「展开思考译文」。翻译失败时按钮显示「翻译失败，点击重试」。

## 配置

在 `/config` 里修改，或写入 `settings.json` 的 `pluginConfigs["thinking-translator@claude-thinking-translator"]`。

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `show_by_default` | `true` | 默认显示思考译文 |
| `lang` | `zh-Hans` | 目标语言（微软语言码） |
| `provider` | `microsoft` | `microsoft` / `session` / `openai` |
| `model` | `haiku` | `session` 或 `openai` 使用的模型 |
| `base_url` | `http://127.0.0.1:8021/v1` | `openai` 的地址 |
| `api_key` | 空 | `openai` 的密钥（敏感项） |

### 翻译服务怎么选

- **microsoft（默认）**：免费、快，无需配置。**思考文本会发给微软的翻译服务**，里面可能有代码片段和路径。处理敏感项目时不要用。
- **session**：用本会话的凭证调模型翻译，文本不会离开 Claude，质量更好，但每个思考块会多一次模型请求，耗 token。
- **openai**：发给你配置的 OpenAI 兼容服务，适合本地模型（如 Ollama、llama.cpp）或自己的 API。

## 常见问题

**要花钱吗？**
不用。默认的 `microsoft` provider 走微软免费翻译接口，不需要 API key。

**思考内容会被发到哪里？**
默认（`microsoft`）会把思考文本发给微软翻译服务，里面可能有代码片段和文件路径。处理敏感项目时，改用 `session`（文本不离开 Claude）或 `openai`（本地模型，如 Ollama、llama.cpp）。

**为什么有些段落没有翻译？**
本来就是中文的段落、代码块、日志、堆栈、JSON、diff 会自动跳过——翻译它们没有意义。

**能翻译成繁体或其他语言吗？**
可以。`lang` 填微软语言码：`zh-Hans`（简体，默认）、`zh-Hant`（繁体）、`ja`、`ko`、`fr`、`de` 等。

**VS Code / 手机端支持吗？**
暂不支持，目前仅终端和桌面 App。

**会拖慢 Claude 的回答吗？**
不会。思考原文零延迟显示，翻译在后台进行。

## 工作方式与限制

- **后台翻译，不阻塞**：`turn.step` 只收集思考原文并原样透传，思考显示零延迟；翻译在后台完成。
- **不改写思考块**：转录里保存的是模型签名的原文；译文是插件额外绘制的块，位置在思考块下方。
- **不翻译的内容**：围栏代码块和缩进代码块、日志、堆栈、JSON、diff、符号密度很高的内容；已经是目标语言的段落（中文目标用本地字符统计判断，其他语言交给翻译服务检测）。
- **缓存**：译文按消息 id 缓存在进程内存里，重启或 `--resume` 后会丢失（不会写入转录）。
- **表面支持**：终端和桌面 App；VS Code 和移动端不处理。
- **失败处理**：单段翻译失败会自动重试，仍失败则按钮提供手动重试。

## 开发

```bash
claude --plugin-dir ./          # 加载当前目录，改动后自动重载
claude plugin validate .claude-plugin/plugin.json
claude plugin validate .claude-plugin/marketplace.json
```

## License

[MIT](LICENSE)

---

如果这个插件帮你少看了一点英文，欢迎点一个 Star，让更多中文用户发现它。
