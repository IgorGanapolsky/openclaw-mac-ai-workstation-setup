# Draft for openai/codex#71549

- OP: @xjshi
- Title: [macOS] A long Computer Use call in one thread delays completion and accepted steers in another
- Created: 2026-12-29T10:28:17Z
- URL: https://github.com/openai/codex/issues/71549
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

### What version of the Codex App are you using?

Desktop 26.1218.102019 (build 49173), bundled `codex-cli 0.180.0-alpha.5.1`, CUA Node runtime `24.24.0-cua.1`.

### What subscription do you have?

Withheld for privacy.

### What platform is your computer?

macOS 27.3.1, Apple Silicon (arm64).

### What issue are you seeing?

Thread A finishes displaying a text-only answer but stays in the running state while an unrelated thread B is executing a long Computer Use call. A steer submitted to A during that interval can be acknowledged immediately but appear to have no effect until B's call finishes.

Both threads used the same desktop app-server. Across eight observed delayed completions, A's completion was within 10 ms of B's CUA handler returning. Five had no subagent messages. The followin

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
gh issue comment 71549 --repo openai/codex --body-file outbound/drafts/2026-12-29/openai-codex-71549.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
