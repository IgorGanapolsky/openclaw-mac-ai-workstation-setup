# Draft for openai/codex#70511

- OP: @ovcharenkomv-bot
- Title: Codex computer use on macOS returns an empty app list while Windows App is open
- Created: 2026-12-24T09:51:34Z
- URL: https://github.com/openai/codex/issues/70511
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

### Description
Codex computer use no longer lists native macOS applications: the application inventory returns `apps: []` while Windows App is open. The in-app browser remains available. Previously, computer control worked, but also intermittently returned `noWindowsAvailable`.

### Steps to reproduce
1. Open Windows App on macOS.
2. In Codex, request access to the open application.
3. Check the computer-use application inventory.

### Expected behavior
Windows App appears as an available application and can be selected.

### Actual behavior
The application inventory is empty, so Codex cannot access Windows App.

### Troubleshooting
The account holder reports checking macOS Accessibility and screen recording permissions and restarting Codex. The issue persists. OpenAI support suggested ch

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
gh issue comment 70511 --repo openai/codex --body-file outbound/drafts/2026-12-24/openai-codex-70511.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
