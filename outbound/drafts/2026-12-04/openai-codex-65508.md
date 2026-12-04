# Draft for openai/codex#65508

- OP: @nokiyliao
- Title: [macOS] Computer Use error and screen check can hang or disconnect the Codex stream
- Created: 2026-12-03T15:07:36Z
- URL: https://github.com/openai/codex/issues/65508
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

### Product and environment

- ChatGPT desktop app with Codex on macOS, app version 26.1123.92249
- macOS 27.2.1 (26B131)
- Computer Use controlling Microsoft Windows App and a remote Windows application
- Observed on 2026-12-03, Asia/Taipei

### Problem

Computer Use actions or subsequent screen checks can hang the active Codex conversation. The user reports that the connection to the model server drops and the response stream cannot reconnect. This causes substantial disruption and requires interrupting the turn. The underlying cause and the component responsible have not been established.

A Computer Use call containing sequential keyboard actions returned:

`input_required did not complete within 10 MRTR rounds`

A subsequent attempt to inspect the window remained pending until the use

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
gh issue comment 65508 --repo openai/codex --body-file outbound/drafts/2026-12-04/openai-codex-65508.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
