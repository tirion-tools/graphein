# Verifying a Graphein release

Every Graphein release on GitHub Releases ships with four supply-chain artifacts next to the binaries. You can verify any combination of them before installing. Partial verification is meaningful; full verification is end to end.

`tirion-tools/graphein` is the public release repository and `tirion-tools/graphein-source` is the repository whose `release.yml` built it.

Graphein is distributed as native packages (ARCHITECTURE §16). A Linux release carries one package per target (`packaging/targets.tsv`): `graphein_X.Y.Z+ubuntu26.04_amd64.deb`, `+ubuntu24.04`, `+debian13`; `graphein-X.Y.Z-1.fc45.x86_64.rpm` and `.fc44` with their `graphein-selinux-X.Y.Z-1.fc<N>.noarch.rpm`; and `graphein-X.Y.Z-1-x86_64.pkg.tar.zst` for Arch. It also carries the installed tree as a tarball (`graphein-X.Y.Z-linux-x86_64.tar.gz`), the shipped-components SBOM (`graphein-X.Y.Z.cdx.json`), and the corresponding source of the LGPL code in `libcef.so` (`chromium-src-*.tar.xz`, `ffmpeg-*.tar.xz`, `cef-*.tar.gz`, `cef-<CEF version>.SHA256SUMS`). Every one of these files is signed with keyless cosign, attested with SLSA Build Level 3 provenance, and listed in `graphein-linux.intoto.jsonl`; set `FILE` below to any of them. The `.rpm` files on GitHub are unsigned. The dnf repository serves the same rpms with our repository signature added. That signature changes the file, so check a repository rpm against this attestation after removing the signature: `cp graphein.rpm u.rpm && rpmsign --delsign u.rpm && sha256sum u.rpm`.

Windows releases attach `graphein-windows-x64.msi`, `graphein-windows-x64.msix`, and `graphein-windows-x64-demo.zip` alongside `SHA256SUMS.windows.txt`.

---

## TL;DR: full verification on Linux

```bash
VERSION=0.3.0-beta.1
BASE="https://github.com/tirion-tools/graphein/releases/download/v${VERSION}"
FILE="graphein-${VERSION}-linux-x86_64.tar.gz"   # or any package, e.g. "graphein_${VERSION//-/\~}+ubuntu26.04_amd64.deb"

curl -LO "${BASE}/${FILE}"
curl -LO "${BASE}/${FILE}.sig"
curl -LO "${BASE}/${FILE}.pem"
curl -LO "${BASE}/graphein-linux.intoto.jsonl"

# The cosign signature must come from the release workflow of the source repository, on a tag.
cosign verify-blob \
  --certificate              "${FILE}.pem" \
  --signature                "${FILE}.sig" \
  --certificate-identity-regexp '^https://github\.com/tirion-tools/graphein-source/\.github/workflows/release\.yml@refs/tags/v' \
  --certificate-oidc-issuer  'https://token.actions.githubusercontent.com' \
  "${FILE}"

# SLSA Build L3 provenance: built by that workflow, from that tag, on a GitHub-hosted runner.
slsa-verifier verify-artifact \
  --provenance-path  graphein-linux.intoto.jsonl \
  --source-uri       github.com/tirion-tools/graphein-source \
  --source-tag       "v${VERSION}" \
  "${FILE}"

# Inside the tarball, SHA256SUMS lists every installed file (usr/..., etc/...).
tar -xzf "${FILE}" && (cd "graphein-${VERSION}-linux-x86_64" && sha256sum -c SHA256SUMS)
```

If both verifications print `Verified OK`, the file was built by Graphein's release workflow on a specific tag commit, on a GitHub-hosted runner, and has not been modified since.

---

## What each artifact proves

| File | What it proves | Tool |
|---|---|---|
| `*.deb`, `*.rpm`, `*.pkg.tar.zst`, `*.tar.gz` | The binaries: a package per target, and the installed tree as a tarball. | n/a |
| `chromium-src-*`, `ffmpeg-*`, `cef-*.tar.gz`, `cef-*.SHA256SUMS` | The corresponding source of libcef.so's LGPL code (LGPL-2.1 §6(d)). | `sha256sum -c` |
| `*.sig` + `*.pem` | Signed by an identity matching `tirion-tools/graphein-source/.github/workflows/release.yml@refs/tags/v*`. | [cosign](https://github.com/sigstore/cosign) |
| `*.intoto.jsonl` | SLSA Build Level 3 provenance: built by the named workflow, on a named commit, on a GitHub-hosted runner. | [slsa-verifier](https://github.com/slsa-framework/slsa-verifier) |
| `<artifact>.cdx.json` | CycloneDX SBOM of the artifact, by syft. | [syft](https://github.com/anchore/syft), `jq` |
| `graphein-X.Y.Z.cdx.json` | CycloneDX SBOM of the shipped third-party components from the lock files and pins (`packaging/sbom.py`); the package's licence notices (`/usr/share/doc/graphein/`) are generated from it. | `jq` |

The cosign signature alone says "Graphein's CI signed this". The provenance adds "on this commit, from this workflow". Use both; the SBOM is for license and vulnerability review.

## Reproducing the build

The release build is reproducible from the tag: the toolchain is the digest-pinned build container, `SOURCE_DATE_EPOCH` is recorded in the provenance, C/C++ use `-ffile-prefix-map` and `--build-id=none`, Rust uses `--remap-path-prefix`, .NET uses `Deterministic` and `ContinuousIntegrationBuild`, every file's mtime is `SOURCE_DATE_EPOCH`, the tarball is written with sorted names, fixed owners and `gzip -n`, and the `.deb` by `dpkg-deb --root-owner-group` with one xz thread:

```bash
git checkout "v${VERSION}"
export SOURCE_DATE_EPOCH=<from the provenance>
tools/release/distro-packages.sh sysroots
tools/container/run.sh tools/ci/release-build.sh "${VERSION}"
tools/release/distro-packages.sh build "${VERSION}" dist build/release/targets dist
sha256sum dist/*.tar.gz dist/*.deb dist/*.rpm dist/*.pkg.tar.zst
```

[INFERENCE] Bit-for-bit equality across machines has not been measured yet; the inputs above are the ones that are known to vary.

## Installing the verification tools

```bash
curl -LO https://github.com/sigstore/cosign/releases/latest/download/cosign-linux-amd64
sudo install cosign-linux-amd64 /usr/local/bin/cosign
curl -LO https://github.com/slsa-framework/slsa-verifier/releases/latest/download/slsa-verifier-linux-amd64
sudo install slsa-verifier-linux-amd64 /usr/local/bin/slsa-verifier
```

## If verification fails

1. **The file is not what Graphein published.** Do not install it; download again from the official Releases page over HTTPS.
2. **Mismatched sidecar files** (an older signature against a newer binary, or the reverse). Download the matching files.
3. **A forked workflow.** The certificate identity must match `tirion-tools/graphein-source/.github/workflows/release.yml`.
4. **A network that intercepts Sigstore.** Some routers' content filters intercept HTTPS to `rekor.sigstore.dev`; slsa-verifier then reports a TLS error against Rekor, not a signature failure. Allow `*.sigstore.dev` or verify from another network.

If none of these apply, open an issue with the verification output and the SHA-256 of the downloaded file. The Rekor transparency log ([rekor.sigstore.dev](https://rekor.sigstore.dev)) is the authoritative record.
