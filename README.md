# traceroot-opencode-plugin

[![npm version](https://img.shields.io/npm/v/%40traceroot-ai%2Fopencode-plugin)](https://www.npmjs.com/package/@traceroot-ai/opencode-plugin)

traceroot plugin for [OpenCode](https://opencode.ai) that sends per-turn traces to [traceroot](https://traceroot.ai).

Each OpenCode session is traced with turns, LLM calls, tool executions, token usage, and each turn's outcome.

---

## Installation

Install [@traceroot-ai/opencode-plugin](https://www.npmjs.com/package/@traceroot-ai/opencode-plugin) from npm:

```bash
# OpenCode 2
opencode plugin add @traceroot-ai/opencode-plugin
# OpenCode 1
opencode plugin @traceroot-ai/opencode-plugin --global
```

Or add it to the `plugins` list in your `opencode.json` (`plugin` in OpenCode 1):

```json
{
  "plugins": ["@traceroot-ai/opencode-plugin"]
}
```

Tested with OpenCode 2.5 and OpenCode 1.17 to 1.19, on Linux x64 and macOS arm64.

---

## Configuration

Tracing is opt-in. Set the following environment variables before starting OpenCode:

| Variable                    | Required | Description                                                                                                |
| --------------------------- | -------- | ---------------------------------------------------------------------------------------------------------- |
| `TRACE_TO_TRACEROOT`        | Yes      | Set to `true` to enable tracing.                                                                           |
| `TRACEROOT_API_KEY`         | Yes      | Your traceroot API key. Find it at [app.traceroot.ai](https://app.traceroot.ai) under Settings > API Keys. |
| `TRACEROOT_HOST_URL`        | No       | traceroot base URL. Defaults to the hosted service. Set this only when self-hosting.                       |
| `TRACEROOT_CAPTURE_CONTENT` | No       | Set to `false` to leave out prompts, model text, tool input and output, and error messages. On by default. |

Example (add to `~/.zshrc`, `~/.bashrc`, or your shell profile):

```bash
export TRACE_TO_TRACEROOT=true
export TRACEROOT_API_KEY="tr-..."
# Optional: only needed for self-hosted deployments
# export TRACEROOT_HOST_URL="https://your-traceroot.example.com"
```

Restart OpenCode after setting the variables. OpenCode 2 keeps a background service running between commands, so restart it with `opencode service restart`.

---

## License

Apache-2.0
