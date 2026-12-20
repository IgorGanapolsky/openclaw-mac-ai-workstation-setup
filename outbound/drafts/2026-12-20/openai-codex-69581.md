# Draft for openai/codex#69581

- OP: @DaohuaXinxian
- Title: macOS: Codex Computer Use sees WeChat menus but cannot read the chat area after a system update
- Created: 2026-12-20T10:29:32Z
- URL: https://github.com/openai/codex/issues/69581
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

Is there a supported way to restore WeChat window access in Codex Computer Use?

WeChat desktop chat navigation previously worked for us. We recently updated macOS to try Skydive. In our first tests after the update, WeChat still opened and worked normally when used manually, but Codex Computer Use could no longer read the conversation list, chat area, or message box. We do not know whether the update caused the change. This is not a WeChat account sign-in failure.

**Environment:** macOS 27.3 (26C62); WeChat 4.2.1; ChatGPT desktop 26.1215.41732.

**Reproduction**
1. Open WeChat normally and open a conversation.
2. Ask Codex Computer Use to inspect the WeChat window.
3. The tool reports the window and its menus but no chat controls. In one window-capture test, the returned image was entire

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
gh issue comment 69581 --repo openai/codex --body-file outbound/drafts/2026-12-20/openai-codex-69581.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
