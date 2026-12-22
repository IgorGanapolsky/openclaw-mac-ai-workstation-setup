# Draft for openai/codex#70038

- OP: @rustik86-spec
- Title: macOS native Computer Use and Browser Use block avito.ru via site-safety; the native Computer Use service confirms the server site_status denial
- Created: 2026-12-22T07:45:32Z
- URL: https://github.com/openai/codex/issues/70038
- Suggested landing page: `troubleshooting.html`

## Bug report excerpt (first 800 chars)

### Summary

Both Codex surfaces — browser and native Computer Use — refuse `https://www.avito.ru` before any permission prompt. This report adds a **native Computer Use** confirmation not present in the existing Avito reports: the Computer Use service itself queries the server site-safety endpoint and caches a denial for this host.

This is a review request, not a bypass. Scope: my own listings only — duplicate check, filling an item card, uploading photos, saving a draft. No publication, payment, or promotion.

### Environment

- macOS 15.8.3, Intel (x86_64)
- Codex desktop app: `com.openai.codex` 26.1215.61830 (build 46709)
- Computer Use service: `com.openai.sky.CUAService` ("Codex Computer Use") 26.1217.1002610
- Google Chrome 160.0.8195.45
- Both app bundles pass `codesign --verify`.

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
gh issue comment 70038 --repo openai/codex --body-file outbound/drafts/2026-12-22/openai-codex-70038.md
```

After posting, append a row to `lead-log.md` with the issue URL, the OP,
the symptom mapping, and the resulting comment URL.
