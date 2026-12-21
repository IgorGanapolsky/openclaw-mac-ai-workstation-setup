# Draft for openai/codex#69646

- OP: @rainibooo
- Title: macOS Computer Use: app.scroll('left'/'right') reaches a covered native window with zero horizontal delta
- Created: 2026-12-20T17:13:36Z
- URL: https://github.com/openai/codex/issues/69646
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

### What version of the Codex App are you using?

ChatGPT desktop 26.1215.41732 (build 45005), Computer Use 26.1217.1002610.

### What subscription do you have?

Undisclosed.

### What platform is your computer?

macOS 27.0, arm64. Reproduced on one Mac.

### What issue are you seeing?

Native Computer Use horizontal scroll calls complete and a scroll-wheel event reaches the intended view, but both axes are zero. A horizontal menu in iPhone Mirroring stayed in place. The same symptom is reproducible with a local AppKit receiver, without a phone.

### What steps can reproduce the bug?

1. Create a 312 × 680 pt AppKit test window containing a two-axis `NSScrollView` with a document larger than the viewport. Start well away from every edge. Keep the window inactive, with another window coveri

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
gh issue comment 69646 --repo openai/codex --body-file outbound/drafts/2026-12-21/openai-codex-69646.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
