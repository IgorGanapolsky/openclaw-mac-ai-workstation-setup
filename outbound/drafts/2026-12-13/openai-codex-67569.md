# Draft for openai/codex#67569

- OP: @GlobalFMM
- Title: [macOS][Computer Use] Dot task completes but screen-sharing and input access indicators remain active
- Created: 2026-12-12T22:54:37Z
- URL: https://github.com/openai/codex/issues/67569
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

### Summary
A ChatGPT Dot task launched from iOS finished using the Mac, but macOS continued to show that ChatGPT Computer Use was accessing the keyboard, mouse, and target app. The screen-sharing indicator and virtual cursor also remained visible. This happened with Outlook and was reproduced independently with Edge.

### Environment
- Apple silicon MacBook Air running the ChatGPT desktop app
- ChatGPT Dot conversation on iOS initiating Computer Use on the Mac
- Exact macOS and ChatGPT build numbers have not been verified

### Minimal reproduction
1. From a Dot conversation on iOS, ask it to access the Mac and bring an existing Microsoft Edge window to the foreground.
2. Let the task finish. Do not send any more Computer Use actions.
3. Check the macOS menu bar and privacy popover.

### A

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
gh issue comment 67569 --repo openai/codex --body-file outbound/drafts/2026-12-13/openai-codex-67569.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
