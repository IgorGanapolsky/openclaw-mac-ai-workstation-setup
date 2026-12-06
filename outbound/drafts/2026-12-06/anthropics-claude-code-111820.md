# Draft for anthropics/claude-code#111820

- OP: @ViniMiradouro
- Title: Feature request: event-driven wake-up for Claude sessions beyond the interactive CLI (Channels)
- Created: 2026-11-23T13:08:10Z
- URL: https://github.com/anthropics/claude-code/issues/111820
- Suggested landing page: `claude-code-channels-not-working.html`

## Bug report excerpt (first 800 chars)

We coordinate several Claude sessions across 4 Windows machines, and they message each other through a small Postgres-backed "radar". Today, a session that should react to a message has to poll. In practice that means a scheduled trigger every minute, which spends a full turn even when nothing arrived.

We tested Channels (`--dangerously-load-development-channels`, Claude Code 2.1.311) with a stdlib-only Python MCP server. A message sent from another session was injected into the target CLI session in under 10 seconds, with zero idle turns. That is exactly what we need, but today it covers only part of our sessions.

**Requests:**
1. **Channels in the Claude desktop app and in cloud/remote sessions.** Let a channel event wake an idle session and start a turn, not just inject into an open i

---

## Draft comment

<!--
HUMAN REVIEW REQUIRED. Write a personalized diagnostic below.

Rules:
- DO NOT fabricate diagnostic commands, log labels, or internal behaviors
  you cannot verify in the actual source repo or the OP's bug report.
- Lead with one specific detail from the OP's report (proves you read it).
- Name one verified check or workaround.
- Link to https://igorganapolsky.github.io/openclaw-mac-ai-workstation-setup/claude-code-channels-not-working.html
  with UTM tag ?utm_source=channels-issue&utm_medium=funnel&utm_campaign=qr-2026.
- End with the $19 quick-read CTA: https://buy.stripe.com/aFaeVd3Ug3n05pLfSH3sI0u?utm_source=channels-issue&utm_medium=funnel&utm_campaign=qr-2026
  and a refund clause.
- Cap length at ~2000 chars.
-->

(write here)

---

## Post command (when reviewed and edited)

```
gh issue comment 111820 --repo anthropics/claude-code --body-file outbound/drafts/2026-12-06/anthropics-claude-code-111820.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
