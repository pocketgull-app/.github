# PocketGull Organization Security Policy

## Supported Properties & Repositories

| Property / Repository | Security Posture | Status |
| :--- | :--- | :--- |
| `pocketgull-app/pocketgull` (`pocketgull.app`, `pocketgull.com`, `journal.pocketgull.com`) | Zero-ePHI / HIPAA Safe Harbor · Fail-Closed GCP Vertex AI & Cloud Healthcare BAA Enclave · Nonce/Hash CSP | Active |
| `pocketgull-app/pocketgull-font` (`font.pocketgull.app`) | Zero-VM OpenType 1.9 (`0` `fpgm`/`prep`/`cvt `/`Wasm` tables, `loca[i] % 2 == 0`) · Observatory `125/100` Grade A+ | Active (`v4.1.0`) |
| `pocketgull-app/homebrew-tap` | SHA-256 pinned GitHub Release Cask artifacts | Active (`v4.1.0`) |
| `pocketgull-app/typeface.pocketgull.app` | Origin-pinned HTTPS canonical redirector + CSP SHA-256 hash lock | Active |

## Reporting a Vulnerability

Do **not** open public GitHub issues for suspected security vulnerabilities, PHI/PII boundary risks, or OpenType parser memory-safety defects.

- **Security & Cryptography Reports**: `security@pocketgull.app`
- **Privacy & HIPAA Data Protection Officer**: `dpo@pocketgull.app`
- **Target Triage SLA**: Acknowledgement within `48` hours; coordinated remediation and advisory publication following patch verification.
