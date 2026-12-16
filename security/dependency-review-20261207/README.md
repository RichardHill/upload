# Dependency review — 7 December 2026

draft-review-integration-incomplete. Baseline: `f169ccb96831fb584972e6481c0fbc291c6da8d6`. The baseline records committed source manifests and runtime/image declarations; it is not a live deployment inventory.

- Next.js 14.2.35, Clerk6.39.11, PostCSS8.5.34 and compatible transitive fixes reduce the audit backlog. This is partial remediation; Next.js 14 remains unsupported.
- Both npm and pnpm locks are updated. pnpm9.14.4 is the declared package manager. Tests use generated in-memory files, not customer workbooks.

## Passed checks

- pnpm frozen install with scripts disabled
- five artificial-file upload regression tests
- existing Next lint
- existing production build
- ESLint8.57.1 lint recheck after peer alignment

## Required follow-up

- Next.js 14 and ESLint major migration; npm reports a remaining critical Next package entry
- Clerk sign-in/session and browser upload integration with dedicated test credentials
- supported Node runtime/container matrix

`candidate-inventory.json` retains package matches, including unresolved entries. A package match is not proof of an exploitable application path, and a zero-match scan is not a security audit. Available upstream notices remain with the vendored or installed packages; notice collection here is technical evidence, not legal clearance. Local binary hashes are in `validation.json`; binaries are not committed.

Go 1.26.12 security fixes are pre-announced for 8 December and were not available at this review. Recheck after release before deployment. Source: https://groups.google.com/g/golang-announce/c/ax3cn9uKFxM .

Relevant upstream policies: https://go.dev/doc/devel/release#policy ; https://nextjs.org/support-policy ; https://containerd.io/releases/ . Package advisory IDs are resolvable at https://api.osv.dev/v1/vulns/ID .

Rollback: Revert the PR or select the previous release through the normal manual process. Reverting dependencies can reintroduce documented vulnerabilities. No schema/data migration is included.

No deploy, merge, credential rotation, customer workload or running platform modification was performed. CI checks added to the core Go repositories only build/test in an isolated runner and have read-only repository permissions.

Available notices for changed resolved modules are retained under `changed-notices/`, with hashes and explicit collection gaps in `notice-inventory.json`. Vendored notices remain canonical upstream files.
