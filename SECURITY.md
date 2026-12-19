# PairWarp Security Policy

Use an official build and verify its checksum against the matching release. Read its release notes for platform-specific limits. The Windows 2.3.3 portable release uses an Ed25519 signing key with public key `95b86385191f2a643ac87873f1d1490a7b83a3b46cb79a511ed3ca465838794a`. Verify release-manifest.json.sig (hex) against the original manifest bytes, then check the ZIP digest. The Windows preview uses a separate key and feed. A valid feed signature verifies the release through PairWarp’s update key. It does not establish Windows Authenticode publisher identity.

## Security Guarantees

PairWarp is designed so the controlled computer (乙方) always remains in full authority over remote sessions:

1. **Zero-Server Video Storage**: Screen video streams directly peer-to-peer via end-to-end encrypted WebRTC. PairWarp servers never record, inspect, or store screen frames.
2. **Real-Time Control Visibility & Hard Fuse**: Active sessions surface a real-time Host Control Banner showing controller identity and mode with one-click **Pause** and **Disconnect** controls, backed by the global **`Ctrl + Alt + Esc`** emergency kill switch.
3. **Human-Only Resume**: Once paused locally on the host, remote AI or web clients cannot resume control.
4. **Privacy Shield & Execution Boundary Protection**: Banking, payment, chat, password manager, and login windows are automatically masked before frames or screenshots leave the machine and blocked across all tool boundaries (including batch and script calls). Direct shell/terminal launches are blocked while the privacy shield is active.
5. **Cryptographic Device Identity & Explicit-Consent Trusted Devices**: Default sessions require single-use 6-digit codes. Unattended reconnect is disabled by default and requires explicit opt-in consent on the controlled host, verified by cryptographic challenge-response authentication. Revoking trust from either side immediately terminates active sessions.
6. **Verified Releases & Signed Updates**: Every public release publishes `SHA256SUMS.txt` checksums; remote auto-updates enforce official host allowlists, SHA-256 verification, and fail-closed signature checks.

## Reporting a Vulnerability

If you discover a security vulnerability, please report it privately to **security@pairwarp.com** (or **support@pairwarp.com**) with reproduction details. Please do not open public GitHub issues for undisclosed security vulnerabilities.
