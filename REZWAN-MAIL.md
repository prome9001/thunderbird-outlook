# Rezwan Mail — implementation brief

**Status:** Planning only. No APK or functional modifications yet.
**Repository:** https://github.com/prome9001/thunderbird-outlook
**Upstream:** https://github.com/thunderbird/thunderbird-android
**Application label:** Rezwan Mail
**Proposed application ID:** com.rezwan.mail

## Codex starting instructions

Read this file, PROJECT-STATE.md, UPSTREAM-SYNC.md and the upstream AGENTS.md, README and relevant architecture guides. Use focused searches and narrow Gradle tasks; do not dump entire files or logs unnecessarily. Work directly in the user's local clone. Update PROJECT-STATE.md after each milestone. Ask only for genuine blockers or security-sensitive decisions. Do not claim verification of unrun checks.

### Milestone 1: stable baseline
- Keep main as an upstream mirror. Fetch official upstream tags. Verify the newest stable **Thunderbird** release, not K-9-only, daily or beta releases.
- Start a development branch `rezwan/develop` from that verified tag, copying only these three planning files from rezwan/setup. Do not merge upstream main into the stable baseline.
- Follow the stable tag's AGENTS.md and architecture documentation. Inspect Gradle/JDK/SDK requirements and build the unmodified baseline. Record exact source/tag/commit and commands.
- Preserve existing Thunderbird and K-9 variants. Introduce an independent Rezwan Mail application variant using the white-label architecture where supported. Keep original shared engine and minimize module changes; respect API/internal boundaries, use existing Kotlin/Compose/Koin/MVI/design-system conventions. Use unique app ID, provider authorities, redirect URIs and app branding.
- Preserve Apache-2.0 license, notices and attribution; do not imply Microsoft or Thunderbird endorsement.

### Milestone 2: migration
- Reuse upstream settings import/export. Provide first-launch and Settings import from Thunderbird Android and K-9 exports, with preview, account selection, duplicate handling, partial-failure reporting.
- Use direct app-to-app transfer only if officially supported for this variant; otherwise make export/import the reliable path. Respect Android app isolation and content permissions. Import supported accounts, identities, signatures, server, folder, notification and sync preferences; verify rather than promise exact coverage.
- Never extract private databases or OAuth tokens, bypass sandboxing, overwrite original Thunderbird or copy passwords outside explicitly authorized supported workflows. Reauthenticate accounts as required; re-sync server-backed mail. Warn about local-only drafts, POP messages and unsupported settings before migration. Use dummy fixtures and test accounts for verification.
- Obtain independently registered OAuth client configuration and unique redirect URIs; do not reuse upstream credentials or disable authorization checks. If registration/verification is blocked, request user action; do not fake OAuth functionality.

### Milestone 3: UI
- Design a distinct native enterprise email interface inspired by Outlook workflows, with blue accents, light/dark theme, avatars, unified inbox, convenient account switching, conversations, unread/flagged/attachment filters, search, compose, folder navigation and swipe actions.
- Prefer existing implemented features. Implement priority/other inbox categorization transparently using local rules, only after core UI is stable. Defer complex follow-up/snooze/pinning features until specifically scoped.
- Keep all existing core functions accessible. Do not copy proprietary Outlook assets or produce an indistinguishable UI. Native Exchange/Graph/calendar functionality is not a baseline deliverable.

### Milestone 4: verification
- Keep existing TLS, certificate validation, HTML sanitization, credential storage and permissions. Treat external email/settings as untrusted. Never add trackers, telemetry, insecure network fallbacks, secret logging or hardcoded credentials.
- Use upstream wrapper, test framework and relevant lint/static/format checks. Run baseline and variant builds; test install alongside Thunderbird, migration, send/receive, sync, notifications, HTML rendering, accessibility and upgrades. Document exact commands/results and skipped device tests with reasons.
- Produce a debug APK for testing only. Sign release builds only using the user's protected signing material and reviewed build pipeline.

### Milestone 5: maintenance
Follow UPSTREAM-SYNC.md; maintain review gates and an emergency security-fix route. Do not publish until validated and approved.

## Token efficiency
Small logically scoped conventional commits; no speculative refactors. Use targeted repository searches, concise build failure summaries, reuse existing implementations and persist state in PROJECT-STATE.md. Security and correctness override token savings.
