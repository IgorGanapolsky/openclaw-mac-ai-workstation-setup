# Draft for openai/codex#71900

- OP: @wycx886
- Title: [macOS][Dot/Chrome] BOSS Zhipin and Liepin remain about:blank; Computer Use terminates with URL restriction
- Created: 2026-12-31T08:14:59Z
- URL: https://github.com/openai/codex/issues/71900
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

### Summary
On December 31, 2026, while using a Dot connected to a personal Mac mini, attempts to open BOSS Zhipin and Liepin through the official Chrome extension left both controlled tabs at `about:blank`. A subsequent attempt to inspect the native Chrome window with Computer Use terminated with a URL restriction message. No login screen or QR code appeared. The issue prevents normal user-authorized profile maintenance and job browsing.

### Environment (checked after the failure)
- macOS 27.2.1 (26B131), arm64, Mac mini
- ChatGPT Desktop 26.1218.102019 (build 49173)
- Google Chrome 159.0.8154.113
- Official Chrome extension / native Computer Use through a connected Dot

### Reproduction and observed results
1. Connect to the Mac mini and select the existing Chrome extension browser. Bro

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
gh issue comment 71900 --repo openai/codex --body-file outbound/drafts/2026-12-31/openai-codex-71900.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
