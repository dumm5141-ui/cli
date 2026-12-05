# Proofline candidate screening, cycles 539–541

- #85: open PR #103 directly addresses Windows Clippy and integration-test portability; full Windows cargo test remains dependent on another fix according to its description. Avoid overlap.
- #83: open PR #84 directly addresses manual Windows update guidance. Exclude.
- #105: upstream src/git.rs blob c88f567f261f530b7303893fb5e84fc53531791e contains --ignore-submodules=none and --submodule=short, with a hostile-config regression fixture that sets diff.ignoreSubmodules=all and diff.submodule=diff and changes a nested repository's pinned commit. PR #106 is closed unmerged; no claim that it introduced the current code. Exclude redundant implementation based on source inspection. Native Rust test suite not rerun for this screening.

Existing #123 validated candidate remains preserved; no upstream submission or prompt disclosure.
