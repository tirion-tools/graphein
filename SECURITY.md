# Security Policy

## Reporting a vulnerability

Please report security vulnerabilities privately rather than opening a public issue:

- **GitHub Private Vulnerability Reporting (preferred):** [Submit a private advisory](https://github.com/tirion-tools/graphein/security/advisories/new)
- **Email:** `graphein@tirion.tools`
- **Security policy & verification details:** [tirion.tools/security](https://tirion.tools/security)

## Scope

In scope:
- The Graphein desktop client, process sandboxes (Linux Landlock/seccomp/namespaces and Windows LPAC/WFP), and IPC boundaries
- The phishing, scam, and sender-authentication engine (bypasses and false negatives)
- Search/index isolation, attachment handling, and HTML/PDF rendering
- Release signing, provenance, and update verification

Out of scope:
- Other people's mailboxes or third-party mail providers
- Social engineering or denial-of-service attacks against shared infrastructure

## Safe harbour

We welcome good-faith security research within scope. If you test only against your own accounts and local instances, avoid accessing or exfiltrating third-party data, and report findings privately first, Tirion will not pursue legal action for your research.

We aim to acknowledge reports promptly, coordinate a 90-day disclosure window (or shorter once a fix ships), and publish advisories and credits when fixes are released.
