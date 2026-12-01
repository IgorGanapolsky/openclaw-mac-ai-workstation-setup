# Draft for openai/codex#64933

- OP: @nirvananirvan-tech
- Title: Codex Desktop command runner and computer-use helper fail to start on macOS 27.2.1
- Created: 2026-12-01T05:33:07Z
- URL: https://github.com/openai/codex/issues/64933
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

### What version of the Codex App are you using (From “About Codex” dialog)?

26.1120.41243 (arm64), as reported by the affected session

### What subscription do you have?

ChatGPT Pro

### What platform is your computer?

Apple M5 MacBook Air, macOS 27.2.1 (build 26B131), arm64

### What issue are you seeing?

On an Apple M5 MacBook Air running macOS 27.2.1 (build 26B131), Codex Desktop fails before it can run a local command or connect to Chrome. I first noticed the issue around the time of the macOS update.

To reproduce in a fresh desktop chat:
1. Ask Codex to run `sw_vers`.
2. Ask Codex to open `https://example.com/` using the Chrome extension.

Actual results:
- Command runner: `exec-server rejected request (-32603): No such file or directory (os error 2)`
- Computer use: `failed to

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
gh issue comment 64933 --repo openai/codex --body-file outbound/drafts/2026-12-01/openai-codex-64933.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
