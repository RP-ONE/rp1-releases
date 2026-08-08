# RP1 releases

This public repository distributes official RP1 command-line binaries and
checksums. The RP1 chain source is maintained separately in a private
repository and is not published here.

## Release status

No validator binary is currently published. RP1 is completing the required
third-party license, relinking/source-offer, notices, warranty, and export
review before enabling public distribution.

When that review is complete, the intended supported validator build is:

- `rp1d_linux_amd64.tar.gz` — statically linked Linux x86-64 daemon
- `SHA256SUMS` — SHA-256 checksum for every binary/archive artifact
- `SHA256SUMS.bundle` — keyless Sigstore signature and transparency-log proof
- `PROVENANCE.json` — source tag, private source commit, toolchain, and artifact
  digest

Approved builds will appear on the [releases page][releases]. Pin the exact
version named by the RP1 network operator instead of following `latest`
automatically. Do not use an unofficial binary while this page reports that no
release is available.

## Install and verify

After RP1 publishes an approved release, replace `<version>` with the version
selected for the target network.
The verification requires Bash, `curl`, `cosign`, `jq`, `sha256sum`, and GNU
`tar` on a Linux x86-64 host.

```bash
(
  set -euo pipefail

  version='<version>'
  [[ "$version" =~ ^[0-9]+\.[0-9]+\.[0-9]+$ ]]
  release_url="https://github.com/RP-ONE/rp1-releases/releases/download/$version"
  work_dir="$(mktemp -d)"
  trap 'rm -rf "$work_dir"' EXIT
  cd "$work_dir"

  curl -fLO "$release_url/rp1d_linux_amd64.tar.gz"
  curl -fLO "$release_url/PROVENANCE.json"
  curl -fLO "$release_url/SHA256SUMS"
  curl -fLO "$release_url/SHA256SUMS.bundle"

  workflow_identity="https://github.com/RP-ONE/rp1-chain/"
  workflow_identity+=".github/workflows/public-binary-release.yml@refs/heads/main"
  cosign verify-blob \
    --bundle SHA256SUMS.bundle \
    --certificate-identity "$workflow_identity" \
    --certificate-oidc-issuer https://token.actions.githubusercontent.com \
    SHA256SUMS

  awk '
    NF == 2 && ($2 == "PROVENANCE.json" ||
      $2 == "rp1d_linux_amd64.tar.gz") { print }
  ' SHA256SUMS > rp1d.SHA256
  checksum_lines="$(wc -l < rp1d.SHA256)"
  unique_artifacts="$(awk '{ print $2 }' rp1d.SHA256 | sort -u | wc -l)"
  test "$checksum_lines" -eq 2
  test "$unique_artifacts" -eq 2
  sha256sum --check rp1d.SHA256

  archive_sha256="$(sha256sum rp1d_linux_amd64.tar.gz | awk '{ print $1 }')"
  jq -e \
    --arg version "$version" \
    --arg archive_sha256 "$archive_sha256" \
    '.schema_version == 1 and
      .source.tag == $version and
      (.source.commit | test("^[0-9a-f]{40}$")) and
      .artifact.name == "rp1d_linux_amd64.tar.gz" and
      .artifact.os == "linux" and
      .artifact.architecture == "amd64" and
      .artifact.sha256 == $archive_sha256' \
  PROVENANCE.json > /dev/null

  archive_members="$(tar -tzf rp1d_linux_amd64.tar.gz)"
  test "$archive_members" = "rp1d"
  install_dir="$work_dir/extracted"
  mkdir "$install_dir"
  tar -xOzf rp1d_linux_amd64.tar.gz rp1d > "$install_dir/rp1d"
  chmod 0755 "$install_dir/rp1d"
  test -f "$install_dir/rp1d" && test ! -L "$install_dir/rp1d"
  embedded_version="$("$install_dir/rp1d" version)"
  test "$embedded_version" = "$version"
  sudo install -m 0755 "$install_dir/rp1d" /usr/local/bin/rp1d
  rp1d version --long
)
```

Only install an artifact whose checksum passes and whose version matches the
network operator's published version. Never use production keys on a testnet.

## Source and provenance

Release binaries are built from a version tag in the private `RP-ONE/rp1-chain`
repository. The private build workflow:

1. checks out the tagged source on an RP1-managed self-hosted runner;
2. produces a statically linked `linux/amd64` binary;
3. verifies the binary architecture and embedded version;
4. records the exact source commit and build metadata in `PROVENANCE.json`;
5. signs `SHA256SUMS` using the workflow's GitHub OIDC identity and Sigstore's
   public transparency log; and
6. uploads only the binary archive, checksum, signature bundle, provenance,
   and public notices to this repository.

GitHub's automatically generated source archives for releases in this
repository contain only this public distribution repository, not the private
chain source.

Validator onboarding and testnet connection instructions are published at
[docs.rp.one][docs].

## Security

See [SECURITY.md](SECURITY.md) before reporting a vulnerability. Do not place
validator keys, mnemonics, credentials, or private infrastructure details in a
public issue.

[docs]: https://docs.rp.one
[releases]: https://github.com/RP-ONE/rp1-releases/releases
