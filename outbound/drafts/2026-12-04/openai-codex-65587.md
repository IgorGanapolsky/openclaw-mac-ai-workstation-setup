# Draft for openai/codex#65587

- OP: @brandykarl
- Title: macOS Computer Use helper continues display capture during ordinary desktop use
- Created: 2026-12-03T22:41:10Z
- URL: https://github.com/openai/codex/issues/65587
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

Observed while working B-5005. On macOS, a user reported a floating Computer Use cursor during ordinary desktop work. The macOS unified log showed the SkyComputerUseService receiving and decoding display frames at the time of the report. The suspected scheduled terminal runs were both already idle. The initiating client has not been identified, and no post-completion clicks or keystrokes were verified.

Sending SIGTERM to the identified SkyComputerUseService process stopped it. A subsequent process inventory showed no replacement service. Please investigate why display capture remained active and provide a way to identify and stop the owning capture session without terminating the shared helper.

Related: #46847 tracks cursor overlays after task completion without capture evidence. #36958 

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
gh issue comment 65587 --repo openai/codex --body-file outbound/drafts/2026-12-04/openai-codex-65587.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
