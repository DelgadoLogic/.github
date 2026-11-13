# Contributing to DelgadoLogic

Thank you for your interest in contributing to **DelgadoLogic** repositories.

## Pull Request & Commit Standards

1. **Signed Commits**: All commits must be cryptographically signed (SSH or GPG signing enabled).
2. **Fork & Branch Workflow**: Fork the target repository, create a feature branch from `main`, and open a Pull Request against `main`.
3. **Zero Secrets**: Never commit API keys, service account JSON files, signing keys, `.env` files, or personal PII.
4. **Canonical Specifications**: Ensure product copy, edition tiers, OS targets (`win-x64` Windows 10/11), and telemetry disclosures (`OmniPulse` pseudonymous `installId`) stay consistent with `Docs/FACTS.md`.

## Verification Before Opening a PR

- **LogicFlow / OmniHub (.NET 8)**:
  ```powershell
  dotnet build -c Release
  dotnet test -c Release --no-build
  ```
- **Aeon Browser (C++ / Rust)**:
  ```powershell
  cargo test --manifest-path router/Cargo.toml
  cargo test --manifest-path hive/aeon_hive_core/Cargo.toml
  ```

## Questions

Start a thread in [DelgadoLogic Discussions](https://github.com/orgs/DelgadoLogic/discussions) or contact `support@delgadologic.tech`.