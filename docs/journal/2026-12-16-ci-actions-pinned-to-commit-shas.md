# 2026-12-16: CI actions pinned to commit SHAs

cycle-in's ADR-0013 pins third-party actions to full commit SHAs and notes that git-redundancy "should adopt the same
change; until it does, the fleet is inconsistent". cycle-in's stance reviews on 2026-10-31 and 2026-12-16 both found
all 16 `uses:` lines here still on mutable refs. Tags can be moved: the tj-actions/changed-files compromise
(CVE-2025-30066) moved existing version tags to point at a malicious commit. Ryan: *"Do the pin"*.

**What changed:** `.github/workflows/ci.yml` only. Each action is pinned to the commit its tag resolved to on
2026-12-16, with the version in a trailing comment, so **the code that runs is unchanged**:
checkout v4.4.0, rust-cache v2.9.3, cargo-deny-action v2.1.5, cache v4.3.0, install-action v2.91.3,
upload-artifact v4.6.2. Two exceptions:
- `dtolnay/rust-toolchain@stable` is a branch that moves by design; it's pinned to today's head and marked as a branch.
- `model-checking/kani-github-action@v1` turned out to be a **branch** that has moved past the last release. It's
  pinned to tag **v1.1** (`f838096`), the release the template pins, not to the branch's unreleased head.

**Checked:** no `uses:` line is left without a 40-character SHA; the workflow parses. CI on the PR is the real check.
**Not done:** no Renovate config here to keep the pins current (the template's ADR-1021 would add one). That's a
separate change, for after a compliance review of this repo.

## Later: the PR's CI found three serde_json advisories

PR #1's cargo-deny job failed on RUSTSEC-2026-0649 (RawValue from a map skips validation), RUSTSEC-2026-0650 (stack
overflow parsing untrusted input) and RUSTSEC-2026-0659 (non-UTF-8 error message from a `bool` map key), all in
serde_json 1.0.150. These advisories are newer than `main`'s last CI run (2026-08-13), so they aren't caused by the
pins. OSV gives 1.0.157 as the fix for all three; it was published 2026-12-07, so it's past the one-day wait.
`cargo update -p serde_json` changed only that entry in `Cargo.lock`, and all 96 tests pass.

The bump then failed cargo-vet (`serde_json:1.0.157 missing ["safe-to-deploy"]`), because exemptions name exact
versions. Resolved as on 2026-08-12 for anyhow: the exemption moves to 1.0.157, a one-line change, committed with
the lockfile so `--locked` keeps them together.
