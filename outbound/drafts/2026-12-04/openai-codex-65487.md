# Draft for openai/codex#65487

- OP: @matthieuEv
- Title: [macOS][Computer Use] Firefox stays bound to the wrong profile after switching
- Created: 2026-12-03T13:48:41Z
- URL: https://github.com/openai/codex/issues/65487
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

## Reproduction

1. Open windows from two separate Firefox profiles on macOS.
2. In Codex, invoke `@Computer` and ask it to open a site in the second profile.
3. Bring a window from the second profile to the foreground and ask Codex to retry.

**Actual behavior:** Computer Use still targets a window from the first profile after the switch. This has happened multiple times.

**Expected behavior:** Computer Use can target the requested Firefox profile or asks the user to select the window before interacting with it.

OpenAI feedback reference: `01a23c1f-e2d2-71c0-9c81-66f3eda91add`.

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
gh issue comment 65487 --repo openai/codex --body-file outbound/drafts/2026-12-04/openai-codex-65487.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
