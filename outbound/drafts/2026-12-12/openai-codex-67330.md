# Draft for openai/codex#67330

- OP: @amg-eco
- Title: macOS: Physical keyboard intermittently stops responding for several seconds, including after disabling Computer Use
- Created: 2026-12-12T00:31:23Z
- URL: https://github.com/openai/codex/issues/67330
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

### What version of the Codex App are you using?

Codex Desktop 26.1204.51411 (build 36969), with bundled Codex CLI 0.176.0-alpha.10 and Codex Computer Use / SkyComputerUseClient 26.1204.1002225 (build 1002225). Versions were verified from the installed application.

### What platform is your computer?

Apple silicon (arm64), macOS 27.2.1 (build 26B131).

### What issue are you seeing?

While Codex Desktop uses Computer Use on the Mac, the user's physical keyboard intermittently stops responding for several seconds, then responds again. The exact action that triggers the symptom and whether it affects all apps are unconfirmed.

### What steps can reproduce the bug?

The observed context was a Codex task with Computer Use active while the user was using the physical keyboard. No reliable re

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
gh issue comment 67330 --repo openai/codex --body-file outbound/drafts/2026-12-12/openai-codex-67330.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
