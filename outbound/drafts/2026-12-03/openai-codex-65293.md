# Draft for openai/codex#65293

- OP: @Rosemary1812
- Title: [macOS][Computer Use] calibre repeatedly crashes during accessibility queries
- Created: 2026-12-02T16:35:30Z
- URL: https://github.com/openai/codex/issues/65293
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

### What issue are you seeing?

calibre 9.14.0 has crashed repeatedly on macOS while servicing accessibility requests. Three crash reports on December 1–2, 2026 have the same main-thread signature: `EXC_BAD_ACCESS (SIGSEGV)` at `libqcocoa.dylib + 543444`, followed by AppKit `NSAccessibilityAttributeAccessorInfo getAttributeValue:forObject:`, `CopyMultipleAttributeValues`, and HIServices `_AXXMIGCopyMultipleAttributeValues`. Each report lists `SkyComputerUseService` in `voucherInfos`.

This suggests a possible interaction between a Computer Use accessibility query and calibre's bundled Qt Cocoa accessibility code; it does not establish which component contains the bug or prove causation. The crash on December 2 occurred after calibre had been excluded from Computer History observation; that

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
gh issue comment 65293 --repo openai/codex --body-file outbound/drafts/2026-12-03/openai-codex-65293.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
