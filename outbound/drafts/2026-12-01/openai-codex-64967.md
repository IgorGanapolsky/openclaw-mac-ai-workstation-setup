# Draft for openai/codex#64967

- OP: @shinsaku4325-hub
- Title: macOS Computer Use: background coordinate click silently does nothing in a minimal Tk/Aqua app
- Created: 2026-12-01T10:44:39Z
- URL: https://github.com/openai/codex/issues/64967
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

## Environment
- Apple Silicon Mac mini, macOS 27.2.1 (26B131), arm64
- ChatGPT desktop 26.1120.50957, local Codex chat, bundled Computer Use
- Installed Codex Computer Use helper: 26.1119.1002056 (build 1002056)
- Python 3.12.16, Tk 9.0.4, Aqua windowing system
- Reproduction date: 2026-12-01 JST

## Steps to reproduce
1. Launch the minimal TkClickProbe app on the Mac using the fixture below. It opens a 320 × 190 Tk window showing a counter at 0 and a single “+1” button. Its bundle ID is jp.seiun.ema.tk-click-probe.
2. In a local Codex chat, use Computer Use to acquire a fresh screenshot of TkClickProbe.
3. In background app-control mode, use the screenshot coordinates to click the center of “+1” once. In our run the coordinates in the captured window image were (160, 138).
4. Acquire the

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
gh issue comment 64967 --repo openai/codex --body-file outbound/drafts/2026-12-01/openai-codex-64967.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
