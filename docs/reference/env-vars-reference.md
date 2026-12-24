---
title: Docker Image Environment Variable Reference
sidebar_label: Environment Variables
description: Docker Image Environment Variable Reference
sidebar_position: 4
---
# Docker Image Environment Variable Reference

## MCP Variables

Variable | Description | Default
--- | --- | ---
`ENABLE_PLAYWRIGHT_MCP` | Enable Playwright MCP | `true`
`FIREWALL_DEBUG` | Enable firewall debug logs | `false`
`ENABLE_EMAIL_MCP` | Enable Email MCP | `true`
`MAIL_HOST` | The SMTP host to send email to | `localhost`
`MAIL_PORT` | The SMTP port to send email to | `25`
`MAILHOG_URL` | The Mailhog URL to check received emails | `http://localhost:8025`
`EMAIL_PERM_FILE` | The email permission file | `/agent/instructions/email-permissions.yaml`

> `ENABLE_PLAYWRIGHT_MCP` should always be true for the agent to work properly.

> We recommend to keep `ENABLE_EMAIL_MCP=true` to restrict the agent's ability in email sending. 
> Please update `Tools` section in `/agent/config/system.prompt.md` if turn off the email mcp. 

## Agent Variables

| Parameter | Description | Default |
|-----------|-------------|---------|
| `AI_PROVIDER` | AI provider name: `anthropic`, `openai`, `gemini`, `deepseek`, `gemma`, `openai-compatible`. Use `openai-compatible` for any vendor that speaks the OpenAI Chat Completions wire format (e.g. OpenRouter, Groq, self-hosted vLLM). | `anthropic` |
| `AI_MODEL` | AI model name | — |
| `AI_API_KEY` | AI API key. For `gemma`, set to any non-empty string — Ollama does not validate it. | — |
| `AI_BASE_URL` | Base URL used by two providers, with different path semantics. For `AI_PROVIDER=gemma`, the bare Ollama host; `/v1` is appended (e.g. `http://localhost:11434`). For `AI_PROVIDER=openai-compatible`, the vendor's full base path including any version segment, used verbatim with only `/chat/completions` appended (e.g. `https://openrouter.ai/api/v1`). Required for both; ignored for all other providers. | — |
| `AI_MAX_TOKENS` | Max tokens for a single response | `8192` |
| `AI_TEMPERATURE` | Temperature (0.0 for strict QA/Logic, 0.7 for creative). Only sent by `openai-compatible` (and only when `AI_TEMPERATURE_ENABLED=true`); other providers validate the value but do not send it. | `0.0` |
| `AI_TEMPERATURE_ENABLED` | Whether `AI_PROVIDER=openai-compatible` sends temperature at all; set to `false` for reasoning models that reject the field. Ignored by all other providers. | `true` |
| `AI_EXTRA_HEADERS` | JSON object of extra HTTP headers sent with each request when `AI_PROVIDER=openai-compatible` (e.g. `{"HTTP-Referer":"https://example.com"}`). Merged over the default `Authorization`/`Content-Type` headers, so a same-named entry overrides the default. Treated as sensitive. Ignored by all other providers. | — |
| `GLOBAL_CONTEXT` | Path to a JSON file of global variables/URLs injected into the system prompt | `/agent/instructions/global-context.json` |
| `EXTRA_INSTRUCTION` | Path to a Markdown file whose content is appended to the system prompt; ignored if the file does not exist | `/agent/instructions/extra-instructions.md` |
| `PRESET_CONTEXT` | Path to a JSON file of preset context values seeded into the context store before any task runs; ignored if the file does not exist | `/agent/instructions/preset-context.json` |
| `SKILLS_DIR` | Directory of user `<skill-name>/SKILL.md` skill folders (same layout as Anthropic's Agent Skills); the model loads a skill's full instructions on demand via the `load_skill` tool. Ignored if the directory does not exist or is empty. Point it at a different folder to swap skills without editing task files. | `/agent/skills` |
| `EXTRA_MCP_CONFIG` | **(1.6.0+)** Path to a JSON file of MCP servers merged over the default `mcp-config.json` by server name: a new name is added, an existing name replaces the default entry in full. Ignored if the file does not exist. Relative paths resolve against `/agent`. See [Customize MCPs](../how-it-works/mcp-guide.mdx#customize-mcps) | `/agent/instructions/extra-mcp-config.json` |
| `RERUN_CONFIG_PATH` | Path to the JSON file listing the tasks [`rerun-tests`](./usage.mdx#rerun-tests-command) replays; read only by a rerun, which fails if the file does not exist. Relative paths resolve against `/agent`. See [`rerun-config.json`](./configuration-files.mdx#rerun-configjson) | `/agent/instructions/rerun-config.json` |
| `TEST_RUN_TIMEOUT` | Maximum total duration (in seconds) for the entire test run before it is stopped with status `timeout` | `7200` (2 hours) |
| `STEP_TIMEOUT_SEC` | Maximum duration (in seconds) the agent may idle without receiving an LLM response per step before the task is marked failed | `120` (2 minutes) |
| `TOOL_CALL_TIMEOUT_SEC` | Maximum duration (in seconds) a single MCP tool call may run before it is aborted and reported as a tool error | `180` (3 minutes) |
| `MAX_SNAPSHOTS_HISTORY` | Maximum number of recent `browser_snapshot` tool results to keep in LLM message history; negative values are treated as `2`; `0` blocks direct `browser_snapshot` calls at runtime (use `take_verification_snapshot` instead) | `2` |
| `CONTEXT_COMPRESSION` | Enables message compression flow; evaluates to `true` only when set to `true` (case-insensitive) | `false` |
| `COMPRESSION_DEBUG` | Emits one compression debug log right before the next LLM call after a compression; evaluates to `true` only when set to `true` (case-insensitive) | `false` |
| `COMPRESSION_DEBUG_INCLUDE_REQUEST` | When `COMPRESSION_DEBUG=true`, logs the compressed messages (summary and continue prompt) instead of the compact summary mode | `false` |
| `COMPRESSION_THRESHOLD_MIN` | Initial input token threshold for compression eligibility; non-positive values fall back to `12500`. Requires `CONTEXT_COMPRESSION=true`. | `12500` |
| `COMPRESSION_THRESHOLD_LEAP` | Step size for advancing the compression threshold after each compression; non-positive values fall back to `5000`. Requires `CONTEXT_COMPRESSION=true`. | `5000` |
| `LARGE_CONTENT_THRESHOLD` | UTF-8 byte threshold for large content guards in API logging and snapshot retention; non-positive values fall back to `10000` | `10000` |
| `RATE_LIMIT_RETRY` | Maximum number of allowed rate-limit retries per task; negative values allow unlimited retries | `1` |
| `MAX_ITERATIONS` | Maximum number of LLM call iterations per task before the loop is forcibly stopped | `300` |
| `ENABLE_API_LOGGING` | Enables LLM API request/response logging to `/agent/outputs/api-log.json`; evaluates to `true` only when set to `true` (case-insensitive) | `false` |
| `MAXIMUM_RESTRICTED_TOOL_USAGE` | Maximum number of cumulative calls to restricted tools allowed between verified progress checkpoints. When the count exceeds this limit the task fails immediately. `0` or negative values disable the guard. The counter resets to `0` at the start of each task. | `3` |
