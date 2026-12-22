# Draft for openai/codex#69861

- OP: @HZWZ01
- Title: [macOS] Computer Use window capture fails on the secondary display and follows the Main Display setting (-3811)
- Created: 2026-12-21T16:06:19Z
- URL: https://github.com/openai/codex/issues/69861
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

### Reproduction
1. On macOS with two extended displays, open a TextEdit document on the main display. Ask Computer Use to read and screenshot the window.
2. Move the same document to the secondary display and repeat.
3. Without moving the document, make its display the main display and retry.
4. Move the document back to the first display, which is now secondary, and retry.

### Observed
Capture succeeded, failed, succeeded, then failed. Both physical displays worked when primary and failed when secondary. The error was ScreenCaptureKit SCStreamErrorDomain -3811 (failed to start stream). Requesting a screenshot through a previously working app handle also failed after moving the window to the secondary display.

### Expected
Window capture should follow the target window across displays.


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
gh issue comment 69861 --repo openai/codex --body-file outbound/drafts/2026-12-22/openai-codex-69861.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
