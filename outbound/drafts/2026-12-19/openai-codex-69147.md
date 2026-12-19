# Draft for openai/codex#69147

- OP: @el-hoshino-cli-bot
- Title: [macOS] Computer Use stops on factory.pixiv.net and cannot reattach to DuckDuckGo in later turns
- Created: 2026-12-18T13:50:02Z
- URL: https://github.com/openai/codex/issues/69147
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

### What version of the Codex App are you using (From “About Codex” dialog)?

ChatGPT desktop for macOS, using Codex, version `26.1212.42035` (build `42895`).

### What subscription do you have?

Personal ChatGPT account. Exact tier omitted.

### What platform is your computer?

macOS 27.3, Apple Silicon (`Darwin 27.3.0 arm64 arm`). DuckDuckGo for Mac 1.220.0 (build 907), regular window, controlled through native Computer Use.

### What issue are you seeing?

Please review the URL restriction encountered when navigating to `https://factory.pixiv.net/` (pixivFACTORY, a custom merchandise service). At approximately 13:34 UTC on 2026-12-18, Computer Use could read DuckDuckGo's controls and open a regular window. Immediately after navigating to the address, it stopped before returning any page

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
gh issue comment 69147 --repo openai/codex --body-file outbound/drafts/2026-12-19/openai-codex-69147.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
