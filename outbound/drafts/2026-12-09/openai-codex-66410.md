# Draft for openai/codex#66410

- OP: @dzenlotus
- Title: Computer Use sessions remain active after task completion on macOS
- Created: 2026-12-08T15:00:22Z
- URL: https://github.com/openai/codex/issues/66410
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

After several completed Computer Use tasks, multiple virtual cursors remained visible on screen. WindowServer CPU usage was approximately 54%. After terminating the Computer Use service, client and three helper processes, WindowServer CPU usage dropped to 7%, while ChatGPT and Codex remained running.

Expected behavior: Computer Use sessions and cursor overlays should be cleaned up automatically after task completion.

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
gh issue comment 66410 --repo openai/codex --body-file outbound/drafts/2026-12-09/openai-codex-66410.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
