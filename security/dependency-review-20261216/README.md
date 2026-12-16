# semver security update — 16 December 2026

GHSA-rfgr-cjwv-66j6 (CVE-2026-137201), medium: crafted untrusted range strings can consume quadratic CPU in synchronous range parsing. Upstream fixes are 6.3.2 and 7.8.6. This update stays within the existing major versions and changes lockfiles only. Upstream advisory JSON, updated package inventory, ISC licences, local build output and synthetic parser results are retained here.

All installed semver packages passed normal-range checks and crafted 64,000-character v/= prefix checks with a five-second per-process bound. The existing frontend build passed. Package matches were removed for this advisory; no claim is made that other advisories are fixed or that an exploitable application input path was established. No deployment or production jobs were used. Rollback is a lockfile revert and reinstall; it reintroduces the advisory match.

Existing upload tests pass. Next14 migration and other previously recorded security gaps remain open.
