# Draft for openai/codex#69707

- OP: @jwlindeman
- Title: Support macOS app-specific Computer Use permissions without requiring system-wide override
- Created: 2026-12-21T01:54:11Z
- URL: https://github.com/openai/codex/issues/69707
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

### What feature would you like to see?

Please support macOS's OS-enforced per-application control permissions for the Codex Computer Use helper, without requiring the user to grant system-wide System & App Protection Override. Make access easy to inspect, limit, and revoke from the ChatGPT desktop app.

### Observed behavior

On a Mac with the new System & App Protection Override settings, I attempted to authorize Computer Use for Apple Shortcuts only. The helper appeared in System Settings with one selected app, but ChatGPT repeatedly reopened its device-control setup flow and attempts to inspect Shortcuts timed out. The instructions explicitly told me to remove and re-add the helper and select Override System Protections.

After granting the system-wide override and separate screen-rec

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
gh issue comment 69707 --repo openai/codex --body-file outbound/drafts/2026-12-21/openai-codex-69707.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
