# DelgadoLogic

**Delgado Creative Enterprises LLC d/b/a DelgadoLogic** — Privacy-first Windows software, sovereign browsing, and local AI infrastructure.

---

## Products

| Product | Current Release | Target Platform | Description |
| :--- | :--- | :--- | :--- |
| [**LogicFlow**](https://github.com/DelgadoLogic/logicflow-core) | `v1.0.0` | Windows 10 (1607+) / Windows 11 (`win-x64`) | .NET 8 system optimization, HyperStore deduplication & `.lfc` archiving (`FastCDC` + `BLAKE3` + `Zstd`), Sentinel 16-rule Defender ASR hardening, Lazarus MFT/sector recovery, Registry Surgeon, and `lf.exe` CLI (10 groups, 58 subcommands). |
| [**Aeon Browser**](https://github.com/DelgadoLogic/aeon-engine) | `v0.22.0` *(Developer Preview)* | Windows 10 / 11 (`win-x64`) | Sovereign Win32/DWM Obsidian browser with Rust QUIC/DoH router, Camoufox anti-fingerprinting, AeonHive P2P mesh, and local Gemma 4 AI (`window.ai` / WebMCP). |
| [**OmniHub**](https://github.com/DelgadoLogic/omnihub) | `v1.0.0` | Windows 10 / 11 (`win-x64`) | Unified .NET 8 desktop companion: Ed25519 + SHA-256 app updater, Zstd `.lfc` cloud folder snapshots, Named Pipe cross-app IPC handoff, and hard-linked GGUF AI model vault. |

---

## Shared Security & Privacy Architecture

- **Dual-Algorithm Cryptographic Licensing (`OmniLicense`)**: Offline **Ed25519** + **RSA-2048** signature validation bound to a 4-component WMI `HWID` (never linked to telemetry `installId`), with fail-closed validation and a **60-day no-questions-asked money-back guarantee** on all paid purchases.
- **Ed25519 Signed Software Updates**: Every update manifest is verified against pinned Ed25519 keys and SHA-256 binary digests before staging or execution.
- **Transparent Telemetry Policy (`OmniPulse`)**:
  - **LogicFlow Free & Pro/Team (default) & OmniHub**: Telemetry disabled by default (`ConsentLevel.None`).
  - **LogicFlow Community (`$0`)**: Mandatory **pseudonymous** `Standard` diagnostic telemetry keyed to a rotatable 128-bit random `installId` (never derived from hardware serials; zero IP persistence on disk; dual-layer PII scrubbing; 90-day raw retention; self-service erasure via `POST /v1/telemetry/delete`).
  - **Aeon Browser**: Zero Google background pings or ad tracking; opt-in zero-IP crash diagnostics (`ConsentLevel.None` by default).

---

## Support & Legal

- **Website**: [delgadologic.tech](https://delgadologic.tech)
- **Aeon Browser**: [browseaeon.com](https://browseaeon.com)
- **Support**: `support@delgadologic.tech` (Monday–Friday, 9:00 AM – 5:00 PM EST)
- **Security Disclosures**: `security@delgadologic.tech` (see [SECURITY.md](../SECURITY.md))
- **Minimum User Age**: 16+

---

*© 2026 Delgado Creative Enterprises LLC d/b/a DelgadoLogic · All Rights Reserved*