# Rezwan Mail — current state

Last updated: 2026-12-20.

- GitHub repository: prome9001/thunderbird-outlook; connector verified admin and push access.
- Setup branch: rezwan/setup (documentation only, based on main).
- Intended development branch: rezwan/develop (not yet created).
- Product label: Rezwan Mail; proposed Android ID: com.rezwan.mail.
- Stable upstream tag/commit: NOT selected or verified for the development baseline yet.
- Application variant: NOT implemented.
- Account import: existing upstream capabilities identified; Rezwan Mail migration NOT implemented or tested.
- OAuth registration and signing: NOT configured. Never commit secrets.
- UI: NOT implemented.
- Build/tests: NOT executed; no APK produced.
- CI/update automation: NOT enabled or tested; maintenance plan in UPSTREAM-SYNC.md.

## Next steps
1. Local clone, fetch official upstream tags, identify latest stable Thunderbird Android tag, create development branch and bring these three planning docs onto it.
2. Verify environment and build original baseline.
3. Implement isolated application identity and migration; verify with test accounts and side-by-side installation.
4. Implement original productivity UI, verify and produce debug APK.
5. Configure reviewed CI and signing/update distribution.

## Session log
Append only concise changes, commands and outcomes, risks and next task per milestone. Never include secrets, private emails or real account information.
