# Draft for anthropics/claude-code#115228

- OP: @chirag127
- Title: [FEATURE] Channels: one gateway for more messaging platforms (Slack, Teams, Signal, Email, Matrix and others)
- Created: 2026-12-08T15:33:20Z
- URL: https://github.com/anthropics/claude-code/issues/115228
- Suggested landing page: `claude-code-channels-not-working.html`

## Bug report excerpt (first 800 chars)

### Preflight Checklist

- [x] I have searched existing requests and this feature hasn't been requested yet
- [x] This is a single feature request (not multiple features)

### Problem Statement

Channels let a running local session take messages from a phone. Today Channels support only Telegram, Discord and iMessage. The feature is a research preview, and it is not available on Amazon Bedrock, Google Cloud or Microsoft Foundry.

Many teams use Slack, Microsoft Teams or email, so they cannot reach their session.

### Proposed Solution

Add one channel gateway with a pluggable adapter for each platform. Suggested first adapters: Slack, Microsoft Teams, Email, Signal, Matrix and Mattermost. Each adapter would use the same session, permission and allowlist model that Channels use now.

If pos

---

## Draft comment

<!--
HUMAN REVIEW REQUIRED. Write a personalized diagnostic below.

Rules:
- DO NOT fabricate diagnostic commands, log labels, or internal behaviors
  you cannot verify in the actual source repo or the OP's bug report.
- Lead with one specific detail from the OP's report (proves you read it).
- Name one verified check or workaround.
- Link to https://igorganapolsky.github.io/openclaw-mac-ai-workstation-setup/claude-code-channels-not-working.html
  with UTM tag ?utm_source=channels-issue&utm_medium=funnel&utm_campaign=qr-2026.
- End with the $19 quick-read CTA: https://buy.stripe.com/aFaeVd3Ug3n05pLfSH3sI0u?utm_source=channels-issue&utm_medium=funnel&utm_campaign=qr-2026
  and a refund clause.
- Cap length at ~2000 chars.
-->

(write here)

---

## Post command (when reviewed and edited)

```
gh issue comment 115228 --repo anthropics/claude-code --body-file outbound/drafts/2026-12-09/anthropics-claude-code-115228.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
