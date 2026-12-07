# Draft for openai/codex#66020

- OP: @mehmetcelik7
- Title: Support a CLI-managed Computer Use runtime on macOS without the ChatGPT desktop app
- Created: 2026-12-06T13:55:46Z
- URL: https://github.com/openai/codex/issues/66020
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

### Requested behavior

Please provide a supported way to install, update, and validate the macOS Computer Use runtime from Codex CLI while keeping the ChatGPT desktop app uninstalled. Can the CLI also support an explicitly user-approved connection to an existing Chrome session?

### Reproduction

1. On macOS arm64, use Codex CLI 0.174.0 with the desktop-provided Computer Use integration already enabled.
2. Remove the ChatGPT desktop app while retaining the separately installed CLI and its existing configuration.
3. Start a fresh CLI session. Both the configured `node_repl` server and the `cua_repl` plugin still point to an executable inside the removed app bundle.

```text
MCP client for `node_repl` failed to start: MCP startup failed: No such file or directory (os error 2)
MCP startup in

---

## Draft comment

<!--
HUMAN REVIEW REQUIRED. Write a personalized diagnostic below.

Rules:
- DO NOT fabricate diagnostic commands, log labels, or internal behaviors
  you cannot verify in the actual source repo or the OP's bug report.
- Lead with one specific detail from the OP's report (proves you read it).
- Name one verified check or workaround.
- Link to https://igorganapolsky.github.io/openclaw-mac-ai-workstation-setup/troubleshooting.html
  with UTM tag ?utm_source=codex-issue&utm_medium=funnel&utm_campaign=qr-2026.
- End with the $19 quick-read CTA: https://buy.stripe.com/aFaeVd3Ug3n05pLfSH3sI0u?utm_source=codex-issue&utm_medium=funnel&utm_campaign=qr-2026
  and a refund clause.
- Cap length at ~2000 chars.
-->

(write here)

---

## Post command (when reviewed and edited)

```
gh issue comment 66020 --repo openai/codex --body-file outbound/drafts/2026-12-07/openai-codex-66020.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
