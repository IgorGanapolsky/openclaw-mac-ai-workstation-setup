# Draft for openai/codex#65836

- OP: @shessenauer
- Title: [macOS][Voice] Claims computer access is disabled while the same task successfully uses CUA
- Created: 2026-12-05T07:38:16Z
- URL: https://github.com/openai/codex/issues/65836
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

### What version of the Codex App are you using (From “About Codex” dialog)?

26.1123.92249, build 32874, production channel. Verified through the first-party `mcp__codex_app__check_app_update` tool rather than the About dialog.

### What subscription do you have?

Not recorded in this diagnostic; no tier is inferred.

### What platform is your computer?

macOS 26.6.2 (build 25G83), Apple Silicon. `uname -mprs`: `Darwin 25.6.0 arm64 arm`.

### What issue are you seeing?

During an active realtime Voice conversation directing an existing local Codex task, I asked it to display an HTML status page on a selected monitor and replace an existing full-screen browser page. Voice accepted the display task, but when asked to inspect the existing full-screen content, repeatedly claimed it had no com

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
gh issue comment 65836 --repo openai/codex --body-file outbound/drafts/2026-12-05/openai-codex-65836.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
