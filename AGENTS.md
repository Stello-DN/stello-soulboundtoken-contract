# stello-soulboundtoken-contract

Non-transferable Proof-of-Experience credentials for eligible bookings.

- Read [architecture](docs/ARCHITECTURE.md) and [development](docs/DEVELOPMENT.md) before editing.
- Preserve immutable credential semantics. Test ineligible and duplicate issuance and prohibited transfers. Week 1 requires no contract changes. Never create release tags during documentation checks.
- Keep changes on a topic branch. Do not commit secrets or generated dependencies.
- Run applicable checks and report skipped checks with the reason. Update examples and docs when interfaces change.
