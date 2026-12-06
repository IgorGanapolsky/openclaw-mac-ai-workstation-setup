# Draft for openai/codex#65888

- OP: @iqdoctor
- Title: [macOS][Computer Use] Add safe cleanup for accumulated helper update bundles
- Created: 2026-12-05T13:33:53Z
- URL: https://github.com/openai/codex/issues/65888
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

### What variant of Codex are you using?

ChatGPT desktop app (Codex) with Computer Use on macOS.

### What feature would you like to see?

Please add a supported storage view and safe cleanup for the per-user Computer Use helper directory at `~/.codex/computer-use/`.

The app should explain what is using the space and offer automatic pruning or a cleanup action for helper update staging directories that it has verified are inactive. It should preserve the active helper, any required rollback copy, and an installation in progress, and show what it will retain/remove and how much space cleanup will recover. Users should not have to inspect or delete app bundles manually.

### Additional information

Observed on 2026-12-05:

- ChatGPT desktop app `26.1123.101703`; macOS `13.7.8`, Intel `x86_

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
gh issue comment 65888 --repo openai/codex --body-file outbound/drafts/2026-12-06/openai-codex-65888.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
