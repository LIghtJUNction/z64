# Contributing to z64

z64 is a strict, dependency-free Rust Base64 library. Preserve accepted-input semantics, error precedence, caller-buffer contracts, and target behavior across scalar/SIMD paths.

## Build and test

Use Rust stable or the package MSRV **1.99.1**, as pinned by Cargo.toml, rust-toolchain.toml and CI. Rust 1.89 is historical context for stable AVX-512 intrinsics, not the current crate MSRV. From this repository root:

```sh
cargo fmt --all -- --check
cargo clippy --locked --all-targets --all-features -- -D warnings
cargo test --locked
cargo test --locked --release --features force-scalar
cargo test --locked --release --features reference
cargo test --locked --release --features no-runtime-detect
```

For comparator changes run `cargo test --manifest-path comparison/Cargo.toml --locked`. CI also covers AArch64, bare-metal builds and Miri; report the platforms actually tested. Do not change the zero-dependency package boundary or trigger the release-request marker in a routine contribution.

## Review evidence

Provide input/output lengths, variant, buffer conditions, CPU architecture/features, compiler and minimal vectors. Include adversarial invalid inputs, boundary lengths and equivalent scalar/reference results. If proposing optimization, supply comparable raw samples and environment, including regressions; shared-runner timing is smoke evidence, not a portable speed claim. Keep benchmark output separate from published crate content and maintain feature contracts.


## Contribution workflow

Use the account-level shared issue and PR templates and submit one focused branch from the default branch. Search existing discussions, state the problem and reproduction, list actual checks and unverified behavior, and keep unrelated changes out of the review. Security-sensitive information belongs in private vulnerability reporting if enabled, or a private maintainer contact; omit credentials and private content.

Contributions must be yours to submit and compatible with the existing [MIT license](LICENSE). Preserve all applicable notices. Human and AI-assisted contributions follow the same evidence and review standard.
