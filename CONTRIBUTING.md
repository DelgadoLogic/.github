# Contributing to DelgadoLogic

Thank you for your interest in contributing to **DelgadoLogic** public manifests, WinGet package definitions, MCP schemas, and documentation in [`DelgadoLogic/delgadologic-suite`](https://github.com/DelgadoLogic/delgadologic-suite).

> **Eligibility:** Contributors and users must be at least **18 years of age** (or the legal age of majority in their jurisdiction, whichever is higher). Governed by the laws of the District of Columbia.

## Pull Request & Commit Standards

1. **Signed Commits**: All commits must be cryptographically signed (SSH or GPG signing enabled).
2. **Fork & Branch Workflow**: Fork [`DelgadoLogic/delgadologic-suite`](https://github.com/DelgadoLogic/delgadologic-suite), create a feature branch from `main`, and open a Pull Request against `main`.
3. **Zero Secrets**: Never commit API keys, service account JSON files, private signing keys, `.env` files, or personal PII.
4. **Canonical Specifications**: Ensure product copy, edition tiers, OS targets (`win-x64` & `win-arm64` Windows 10 1607+ / Windows 11), exact ASCII address (`6218 Georgia Avenue NW, Ste 1 - 698, Washington, DC 20011-5125`), `18+` eligibility, and default-off telemetry disclosures (`ConsentLevel.None`) remain consistent with [docs.delgadologic.tech](https://docs.delgadologic.tech).

## Verification Before Opening a PR

- **WinGet Manifests (`1.12.0`)**:
  ```powershell
  winget validate --manifest winget/manifests/d/DelgadoLogic/OmniHub/1.1.0 --disable-interactivity
  winget validate --manifest winget/manifests/d/DelgadoLogic/LogicFlow/1.1.0 --disable-interactivity
  winget validate --manifest winget/manifests/d/DelgadoLogic/AeonBrowser/0.25.0 --disable-interactivity
  ```
- **Internal Engineering Suites (.NET 10.0 LTS / C++20 / Rust `x64` + `aarch64`)**:
  ```powershell
  dotnet test -c Release
  cargo test --manifest-path router/Cargo.toml --release
  ```

## Questions

Open an issue on [`DelgadoLogic/delgadologic-suite`](https://github.com/DelgadoLogic/delgadologic-suite/issues), start a thread in [DelgadoLogic Discussions](https://github.com/orgs/DelgadoLogic/discussions), or email `support@delgadologic.tech`.
