# Dependency and release policy

Pull requests that change browser fixtures, packaging scripts or workflows run
lightweight checks on one Linux runner. Pushes and scheduled checks do not start
Rust builds. A release is built only when a maintainer starts the Release
workflow on the existing version tag:

```sh
gh workflow run release.yml --ref main -f tag=vX.Y.Z
```

At dispatch, the workflow checks the tag and Cargo version and pins the source
commit. It runs the Rust tests on Windows, Linux and macOS, uses Clippy at the
MSRV for all-target validation, and runs the dependency and browser checks. The
verified release archives carry the native startup and MCP smoke tests. The
`required-quality` job verifies each check required for its workflow.

Release archives are assembled and extracted on their native platforms. The
extracted executable runs HTTP/MCP smoke with the extracted allowlist in a
temporary workspace outside the source checkout. Each receipt records the Git
SHA, tag, archive checksum, source cleanliness and smoke outcome. Source
cleanliness includes tracked, staged and non-ignored untracked files before and
after archive verification; a changed HEAD aborts verification. Publishing
requires an explicit `source_dirty: false` and verifies all three
receipts and archive bytes without repackaging, then publishes SHA256SUMS and
attests the archives, checksums and source receipts.

## Repository activation

Dependency alerts were enabled and independently verified with HTTP 204 on
2026-12-12. Branch rules must be activated after this workflow reaches main and
passes there. Run `python scripts/configure_repository_checks.py` to inspect the
concrete ruleset, then `python scripts/configure_repository_checks.py --apply`.
The script discovers the successful aggregate check's actual GitHub context and
App identity on current main, refuses stale evidence, updates only its own named
ruleset and verifies the resulting configuration. Existing repository rulesets
are preserved. Activation is pending until that prerequisite is satisfied.

## Dependency lifecycle

`scripts/dependency_policy.py` rejects vulnerabilities, unmaintained dependencies
and yanked versions. `.github/dependency-exceptions.json` is empty by default.
Any exception must name an advisory (or `yanked:crate@version`), an owner, a
reason, an expiry date and a removal condition. Expired or incomplete exceptions
fail validation. Fresh resolution is available locally with `scripts/dependency_policy.py --fresh-resolution`.
It uses a disposable copy and leaves the committed lockfile untouched.
Dependabot checks Cargo and pinned GitHub Actions weekly.

The 0.6.6 implementation raises serde_json's minimum to 1.0.157, fixing
RUSTSEC-2026-0649, RUSTSEC-2026-0650 and RUSTSEC-2026-0659. The exact 0650 payload
runs in an isolated child process and against an ephemeral MCP service.
The `raw_value` feature remains covered explicitly.

Chrono is removed from direct use and from rmcp/schemars feature activation.
The small `clock` module uses Jiff while retaining stored RFC 3339 timestamps
and snapshot ID layouts. Compatibility tests cover offsets and fractional
precision. SHA-256 uses sha2 0.11.3, whose release fixes big-endian/AArch64 and
32-bit RISC-V backend issues; standard known-answer tests protect stored digest
compatibility. The precise reason for yanking 0.11.2 is not asserted beyond
upstream's published fixes.

Sources verified during implementation:

- https://rustsec.org/advisories/RUSTSEC-2026-0650.html
- https://rustsec.org/advisories/RUSTSEC-2026-0543.html
- https://github.com/RustCrypto/hashes/releases/tag/sha2-v0.11.3
