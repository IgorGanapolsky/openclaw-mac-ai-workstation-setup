# Draft for openai/codex#69992

- OP: @zytakeshi
- Title: Headless native Computer Use cannot initialize on macOS 27.2 while the Sky service is running
- Created: 2026-12-22T04:15:01Z
- URL: https://github.com/openai/codex/issues/69992
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

### Environment

- macOS 27.2 (26B8119), Apple Silicon
- Codex desktop 26.1215.61830 (46709), Codex CLI 0.179.0
- Unified Computer Use 26.1215.61830 and Sky service build 1002610

### Reproduction

With the desktop app running, call `await cua.getApp('com.apple.calculator')` from the supported Unified Computer Use tool in a headless Codex session. This is a read-only check of the Calculator window.

### Observed

The tool returns `Sky Computer Use native pipe startup failed` before reading a window. The Sky service stays running and owns the native listener. The service's Accessibility and Screen Recording allow records are present. The error persisted after reopening the desktop app, refreshing the account-local unified plugin to match the desktop version, and restarting the Sky service o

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
gh issue comment 69992 --repo openai/codex --body-file outbound/drafts/2026-12-22/openai-codex-69992.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
