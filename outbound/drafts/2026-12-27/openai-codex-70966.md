# Draft for openai/codex#70966

- OP: @JamesartJ
- Title: [macOS] Codex Micro Approve request and Return shortcut fail on Computer Use permission prompts
- Created: 2026-12-26T22:38:36Z
- URL: https://github.com/openai/codex/issues/70966
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

## Environment

- macOS, ChatGPT desktop 26.1218.51550 with Codex selected
- OpenAI × Work Louder Codex Micro connected via Bluetooth
- Checkmark key (ACT07) assigned to **Approve request**

## Steps to reproduce

1. Ask Codex to access an app through Computer Use. I tested with Device Hub.
2. Wait for “Allow ChatGPT to use Device Hub?” with **Always allow**, **Deny**, and **Allow this conversation** visible.
3. Press the Micro checkmark key.
4. With the same prompt still open, press Return on the Mac keyboard.

## Actual behavior

The Micro displays “This action isn't available here”. Return has no visible effect. The prompt stays open after both attempts. I ended the test by clicking **Deny**, which dismissed the prompt and denied access as intended.

## Expected behavior

When the permi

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
gh issue comment 70966 --repo openai/codex --body-file outbound/drafts/2026-12-27/openai-codex-70966.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
