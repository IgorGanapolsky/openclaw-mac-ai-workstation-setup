# Draft for openai/codex#66730

- OP: @msleeds
- Title: macOS Computer Use: Evoto input fails with noWindowsAvailable / windowNotFoundAtPosition while AX and screenshots work
- Created: 2026-12-10T00:07:47Z
- URL: https://github.com/openai/codex/issues/66730
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

# macOS Computer Use: Evoto screenshots/AX work but input fails with noWindowsAvailable and windowNotFoundAtPosition

## Environment
- Desktop app display name ChatGPT, bundle com.openai.codex, version 26.1123.92249, build 32874; workflow running in Codex.
- macOS 26.6.2, build 25G83.
- Evoto 8.1.0 at /Applications/Evoto.app.
- Observed 9–10 December 2026, Australia/Brisbane.

## Expected
Computer Use should deliver input to the same Evoto main window it can inspect through screenshots and accessibility.

## Actual and reproduction
1. Open an existing Evoto image project and select an image in Edit mode.
2. Bind using cua.getApp('/Applications/Evoto.app'). Screenshot and AX inspection succeed.
3. Activate main-window Export or Profile via fresh AX indices: no visible state change. Keyboard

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
gh issue comment 66730 --repo openai/codex --body-file outbound/drafts/2026-12-10/openai-codex-66730.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
