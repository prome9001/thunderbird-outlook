# Rezwan Mail — upstream maintenance policy

This is a plan, not a running automation.

## Branches and source
- origin: https://github.com/prome9001/thunderbird-outlook.git
- upstream: https://github.com/thunderbird/thunderbird-android.git
- main: clean mirror of upstream main; no product-specific changes
- rezwan/develop: Rezwan Mail stable-source development branch
- rezwan/integrate/<tag>: temporary branch for each verified stable release and required security patches

Fetch upstream tags. Filter release metadata to stable Thunderbird Android tags, excluding K-9-only, beta/daily and prerelease versions. Verify tag ancestry, release notes and exact commit; record in PROJECT-STATE.md and About screen. Integrate into the product branch via reviewable PR, not force sync. For security advisories evaluate affected Android modules and selectively backport verified upstream fixes if a stable tag has not arrived. Document backport provenance.

## Cloud CI implementation requirements
- Review inherited upstream workflows before enabling Actions on this public fork; never run upstream publishing, signing or privileged workflows with fork credentials.
- Use a dedicated scheduled workflow on the repository default branch (or a separate explicitly authorized automation repository). Do not assume schedules run from non-default branches. If maintaining a pristine main prevents adding a workflow there, use a separate monitor or obtain owner approval for a minimal CI-only main exception.
- Poll upstream stable releases and Android-relevant advisories, surface failures and stale monitor runs. Public fork scheduled workflows may require manual activation and may become disabled after inactivity.
- Pin external actions to reviewed commit SHAs; use explicit least-privilege permissions, isolated read-only checks, no privileged execution of untrusted PRs, and never expose signing credentials in test jobs.
- Create an integration branch/PR when a newer verified release appears; make it idempotent, do not run concurrent integration for the same release, report merge conflicts and failures. Never force overwrite or publish automatically.
- Require compilation, relevant unit tests, lint/static checks, migration regression and an on-device smoke/upgrade test before release. Clearly label skipped tests. Security review and approval before signing.
- Maintain a stable application ID and signing certificate, monotonic versionCode and version names containing source traceability. Protect and back up signing keys privately, using approved secret storage; never commit keystores or secrets. Do not use debug signing for production.
- Create signed GitHub Release APK with checksum, release notes, upstream tag/commit and any known limitations. Obtainium may track that repository's stable Rezwan Mail releases; check Android update installation on device.
- If an update fails verification, withhold release and keep the last verified version; expedite fixes for affected security issues. Do not distribute a knowingly vulnerable version as current.

## Manual session prompt
Read PROJECT-STATE.md and UPSTREAM-SYNC.md. Identify and verify the latest stable Thunderbird Android release and relevant advisories. Integrate securely, preserve Rezwan functionality, run applicable regression tests, document results and prepare a reviewed APK. Report conflicts, blockers and exact commands. Minimize tokens, not verification.
