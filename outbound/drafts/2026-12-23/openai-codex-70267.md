# Draft for openai/codex#70267

- OP: @mortalnow
- Title: macOS Computer Use: two Feishu keyboard filters survived a reset in another session until the helper exited
- Created: 2026-12-23T08:11:32Z
- URL: https://github.com/openai/codex/issues/70267
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

### What version of the Codex App are you using?

ChatGPT desktop 26.1218.42203 (build 47485), Codex Computer Use 26.1221.1002633 (build 1002633), from the installed macOS bundles.

### What subscription do you have?

ChatGPT Pro

### What platform is your computer?

macOS 27.3 (26C62), `Darwin 27.3.0 arm64 arm`. The affected app was Feishu/Lark desktop with the built-in Simplified Chinese Pinyin input source.

### What issue are you seeing?

Typing `wode` once on the physical keyboard produced `wwooddee` in Feishu's search field, visible while composing Pinyin. The problem persisted after quitting Skydive. In a multi-threaded session, I couldn't identify which Computer Use session still owned the keyboard filters or release them from the current thread.

This is related to #58228 and #668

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
gh issue comment 70267 --repo openai/codex --body-file outbound/drafts/2026-12-23/openai-codex-70267.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
