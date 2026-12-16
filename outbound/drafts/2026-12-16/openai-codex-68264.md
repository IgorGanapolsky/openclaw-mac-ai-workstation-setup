# Draft for openai/codex#68264

- OP: @Ultorr
- Title: [macOS 27.3][Computer Use] Finder alert stops accepting physical clicks during read-only window observation
- Created: 2026-12-15T16:43:38Z
- URL: https://github.com/openai/codex/issues/68264
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

### What version of the Codex App are you using (From “About Codex” dialog)?

ChatGPT desktop 26.1212.21740 (41015), Codex Computer Use helper 26.1213.1002518 (bundle versions).

### What subscription do you have?

Undisclosed.

### What platform is your computer?

Darwin 27.3.0 arm64 arm • macOS 27.3 (26C62), Apple M4 Pro, built-in display only.

### What issue are you seeing?

While Computer Use was only observing Finder, I opened a Finder alert myself. Clicking its only confirmation button with the physical pointer failed. Return also failed on this run. The rest of Finder appeared blocked until I relaunched it.

The accessibility tree still exposed the button as enabled. The per-window screenshot was blank. This report is based on a physical click failure, not solely on the screenshot.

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
gh issue comment 68264 --repo openai/codex --body-file outbound/drafts/2026-12-16/openai-codex-68264.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
