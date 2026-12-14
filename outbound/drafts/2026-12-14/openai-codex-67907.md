# Draft for openai/codex#67907

- OP: @naufil
- Title: [macOS] Computer Use should explain why Terminal is blocked and whether the user can change it
- Created: 2026-12-14T12:30:32Z
- URL: https://github.com/openai/codex/issues/67907
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

### What variant of Codex are you using?

ChatGPT desktop app, Work mode on macOS (Apple silicon)

### What feature would you like to see?

When Computer Use blocks an app, please show **what kind of restriction applies and who, if anyone, can change it**. For example, distinguish a product safety restriction, a workspace rule, a missing macOS permission and a user decision.

I asked Work to inspect the open tabs in Apple Terminal without typing commands. Computer Use could detect Terminal, but trying to read its window returned this message:

> Computer Use is not allowed to use the app 'com.apple.Terminal' for safety reasons.

That leaves me guessing whether to check my Mac, contact the workspace admin or simply stop troubleshooting. If Terminal is intentionally excluded, please say so i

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
gh issue comment 67907 --repo openai/codex --body-file outbound/drafts/2026-12-14/openai-codex-67907.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
