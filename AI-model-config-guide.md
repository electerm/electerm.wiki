# AI Configuration Guide

**Language / 语言:** [English](#english) | [中文](#中文)

---

## English

electerm supports integration with any AI model through multiple LLM API formats — not just OpenAI. It works with the OpenAI Chat Completions API (`/chat/completions`), the OpenAI Responses API (`/responses`), and the Anthropic Messages API (`/messages`). Most OpenAI-compatible providers work out of the box, and providers using the Anthropic protocol are supported as well.

## Free AI API from ai.electerm.org

[ai.electerm.org](https://ai.electerm.org?utm=electerm) is a free AI service provided by the electerm developer for electerm users. You can use it to generate commands, explain commands, generate scripts, create bookmarks from natural language, and run tasks in Agent mode — all from electerm's AI chat side panel.

### How to use ai.electerm.org

1. Go to [ai.electerm.org](https://ai.electerm.org?utm=electerm) and sign in with your GitHub account.
2. After signing in, go to your profile page and copy your API key.
3. Open electerm AI settings, use API URL `https://ai.electerm.org/api/ai` with API path `/chat/completions`.
4. Paste your API key into the API Key field.
5. Click **Save** to save the configuration, then open the AI chat side panel to start using AI.

> **Note:** This is a free service maintained by a personal developer using a free AI service account. Usage may exceed limits. If that happens, you can register your own free AI service account from providers like Mistral, OpenRouter, etc., and use your own API key in electerm.

You can also find other free API resources here: https://github.com/cheahjs/free-llm-api-resources

![Image](https://github.com/user-attachments/assets/5571ddfe-0613-4441-9702-9a0d80bfe7e5)
![Image](https://github.com/user-attachments/assets/eb5c07e6-bb6f-44bf-9aa6-9ab02be2add6)

## Presets

electerm provides built-in presets for popular AI providers. Click the **Presets** dropdown button to quickly fill in the configuration for:

| Provider | API URL | Default Model |
|---|---|---|
| AtlasCloud | `https://api.atlascloud.ai/v1` | `deepseek-ai/deepseek-v4-flash` |
| DeepSeek | `https://api.deepseek.com/v1` | `deepseek-chat` |
| OpenAI | `https://api.openai.com/v1` | `gpt-4o` |
| OpenRouter | `https://openrouter.ai/api/v1` | `openai/gpt-4o-mini` |
| Google Gemini | `https://generativelanguage.googleapis.com/v1beta/openai` | `gemini-2.0-flash` |
| Groq | `https://api.groq.com/openai/v1` | `llama-3.3-70b-versatile` |
| Together AI | `https://api.together.xyz/v1` | `meta-llama/Llama-3.3-70B-Instruct-Turbo` |
| Mistral AI | `https://api.mistral.ai/v1` | `mistral-large-latest` |
| xAI (Grok) | `https://api.x.ai/v1` | `grok-3-mini` |
| Perplexity | `https://api.perplexity.ai` | `sonar` |
| Moonshot (Kimi) | `https://api.moonshot.cn/v1` | `moonshot-v1-8k` |
| SiliconFlow | `https://api.siliconflow.cn/v1` | `deepseek-ai/DeepSeek-V3` |

Selecting a preset will auto-fill the **Name**, **API URL**, **API Path**, **Model**, **Auth Header**, and **API Key** fields. You still need to enter your own API key.

## Configuration Options

### Name

An optional label for your AI configuration, useful when you have multiple configs (e.g., "DeepSeek Relay", "Local Ollama").

### API URL

This is the base URL for the AI provider's API. Different providers have different URLs:

- OpenAI: `https://api.openai.com/v1`
- DeepSeek: `https://api.deepseek.com/v1`
- Google Gemini: `https://generativelanguage.googleapis.com/v1beta/openai`

For other providers, please refer to their documentation for the correct API URL.

### API Path

The path portion of the API endpoint, which also tells electerm which LLM wire format to use. The default is `/chat/completions` (OpenAI Chat Completions). You can also set it to `/responses` (OpenAI Responses API) or `/messages` (Anthropic Messages API). The full API URL is the combination of **API URL** + **API Path** (displayed as "Full Url" in the form).

### Model

The AI model you want to use. Common options include:

- For OpenAI: `gpt-4o`, `gpt-4o-mini`
- For DeepSeek: `deepseek-chat`
- For Google Gemini: `gemini-2.0-flash`
- For Groq: `llama-3.3-70b-versatile`

Each provider offers different models. Make sure to choose a model that's compatible with your selected API URL.

### API Key

Your personal API key provided by the AI service. This is used to authenticate your requests. Keep this key secure and never share it publicly.

> **Tip:** If you are using AtlasCloud (`https://api.atlascloud.ai/v1`), you can get your API key from [atlascloud.ai](https://www.atlascloud.ai/?utm_source=electerm_app&utm_medium=link&utm_campaign=electerm). If you are using `https://ai.electerm.org/api/ai`, you can get a free API key from [ai.electerm.org](https://ai.electerm.org?utm=electerm).

### Auth Header

Specifies the HTTP header format used for API authentication. Supported options:

- `Authorization: Bearer` (default for most providers) — sends `Authorization: Bearer <your-api-key>`
- `x-api-key` — sends `x-api-key: <your-api-key>`
- `api-key` — sends `api-key: <your-api-key>`
- `Authorization: Api-Key` — sends `Authorization: Api-Key <your-api-key>`
- `Authorization` — sends `Authorization: <your-api-key>`

Most OpenAI-compatible providers use `Authorization: Bearer`. If your provider uses a different header format, select or type the appropriate one here.

### System Role

This is a prompt that sets the context or role for the AI. It helps guide the AI's behavior and responses. For example:

- "Terminal expert, provide commands for different OS, explain usage briefly, use markdown format"
- "You are an expert in Linux commands and shell scripting."

### Language

Specifies the language for AI responses. You can select from the list of supported languages or type a custom language name.

### Proxy

An optional proxy URL for routing AI API requests. Useful when the AI provider is not directly accessible from your network. Supported formats include:

- `socks5://127.0.0.1:1080`
- `http://127.0.0.1:8080`
- `https://proxy.example.com:3128`

## Setting Up

1. Open the AI settings in ElecTerm.
2. (Optional) Click the **Presets** dropdown and select your AI provider to auto-fill the configuration.
3. Enter or verify the **API URL** for your chosen provider.
4. Enter or verify the **API Path** (default: `/chat/completions`).
5. Select or enter the **Model** you want to use.
6. Input your **API Key**.
7. (Optional) Configure the **Auth Header** if your provider requires a non-default format.
8. Define the **System Role** to set the AI's context.
9. Select the **Language** for AI responses.
10. (Optional) Enter a **Proxy** URL if needed.
11. Click **Save** to save your settings.
12. (Optional) Click **Test Connection** to verify your configuration works before saving.

## Saved Configurations

You can keep multiple AI configurations. The AI configs list in Settings lets you **apply**, **duplicate** (the copy is named "<name> (copy)"), or delete each configuration, and the active one can also be switched from the chat panel header. There is no count limit.

Upgrading from an older version migrates the previous **Config History** (up to 20 entries) into saved configurations automatically.

## AI Suggestions Cache

electerm caches AI suggestions locally to reduce redundant API calls. The cache count is displayed at the bottom of the config form. You can click **Clear** to clear the cache at any time.

## Chat Attachments and Retry

The AI chat panel accepts attachments via the attach button or drag-and-drop:

- Images: PNG, JPEG, WebP, GIF — up to 5 MB per message.
- Text files: up to 50 KB each, 100 KB total per message (longer content is truncated).

If a request fails, the message offers retry actions: **Retry with selected model** (switch to another configuration/model first, then retry), **Switch to Agent to retry**, and **Retry without earlier images** (keeps earlier text but drops images, useful for models without vision support).

## Agent Mode Approval

Agent mode has an approval-mode selector next to the Ask/Agent switch:

- **Manual approval** (default): every acting tool call opens a permission dialog showing the tool, target tab/host and exact command, with credentials redacted. You can approve once, always allow that exact command (allowlist, up to 200 entries), or cancel the run.
- **Auto approval**: acting tools run without asking — use it only on sessions and tasks you trust.

Read-only operations (listing tabs/bookmarks/settings, reading terminal output, browsing SFTP) never require approval. The agent can also create themes, quick commands and bookmarks for your review (created quick commands are never run automatically), and discover and update application settings (`list_settings` / `update_setting`, validated against the settings catalog). Approval mode and the allowlist are stored on this device only and are not synced.

See also: [Run tasks with agent mode](https://docs.electerm.org/ai-agent/).

## Notes

- electerm's AI backend speaks multiple LLM wire formats (OpenAI Chat Completions, OpenAI Responses, and Anthropic Messages), not only OpenAI. Choose the matching format via the **API Path** (e.g. `/chat/completions`, `/responses`, or `/messages`).
- Always check your provider's documentation for the most up-to-date information on API URLs and available models.
- Be mindful of your API usage as it may incur costs depending on your provider and plan.

For more information on specific providers:
- [OpenAI API Documentation](https://platform.openai.com/docs/api-reference)
- [DeepSeek API Documentation](https://platform.deepseek.com/)
- [Google Gemini API Documentation](https://ai.google.dev/gemini-api/docs/openai)
- [OpenRouter API Documentation](https://openrouter.ai/docs)

---

# AI 配置指南

electerm 支持通过多种 LLM API 格式集成各种 AI 模型，而不仅限于 OpenAI。它兼容 OpenAI Chat Completions 接口（`/chat/completions`）、OpenAI Responses 接口（`/responses`）以及 Anthropic Messages 接口（`/messages`）。大多数提供 OpenAI 兼容端点的服务商开箱即用，使用 Anthropic 协议的服务商同样受支持。本指南将帮助您理解和设置 AI 配置。

## 来自 ai.electerm.org 的免费 AI API

[ai.electerm.org](https://ai.electerm.org?utm=electerm) 是由 electerm 开发者为 electerm 用户提供的免费 AI 服务。您可以用它来生成命令、解释命令、生成脚本、通过自然语言创建书签，以及在 Agent 模式下运行任务——所有操作都可以在 electerm 的 AI 聊天侧面板中完成。

### 如何使用 ai.electerm.org

1. 访问 [ai.electerm.org](https://ai.electerm.org?utm=electerm)，使用 GitHub 账号登录。
2. 登录后，进入个人资料页面，复制您的 API 密钥。
3. 打开 electerm AI 设置，使用 API 地址 `https://ai.electerm.org/api/ai`，API 路径为 `/chat/completions`。
4. 将 API 密钥粘贴到 API 密钥字段中。
5. 点击 **保存** 保存配置，然后打开 AI 聊天侧面板即可开始使用 AI。

> **注意：** 这是一个由个人开发者使用免费 AI 服务账号维护的免费服务，使用量可能会超出限制。如果遇到这种情况，您可以自行从 Mistral、OpenRouter 等提供商注册免费的 AI 服务账号，并在 electerm 中使用您自己的 API 密钥。

您还可以在这里找到其他免费 API 资源：https://github.com/cheahjs/free-llm-api-resources

## 预设

electerm 内置了常用 AI 提供商的预设配置。点击 **Presets** 下拉按钮即可快速填充以下提供商的配置：

| 提供商 | API URL | 默认模型 |
|---|---|---|
| AtlasCloud | `https://api.atlascloud.ai/v1` | `deepseek-ai/deepseek-v4-flash` |
| DeepSeek | `https://api.deepseek.com/v1` | `deepseek-chat` |
| OpenAI | `https://api.openai.com/v1` | `gpt-4o` |
| OpenRouter | `https://openrouter.ai/api/v1` | `openai/gpt-4o-mini` |
| Google Gemini | `https://generativelanguage.googleapis.com/v1beta/openai` | `gemini-2.0-flash` |
| Groq | `https://api.groq.com/openai/v1` | `llama-3.3-70b-versatile` |
| Together AI | `https://api.together.xyz/v1` | `meta-llama/Llama-3.3-70B-Instruct-Turbo` |
| Mistral AI | `https://api.mistral.ai/v1` | `mistral-large-latest` |
| xAI (Grok) | `https://api.x.ai/v1` | `grok-3-mini` |
| Perplexity | `https://api.perplexity.ai` | `sonar` |
| Moonshot (Kimi) | `https://api.moonshot.cn/v1` | `moonshot-v1-8k` |
| SiliconFlow | `https://api.siliconflow.cn/v1` | `deepseek-ai/DeepSeek-V3` |

选择预设后会自动填充 **名称**、**API URL**、**API 路径**、**模型**、**认证头** 和 **API 密钥** 字段，但仍需自行输入 API 密钥。

## 配置选项

### 名称

为您的 AI 配置设置一个可选的标签，方便在多个配置之间区分（例如 "DeepSeek 中转"、"本地 Ollama"）。

### API 地址

这是 AI 提供商 API 的基础 URL。不同的提供商有不同的 URL：

- OpenAI: `https://api.openai.com/v1`
- DeepSeek: `https://api.deepseek.com/v1`
- Google Gemini: `https://generativelanguage.googleapis.com/v1beta/openai`

对于其他提供商，请参考他们的文档以获取正确的 API URL。

### API 路径

API 链接的路径部分，同时也告诉 electerm 使用哪种 LLM 通信格式。默认为 `/chat/completions`（OpenAI Chat Completions）。您也可以将其设置为 `/responses`（OpenAI Responses 接口）或 `/messages`（Anthropic Messages 接口）。完整的 API 地址是 **API 地址** + **API 路径** 的组合（在表单中以 "Full Url" 显示）。

### 模型

您想要使用的 AI 模型。常见选项包括：

- OpenAI: `gpt-4o`, `gpt-4o-mini`
- DeepSeek: `deepseek-chat`
- Google Gemini: `gemini-2.0-flash`
- Groq: `llama-3.3-70b-versatile`

每个提供商提供不同的模型。确保选择与您选定的 API URL 兼容的模型。

### API 密钥

AI 服务提供的个人 API 密钥，用于验证您的请求。请保管好这个密钥，切勿公开分享。

> **提示：** 如果您使用 AtlasCloud（`https://api.atlascloud.ai/v1`），可以从 [atlascloud.ai](https://www.atlascloud.ai/?utm_source=electerm_app&utm_medium=link&utm_campaign=electerm) 获取 API 密钥。如果您使用 `https://ai.electerm.org/api/ai`，可以从 [ai.electerm.org](https://ai.electerm.org?utm=electerm) 免费获取 API 密钥。

### 认证头

指定用于 API 认证的 HTTP 头格式。支持的选项：

- `Authorization: Bearer`（大多数提供商的默认值）— 发送 `Authorization: Bearer <您的API密钥>`
- `x-api-key` — 发送 `x-api-key: <您的API密钥>`
- `api-key` — 发送 `api-key: <您的API密钥>`
- `Authorization: Api-Key` — 发送 `Authorization: Api-Key <您的API密钥>`
- `Authorization` — 发送 `Authorization: <您的API密钥>`

大多数 OpenAI 兼容的提供商使用 `Authorization: Bearer`。如果您的提供商使用不同的头格式，请在此选择或输入相应的格式。

### 系统角色

这是为 AI 设置上下文或角色的提示，有助于指导 AI 的行为和响应。例如：

- "终端专家，提供不同系统下命令，简要解释用法，用 markdown 格式"
- "你是 Linux 命令和 shell 脚本的专家。"

### 语言

指定 AI 响应使用的语言。可以从支持的语言列表中选择，也可以输入自定义语言名称。

### 代理

用于转发 AI API 请求的可选代理 URL。当 AI 提供商在您的网络中无法直接访问时非常有用。支持的格式包括：

- `socks5://127.0.0.1:1080`
- `http://127.0.0.1:8080`
- `https://proxy.example.com:3128`

## 设置步骤

1. 在 ElecTerm 中打开 AI 设置。
2. （可选）点击 **Presets** 下拉按钮，选择您的 AI 提供商以自动填充配置。
3. 输入或确认 **API 地址**。
4. 输入或确认 **API 路径**（默认：`/chat/completions`）。
5. 选择或输入您想使用的 **模型**。
6. 输入您的 **API 密钥**。
7. （可选）如果您的提供商需要非默认格式，请配置 **认证头**。
8. 定义 **系统角色** 以设置 AI 的上下文。
9. 选择 AI 响应的 **语言**。
10. （可选）如需要，输入 **代理** URL。
11. 点击 **保存** 保存设置。
12. （可选）点击 **测试连接** 在保存前验证配置是否有效。

## 已保存配置

可以保存多套 AI 配置。在 设置 的 AI 配置列表中，可对每个配置执行**应用**、**复制**（副本命名为"原名称 (复制)"）或删除，也可以直接在聊天面板顶部切换当前配置，数量不限。

从旧版本升级时，原来的**配置历史**（最多 20 条）会自动迁移为已保存配置。

## AI 建议缓存

electerm 会在本地缓存 AI 建议，以减少重复的 API 调用。缓存数量显示在配置表单底部。您可以随时点击 **清除** 按钮清空缓存。

## 聊天附件与重试

AI 聊天面板支持通过附件按钮或拖拽添加附件：

- 图片：PNG、JPEG、WebP、GIF——每条消息最多 5 MB。
- 文本文件：单个最多 50 KB，每条消息合计最多 100 KB（超长内容会截断）。

请求失败时，消息上提供重试操作：**Retry with selected model**（先切换到其他配置/模型再重试）、**Switch to Agent to retry**（切换到 Agent 重试）、**Retry without earlier images**（保留之前的文字但去掉图片，适合不支持视觉的模型）。

## Agent 模式审批

Agent 模式在 Ask/Agent 切换旁提供审批模式选择器：

- **手动审批**（默认）：每个动作类工具调用都会弹出权限对话框，展示工具、目标标签页/主机和完整命令，凭据已脱敏。可以只批准一次、永久允许这条完全相同的命令（白名单，最多 200 条），或取消整个任务。
- **自动审批**：动作类工具不再询问直接执行——只在你信任的会话和任务上使用。

只读操作（列标签页/书签/设置、读终端输出、浏览 SFTP）无需审批。Agent 还能创建主题、快捷命令和书签供你检查（创建的快捷命令绝不会自动运行），并能发现和修改应用设置（`list_settings` / `update_setting`，按设置目录校验）。审批模式和白名单仅保存在本机，不参与同步。

另见：[用智能体模式执行任务](https://docs.electerm.org/zh-cn/ai-agent/)。

## 注意事项

- electerm 的 AI 后端支持多种 LLM 通信格式（OpenAI Chat Completions、OpenAI Responses 和 Anthropic Messages），不限于 OpenAI。可通过 **API 路径** 选择对应格式（如 `/chat/completions`、`/responses` 或 `/messages`）。
- 始终查看您的提供商的文档，以获取有关 API URL 和可用模型的最新信息。
- 请注意您的 API 使用情况，因为根据您的提供商和计划，可能会产生费用。

有关特定提供商的更多信息：
- [OpenAI API 文档](https://platform.openai.com/docs/api-reference)
- [DeepSeek API 文档](https://platform.deepseek.com/)
- [Google Gemini API 文档](https://ai.google.dev/gemini-api/docs/openai)
- [OpenRouter API 文档](https://openrouter.ai/docs)
