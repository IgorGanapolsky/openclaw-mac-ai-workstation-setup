# Draft for openai/codex#69679

- OP: @coeyes
- Title: [macOS][Skydive] Lower the minimum to macOS 14.4 to match Computer Use, including Intel Macs
- Created: 2026-12-20T20:19:31Z
- URL: https://github.com/openai/codex/issues/69679
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

### What variant of Codex are you using?

App (ChatGPT desktop for macOS, Intel)

### What feature would you like to see?

Please lower Skydive's minimum from macOS 26 to macOS 14.4, the same as Computer Use, and include Intel Macs.

I use an iMac Pro (2017, 8-core Xeon W, 32 GB RAM, Radeon Pro Vega 64) on macOS 14.7.7. Apple's last supported release for this model is macOS 15, so a macOS 26 requirement rules it out for good, even though the hardware is still very capable.

In the Intel app installed on this Mac, most of the work seems to be done already:

| Component in ChatGPT.app | Architecture | Minimum macOS |
| --- | --- | --- |
| Skydive.app | x86_64 | 26.0 |
| Codex Computer Use.app | x86_64 | 14.4 |

- The Computer Use service already supports screen capture and input control on S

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
gh issue comment 69679 --repo openai/codex --body-file outbound/drafts/2026-12-21/openai-codex-69679.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
