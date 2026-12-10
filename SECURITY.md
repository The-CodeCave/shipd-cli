# Security

Please do not report suspected vulnerabilities in a public issue. Email security@thecodecave.de and include the affected CLI version, platform, reproduction steps, and impact.

Release installers verify SHA-256 checksums. From v0.1.1 onward, macOS binaries also carry Developer ID signatures and pass Apple notarization; v0.1.0 is unsigned. Standalone executables cannot carry stapled tickets, so Gatekeeper may require an online ticket lookup. From v0.1.46 CodeReleases signs every release file and its `SHA256SUMS` with The CodeCave's key (`https://releases.thecodecave.de/dl/the-codecave-gmbh/keys/current.pub`); `crel verify <file>` checks that signature, which a checksum from the same download source cannot provide. Windows builds do not yet carry Authenticode signatures.
