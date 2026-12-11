# Graphein

A native, keyboard-first desktop email client for Linux and Windows with built-in phishing protection. Free, local-first, no telemetry, and no Tirion servers.

By **Tirion** · [tirion.tools/graphein](https://tirion.tools/graphein)

> **Official distribution notice:** Graphein is distributed only from [tirion.tools](https://tirion.tools) and [github.com/tirion-tools](https://github.com/tirion-tools). Any other download is not ours.

## Downloads

Download installers and packages from [Releases](https://github.com/tirion-tools/graphein/releases) or [tirion.tools/download](https://tirion.tools/download):

- **Linux:** `.deb` (Ubuntu 26.04, Ubuntu 24.04, Debian 13), `.rpm` + SELinux policy (Fedora 45, 44), `.pkg.tar.zst` (Arch), and `.tar.gz` tarball.
- **Windows 10 / 11:** `.msi` per-machine installer, `.msix` package, and portable `.zip`.
- **macOS:** planned.

Every Linux release artifact is signed with keyless Sigstore cosign, carries SLSA Build Level 3 provenance, and ships with a CycloneDX SBOM. See [docs/RELEASE-VERIFY.md](docs/RELEASE-VERIFY.md) for copy-paste verification commands.

## What Graphein does

- **Local phishing and scam checks:** DKIM/ARC/DMARC verification, look-alike address and Unicode confusable detection against your contacts, local scam-site blocklists, link destination confirmation, and plain-English explanations.
- **Family safety:** Dedicated social-engineering scam checks, pause-and-call prompts with saved safe phone numbers, Family/Payee contact tags, and an opt-in Simple Mode.
- **Process isolation:** Every untrusted parser (HTML sanitizer, image/QR previewer, PDF/document scanner, crypto, full-text search, and mail engine) runs in its own OS sandbox (Linux Landlock + seccomp + user namespaces; Windows Less-Privileged AppContainers + WFP).
- **Mail, calendar, and contacts:** Works with Gmail, Outlook/Microsoft 365, Fastmail, and standard IMAP, SMTP, JMAP, and CalDAV servers.

## Open-source libraries & public test suite

The desktop binary is freeware closed-source software; all nine supporting libraries are open source under the MIT License, and the complete test catalog and conformance fixtures are public:

- [tirion-tools/graphein-tests](https://github.com/tirion-tools/graphein-tests) — public test catalog and conformance fixtures verified 1-to-1 against Graphein's CI
- [libmailsanitize](https://github.com/tirion-tools/libmailsanitize) — email HTML sanitizer
- [libmailauth](https://github.com/tirion-tools/libmailauth) — DKIM, ARC, and DMARC authentication
- [libmaillookalike](https://github.com/tirion-tools/libmaillookalike) — confusable and look-alike domain/sender detection
- [libmailautodetect](https://github.com/tirion-tools/libmailautodetect) — email provider autodiscovery
- [libmailsearch](https://github.com/tirion-tools/libmailsearch) — mail-aware full-text search
- [libconfine](https://github.com/tirion-tools/libconfine) — Linux process confinement kit
- [libpgpsplit](https://github.com/tirion-tools/libpgpsplit) — privilege-separated OpenPGP
- [libimgui-accesskit](https://github.com/tirion-tools/libimgui-accesskit) — screen-reader accessibility bridge for ImGui
- [libmailtestenv](https://github.com/tirion-tools/libmailtestenv) — hostile test mail environment

## Security & support

- Report bugs or issues in [GitHub Issues](https://github.com/tirion-tools/graphein/issues).
- Report security vulnerabilities privately — see [SECURITY.md](SECURITY.md).
- Terms and privacy: [tirion.tools/terms](https://tirion.tools/terms) · [tirion.tools/privacy](https://tirion.tools/privacy).
