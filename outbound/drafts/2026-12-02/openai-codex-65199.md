# Draft for openai/codex#65199

- OP: @BSK134
- Title: macOS Computer Use: URL stop followed by risk-review denial of provider-only discovery after reboot
- Created: 2026-12-02T08:31:36Z
- URL: https://github.com/openai/codex/issues/65199
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

## Problem

A native macOS Computer Use URL stop was followed by automatic risk-review denials that prevent even a later provider-only browser inventory. Please clarify the scope and supported recovery; this report does not request bypassing a restriction.

## Environment

- Desktop app version 26.1120.50957, build 30866.
- Installed native Computer Use service version 26.1119.1002056, build 1002056.
- macOS; native Yandex control via the official Computer Use tool.

## Observed sequence

1. On 2026-11-27 at 13:59:00.517 UTC, native application selection returned: `Computer Use is not allowed on the current browser URL`. It did not identify the evaluated URL or matching rule. No new page content was returned or publishing action performed.
2. Operating-system Accessibility and Screen Recor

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
gh issue comment 65199 --repo openai/codex --body-file outbound/drafts/2026-12-02/openai-codex-65199.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
