# Draft for openai/codex#69425

- OP: @zyq1120
- Title: Computer Use repeatedly requests permissions on macOS 27.3 despite granted access
- Created: 2026-12-19T16:02:41Z
- URL: https://github.com/openai/codex/issues/69425
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

## Environment
- MacBook Pro 14-inch (2021), Apple M1 Pro, 16 GB RAM
- macOS 27.3
- ChatGPT Plus
- Desktop app update checker reported the app was up to date.

## Steps to reproduce
1. Open Codex in the ChatGPT desktop app.
2. Request Computer Use to open Calculator.
3. Grant the requested device control permissions in System Settings.
4. Retry the request.

## Actual behavior
Screenshot permission shows Done, but Device Control and Data Access repeatedly shows Allow All Apps despite the relevant permissions being enabled. Computer Use is reported as unavailable or not connected to the current session.

## Troubleshooting attempted
- Re-granted permissions.
- Restarted the Mac and desktop app.
- Started a new Codex conversation.
- Successfully ran `tccutil reset Accessibility` and granted 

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
gh issue comment 69425 --repo openai/codex --body-file outbound/drafts/2026-12-20/openai-codex-69425.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
