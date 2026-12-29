# Draft for openai/codex#71443

- OP: @AlexandrosGounis
- Title: Computer Use on macOS: stream the screen as text instead of video
- Created: 2026-12-28T20:01:45Z
- URL: https://github.com/openai/codex/issues/71443
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

### What variant of Codex are you using?

App

### What feature would you like to see?

I'd like Computer Use on the Mac to read the screen as text instead of images or video. Send the whole screen once, then only the lines that changed after each step. It could also run a few steps in one call, and only take a screenshot when the text isn't enough.

For instance, on macOS we can use `AXUIElement` (Accessibility) to read the screen, `CGEvent` (Core Graphics) for the mouse and keyboard, and `NSWorkspace` (AppKit) to find and switch apps.

### Additional information

I've built this as an open source MCP server and plugin, and you can add it to Codex too: https://github.com/AlexandrosGounis/rubber-duckie

It is efficient, fast and works great when using the voice mode.  

On three tasks it a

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
gh issue comment 71443 --repo openai/codex --body-file outbound/drafts/2026-12-29/openai-codex-71443.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
