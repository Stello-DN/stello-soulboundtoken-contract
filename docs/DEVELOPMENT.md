# stello-soulboundtoken-contract · Development

From the repository root, run `cargo fmt --check`, `make clippy`, `make test` and `make interface`. Review any snapshot changes. Local tests require no Testnet signing key.

.env.example documents an optional public identifier for integration. Tests do not load it. GitHub Actions uses repository variables separately. Review .github/workflows/deploy-testnet.yml before any release.
