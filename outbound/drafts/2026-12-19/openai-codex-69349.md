# Draft for openai/codex#69349

- OP: @bjoernehrhardt-dev
- Title: [macOS] Computer Use repeatedly asks for app permission after “Always allow”
- Created: 2026-12-19T08:25:12Z
- URL: https://github.com/openai/codex/issues/69349
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

### What version of the Codex App are you using (From “About Codex” dialog)?

ChatGPT desktop 26.1215.40051 (build 44273)

### What subscription do you have?

ChatGPT Pro Lite

### What platform is your computer?

Darwin 27.3.0 arm64 arm (Apple silicon)

### What issue are you seeing?

ChatGPT Computer Use repeatedly asks for permission to access the same native macOS application even after I have selected “Always allow this app” many times. Today (December 19, 2026), it happened again while testing my own app, PicWerkzeug neu. The German prompt reads “Zulassen, dass ChatGPT PicWerkzeug neu verwendet?” and offers “Diese App immer zulassen” (Always allow this app). The repeated confirmations significantly interrupt my development workflow. The screenshot below shows the actual prompt.

<img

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
gh issue comment 69349 --repo openai/codex --body-file outbound/drafts/2026-12-19/openai-codex-69349.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
