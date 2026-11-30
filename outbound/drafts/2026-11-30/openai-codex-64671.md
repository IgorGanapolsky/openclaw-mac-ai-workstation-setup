# Draft for openai/codex#64671

- OP: @MarMarLabs
- Title: macOS Computer Use times out while an orphaned helper holds computeruse.sock
- Created: 2026-11-30T03:38:34Z
- URL: https://github.com/openai/codex/issues/64671
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

Computer Use timed out in two Codex chats on my Mac. The desktop log said the managed helper was available, but an older copy of `SkyComputerUseService` still owned `computeruse.sock`.

## What I saw

On November 29, `cua.getApp("Claude")` timed out after 30 seconds and again after 60. A fresh chat also timed out on `cua.getState()` and `cua.getApp("Finder")`. The tool returned `js execution timed out; kernel reset, rerun your request`.

I found two helper processes at the same executable path. The older one had parent PID 1. Its mapped executable had a different inode from the installed file, and it had the socket and its lock file open. The other helper was a child of the desktop app and matched the installed executable. It logged `socket lock is unavailable errno=35` about every five se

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
gh issue comment 64671 --repo openai/codex --body-file outbound/drafts/2026-11-30/openai-codex-64671.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
