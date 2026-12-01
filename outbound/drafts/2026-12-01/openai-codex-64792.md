# Draft for openai/codex#64792

- OP: @imaginetheroomsales-source
- Title: Desktop Work chat cannot access Computer Use to control Keynote on macOS
- Created: 2026-11-30T19:12:27Z
- URL: https://github.com/openai/codex/issues/64792
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

### Environment

- Codex Desktop 26.1120.50957 on macOS (Apple silicon)
- Work chat, with Settings → Computer Use → Any App enabled
- Reproduced November 30, 2026 Pacific time

### Steps to reproduce

1. Open a Work chat in the macOS desktop app.
2. Invoke the Computer plugin with `@Computer` and ask it to open or control Keynote.

### Actual behavior

The chat recognizes the `@Computer` mention, but no callable computer-control tools are available to the assistant. The assistant cannot launch or interact with Keynote through Computer Use. A separate shell fallback also failed to locate Keynote from the execution environment.

### Expected behavior

The Work chat should expose the Computer Use tools when the Computer plugin is invoked with Any App enabled. If the integration is unavailable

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
gh issue comment 64792 --repo openai/codex --body-file outbound/drafts/2026-12-01/openai-codex-64792.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
