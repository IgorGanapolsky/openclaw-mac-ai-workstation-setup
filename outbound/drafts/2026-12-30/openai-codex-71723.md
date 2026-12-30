# Draft for openai/codex#71723

- OP: @Greatglooms
- Title: [macOS][Dots] Locked Use intermittently fails during scheduled Computer Use on 26.1218.102019
- Created: 2026-12-30T08:19:00Z
- URL: https://github.com/openai/codex/issues/71723
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

### What version of the Codex App are you using (From “About Codex” dialog)?

ChatGPT desktop 26.1218.102019 (build 49173); Computer Use plug-in 26.1222.1002638 (build 1002638)

### What subscription do you have?

Omitted for privacy

### What platform is your computer?

macOS 27.3.1 (26C91), Mac mini (M1 / Apple silicon)

### What issue are you seeing?

Work while locked / Locked Use is enabled, but automatic unlock becomes unavailable intermittently during actual scheduled Dot Computer Use turns. The Mac remains online and reachable. Native access works again after a manual unlock.

Exact runtime error:

```text
The Mac is locked and automatic unlock could not unlock it. Ask the user to unlock the Mac manually before continuing.
```

Unlike some older reports, the owner confirmed no loca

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
gh issue comment 71723 --repo openai/codex --body-file outbound/drafts/2026-12-30/openai-codex-71723.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
