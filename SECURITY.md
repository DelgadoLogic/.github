# Security Policy

DelgadoLogic (`Delgado Creative Enterprises LLC d/b/a DelgadoLogic`, `6218 Georgia Avenue NW, Ste 1 - 698, Washington, DC 20011-5125, USA` · Governing Law: District of Columbia) takes the security of **OmniHub**, **LogicFlow**, **Aeon Browser**, `@delgadologic/aeon-mcp`, and our cloud services seriously. We welcome responsible vulnerability disclosures from security researchers and users (18+).

## Supported Versions

| Product | Supported Versions | Architectures & OS | Security Updates |
| :--- | :--- | :--- | :--- |
| **OmniHub** | `v1.2.x` (`v1.1.x` & `v1.0.x` supported) | `win-x64` & `win-arm64` · Windows 10 (1607+) / Windows 11 | Active |
| **LogicFlow** | `v1.2.x` (`v1.1.x` & `v1.0.x` supported) | `win-x64` & `win-arm64` · Windows 10 (1607+) / Windows 11 | Active |
| **Aeon Browser & `aeon-mcp`** | `v0.26.x` Developer Preview | `win-x64` & `win-arm64` · Windows 10 (1607+) / Windows 11 | Active |

### Zero-Upload Cryptographic Release Verification
Before executing any downloaded binary, users and auditors can independently verify its streaming SHA-256 digest and RFC 8032 Ed25519 manifest signature (`sQs7iceNCUlZJ//6MFSRgOBZhruwZ9FkeGjumO2qDXw=`) completely in browser RAM (`0` network upload) at [`https://audit.delgadologic.tech`](https://audit.delgadologic.tech).

## Reporting a Vulnerability

**Do not open public GitHub issues for suspected security vulnerabilities.**

Please report security issues privately using one of the following channels:

1. **GitHub Private Vulnerability Reporting**: Use the **Security → Advisories → Report a vulnerability** button on [`DelgadoLogic/delgadologic-suite`](https://github.com/DelgadoLogic/delgadologic-suite/security/advisories/new).
2. **Email**: Send details to **`security@delgadologic.tech`** (with `[SECURITY]` in the subject line). See [`https://delgadologic.tech/.well-known/security.txt`](https://delgadologic.tech/.well-known/security.txt) and [`https://delgadologic.tech/security`](https://delgadologic.tech/security).

### What to Include

- Affected product, component, architecture (`x64`/`arm64`), and version or installer SHA-256
- Reproduction steps, proof-of-concept, or crash dump (scrubbed of personal credentials)
- Impact assessment (e.g., privilege escalation, RCE, signature bypass, named-pipe ACL/shell verb bypass, dry-run/archive reparse escape, or WebMCP `prompt-guard` / `url-guard` / Split-View isolation escape)

### Response SLA & Safe Harbor

- **Acknowledgment**: Within **48 business hours** (Monday–Friday, 9:00 AM – 5:00 PM EST)
- **Triage & Remediation Plan**: Target **5–7 business days** for confirmed issues
- **Coordinated Disclosure & Safe Harbor**: Good-faith security testing conducted within our [Security & Safe Harbor Policy](https://delgadologic.tech/security) is authorized; we coordinate remediation prior to public advisory publication.