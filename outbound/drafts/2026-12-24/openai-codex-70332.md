# Draft for openai/codex#70332

- OP: @DionysusLing
- Title: Computer Use on macOS: support target-bound text entry with a queryable verification receipt
- Created: 2026-12-23T14:20:21Z
- URL: https://github.com/openai/codex/issues/70332
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

### What variant of Codex are you using?

Codex app on macOS (Computer Use). We also tested this interaction pattern through a local stdio MCP server in Codex CLI.

### What feature would you like to see?

Please consider an optional text-entry action for an explicitly authorized draft that binds the edit to a specific target and lets the agent check the result without repeating the write.

Example: “Put this multilingual paragraph into the empty Notes field of the open draft. Keep the bold phrase, verify it, and don't submit.” If focus changes, an editor rejects part of the edit, or the response is lost, the agent needs to know whether typing again would duplicate content or hit a different field.

A minimal contract could be:

1. Bind a short-lived target to the app, window, document or 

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
gh issue comment 70332 --repo openai/codex --body-file outbound/drafts/2026-12-24/openai-codex-70332.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
