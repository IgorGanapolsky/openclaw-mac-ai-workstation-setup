# Draft for openai/codex#70144

- OP: @ellisera
- Title: Bug report: Computer Use rejects an existing macOS Device Hub grant
- Created: 2026-12-22T17:33:34Z
- URL: https://github.com/openai/codex/issues/70144
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

In ChatGPT on macOS, Codex Computer Use reports “Computer Use permissions are not granted” when opening Device Hub. In System Settings → Privacy & Security → System & App Protection Override, Device Hub is already set to Always for Codex Computer Use. The setup window shows Screenshots as Done, but Device Control and Data Access offers only Allow All Apps. Restarting ChatGPT and the Mac didn’t resolve it. Last reproduced December 22, 2026, around 9:20 a.m. Pacific. Expected: Device Hub opens with its existing app-specific grant, without requiring whole-Mac access.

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
gh issue comment 70144 --repo openai/codex --body-file outbound/drafts/2026-12-23/openai-codex-70144.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
