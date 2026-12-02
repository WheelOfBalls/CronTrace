# Implementation status

Updated: 2026-12-02. Resumable engineering record; no background work is implied.

## Overarching objective

Deliver the full focused CronTrace CLI: read-only GitHub collection, conservative schedule analysis, offline evidence replay, reproducible reports, tests/reviews/documentation and release preparation. Preserve explicit uncertainty. Work on a feature branch and open a final PR; do not merge or publish without owner approval. The owner's full-product instruction superseded M1-only scope.

## Completed functionality

- Planning history preserved from `docs/initial-research-and-architecture` (54387a5); implementation on `feat/crontrace-cli`.
- M1 core committed at be788e4; integrated product at ebb691a; subsequent review fixes/documentation are recorded in later commits.
- Validated internal contracts, run/rerun normalization, conservative candidate components, boundary context, conditional timing and unknown/pending/ambiguous/gap outcomes.
- Single five-field UTC schedule adapter with conformance/resource tests and explicit unsupported cases.
- Schema-v1 checksummed JSON evidence and separate false-default historical policy templates, strict bounded file validation/private exclusive output.
- Fixed-host GET collector with pinned YAML, event filtering, pagination/second partitioning, two-pass stability checks, partial coverage, bounded retries/rate stops and original-attempt recovery.
- Offline audit orchestration, active-horizon context selection, text/canonical JSON, qualified lag/coverage/outcome summaries.
- Working collect/audit/policy/help/version CLI, explicit errors/exit codes and installed-package tests.
- README/CLI/methodology/architecture/troubleshooting, MIT license, contribution/security/conduct guidance, review record, roadmap/remaining drafts, changelog, release checklist and pinned read-only CI configuration.

## Initial verification (2026-11-18)

Linux, Node 24.22.1, npm 11.9.0; `npm run verify` passed on 2026-11-18:

- TypeScript, ESLint, production build: pass.
- Unit/integration: **105 passed, 0 failed, 0 skipped**.
- Installed local tarball E2E: **5 passed, 0 failed, 0 skipped**.
- npm ci, npm pack dry-run, package contents and documented synthetic examples: checked. Package publication did not occur.
- Runtime npm audit: **0 vulnerabilities**. Full audit: **9 high-severity development-chain entries from one unpatched picomatch advisory**, GHSA-fc5q-39xc-vjpf. This historical finding was withdrawn upstream later on November 18; see the December follow-up below.
- Read-only live public collection succeeded (6 GETs, one run in selected context) on lowlysre/cron-drift. Selected run independently cross-checked through GitHub connector. Two offline JSON replays matched exactly and exited 3 with unknowns, appropriately without historical assertions. No live private-repository verification.
- Independent review passes and fixes documented in [REVIEW.md](REVIEW.md). Material fixes cover assertion completeness, conflicting start observations, output expansion, escaped-token handling, secondary cooldowns, narrowed-context replay, output-pipe failure and ignored private output names.

## Decisions and rationale

Use Node 24/TypeScript ESM, built-in test/fetch/crypto and pinned YAML/cron adapters. Store one small JSON contract instead of a multi-file archive. Keep historical assertions separate: current metadata cannot establish prior schedule/enablement/default-branch/retention facts. Never force nearest-slot assignment or count reruns twice. Fail explicitly on limits; do not silently sample. Keep `private: true` to prevent accidental publication.

## Limitations / unfinished validation

Named zones/DST, multiple cron entries, historical epochs and Enterprise hosts are unsupported. H is a conditional bound, not a maximum GitHub delay. High-frequency schedules may be mostly ambiguous/unknown. API traversal does not prove retained history; checksums do not authenticate provenance. Trusted local directories are required (parent replacement races remain). Linux is the only verified platform. The previously reported dependency blocker is resolved; dated audit results are below. External demand, independent user walkthroughs and adoption are unvalidated; no claims fabricated.

The technical hypothesis survived **for conservative conditional analysis and reproducible evidence**, not exact missed-event detection. Product-market usefulness remains unproven. Scope expansion is optional and gated by actual need.

## Merge and release handoff

The owner approved PR #2 on December 2. GitHub merged the reviewed head `e83f1f2` into `main` at `1886581190afa27b75bbfb308e3e2ced1b727dc8`. Its [PR CI](https://github.com/WheelOfBalls/CronTrace/actions/runs/46972429181) passed. A clean install, full verification, full audit and package inspection on the merge commit passed on Linux. All 105 unit/integration tests and five installed-package tests passed. A separate installation of the release tarball reproduced the example report byte for byte.

The local release archive is `/workspace/crontrace-release/crontrace-0.1.0.tgz`. Its SHA-256 digest is `5f7c4d921973f0baddcd685fad8ab64acd6d41ea401022b27088c976a5bd78e6`. GitHub draft release ID `466909588` targets the merge commit and provides source-install instructions. The release asset host returned HTTP 401 during upload. The draft contains no uploaded assets. The npm registry returned 404 for the public package name and `npm whoami` reported `ENEEDAUTH`.

**Resume release preparation** by inspecting the existing draft and its assets under [GitHub Releases](https://github.com/WheelOfBalls/CronTrace/releases). If binary distribution is desired, attach the reviewed archive and checksum using an account with access to the upload endpoint, then verify the remote digest. Public release publication is awaiting separate confirmation. Registry publication also needs an authenticated npm publisher and a reviewed publishable package. Source installation works from `main` today.

## December 2 maintenance follow-up

Resumed from clean PR head a790f202804470dd93dbe819da4ff156a779f61d; PR #2 was open at the time of that inspection. The upstream picomatch advisory was withdrawn as not a security issue. A new full audit found one critical advisory in development-only cross-spawn 7.0.6 via ESLint. Refreshed only that lockfile entry to 7.1.2 (within the parent's existing range) and changed CI from runtime-only to full dependency audit. Updated SECURITY.md, REVIEW.md and local draft D15; no runtime source or direct dependencies changed.

Fresh Linux verification on Node 24.22.3/npm 11.19.1 passed: 105 unit/integration tests, 5 installed-package E2E tests, strict types, lint and build; zero failures/skips. The full npm audit reports **zero known vulnerabilities**. A focused Linux spawn check preserves ordinary and metacharacter-containing arguments; no Windows exploit execution is claimed. The lockfile contains exactly one cross-spawn copy, 7.1.2, through ESLint. Logs are `/workspace/crontrace-december-fixed-verify.log` and `/workspace/crontrace-december-fixed-audit.json`.

Current release state and next steps are recorded in **Merge and release handoff** above.
