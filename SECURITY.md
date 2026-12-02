# Security

CronTrace 0.1.0 is an initial release candidate. Security review and tests reduce known risks; they do not guarantee safety in every environment. Only the current development version is maintained before the first release.

## Permissions and credentials

The collector uses GET requests only, fixed to `https://api.github.com`, and rejects redirects and foreign pagination links. Public collection can be anonymous. Authorized private collection needs a fine-grained token with Actions read and Contents read on the selected repository; metadata read is implicit. No write permission is needed. Organization policies may require approval/SSO.

Use GH_TOKEN or GITHUB_TOKEN from a secret manager/CI secret. Never pass tokens in command arguments, checked-in files or issue reports. Credentials and arbitrary response bodies are not stored. Response handling checks for the configured token, including JSON escapes and decoded YAML; errors avoid echoing raw response/parser data. This is not a general secret scanner: workflow source may contain other credentials or sensitive configuration. Review before sharing evidence. The tool neither executes workflow YAML nor downloads artifacts/logs.

## Local data

Evidence includes the pinned workflow source and repository identifiers. Reports include policy notes and run links. Treat private-repository files as sensitive. New files use exclusive 0600 creation on the verified Linux platform; existing files are never overwritten. Reads are bounded regular-file UTF-8 JSON; symlink paths are refused. Use a trusted directory: parent-directory replacement races by another local actor are not fully prevented. SHA-256 detects changes, not forged provenance. Do not trust a checksum as a signature.

The collector and parser impose request/time/size/count bounds. Offline analysis has no networking. There is no telemetry. `private: true` in package.json prevents accidental publication during review.

## Reporting

For a public, non-sensitive bug, open an issue with a minimal synthetic reproduction. For a vulnerability, use the repository's **Security → Report a vulnerability** option if enabled: https://github.com/WheelOfBalls/CronTrace/security/advisories/new. If unavailable, open an issue requesting a private contact channel **without exploit details, credentials or private evidence**. No unverified maintainer email is provided. Do not test against other people's repositories or disclose secrets. Acknowledge that this student-maintained project has no guaranteed response time.

## Dependency review — 2026-12-02

The earlier picomatch finding [GHSA-fc5q-39xc-vjpf](https://github.com/advisories/GHSA-fc5q-39xc-vjpf) was withdrawn by the GitHub Advisory Database on 2026-11-18 as not a security issue. It is no longer an open dependency blocker; no local suppression or provider dismissal was used.

A fresh audit identified [GHSA-ghv9-86vm-4v8m](https://github.com/advisories/GHSA-ghv9-86vm-4v8m), a Windows batch-command injection advisory in cross-spawn versions before 7.1.0. The only installed copy came through ESLint as a **development dependency**, not the CronTrace runtime. The lockfile now resolves cross-spawn **7.1.2** within ESLint's existing compatible range. No direct dependency, override, runtime behavior or permissions changed.

The complete dependency audit (including development dependencies) now reports zero known vulnerabilities. CI runs the full audit so development-only alerts also fail the check. This is a dated scanner result, not a guarantee against unknown vulnerabilities. Linux compatibility is tested; the Windows exploit itself was not executed and Windows support remains unverified. Recheck upstream advisories before release.
