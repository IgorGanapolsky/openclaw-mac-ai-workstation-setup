# Draft for openai/codex#64568

- OP: @Asterracy
- Title: macOS desktop Computer Use intermittently times out during native app interaction and loses REPL state
- Created: 2026-11-29T10:09:14Z
- URL: https://github.com/openai/codex/issues/64568
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

In Codex desktop on macOS, attach Computer Use to an Electron app with a scrollable form. Read the accessibility tree, click a visible control, navigate within the form, and inspect a screenshot. The first several calls succeed. Subsequent calls intermittently fail with `input_required did not complete within 10 MRTR rounds`. Some clicks take effect before the error. On two earlier retries, requesting a screenshot took around 294–297 seconds and the previously defined app binding was undefined. Restarting Codex restored access briefly, then the same error recurred.

Expected: return the updated UI state or a bounded timeout with a clear indication of which actions completed, so retrying does not duplicate actions. I have noticed this more often in 6.2-series sessions, but have not run a co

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
gh issue comment 64568 --repo openai/codex --body-file outbound/drafts/2026-11-29/openai-codex-64568.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
