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
- `LICENSE.txt` — approved RP1 binary licence terms
- `THIRD_PARTY_NOTICES.txt` — notices for the exact distributed dependency set

Approved builds will appear on the [releases page][releases]. Pin the exact
version named by the RP1 network operator instead of following `latest`
automatically. Do not use an unofficial binary while this page reports that no
release is available.

Repository safeguards are active before the first binary is published:

- GitHub immutable releases lock published assets and their associated tag.
- A no-bypass tag ruleset blocks both updates and deletions for every release
  tag.
- Publication uses one dedicated, repository-scoped release identity and
  verifies those controls before and after the irreversible publish step.
- A separate no-Contents controls credential reads immutable-release and full
  ruleset state; it cannot upload a release or change repository contents.

## Install and verify

After RP1 publishes an approved release, replace `<version>` with the version
selected for the target network.
The verification requires Bash, `curl`, `cosign`, `jq`, `sha256sum`, and GNU
`tar` on a Linux x86-64 host.

```bash
(
  set -euo pipefail
  export LC_ALL=C

  version='<version>'
  [[ "$version" =~ ^[0-9]+\.[0-9]+\.[0-9]+$ ]]
  release_url="https://github.com/RP-ONE/rp1-releases/releases/download/$version"
  work_dir="$(mktemp -d)"
  trap 'rm -rf "$work_dir"' EXIT
  cd "$work_dir"

  curl -fLO "$release_url/rp1d_linux_amd64.tar.gz"
  curl -fLO "$release_url/LICENSE.txt"
  curl -fLO "$release_url/PROVENANCE.json"
  curl -fLO "$release_url/SHA256SUMS"
  curl -fLO "$release_url/SHA256SUMS.bundle"
  curl -fLO "$release_url/THIRD_PARTY_NOTICES.txt"

  workflow_identity='^https://github.com/RP-ONE/'
  workflow_identity+='(rp1-chain/.github/workflows/public-binary-release.yml'
  workflow_identity+='|rp1-releases/.github/workflows/finalize-validator-release.yml)'
  workflow_identity+='@refs/heads/main$'
  cosign verify-blob \
    --bundle SHA256SUMS.bundle \
    --certificate-identity-regexp "$workflow_identity" \
    --certificate-oidc-issuer https://token.actions.githubusercontent.com \
    SHA256SUMS

  expected_files=$'LICENSE.txt\nPROVENANCE.json\nTHIRD_PARTY_NOTICES.txt\nrp1d_linux_amd64.tar.gz'
  test "$(wc -l < SHA256SUMS)" -eq 4
  awk 'NF != 2 { exit 1 }' SHA256SUMS
  manifest_files="$(awk 'NF == 2 { print $2 }' SHA256SUMS | sort)"
  test "$manifest_files" = "$expected_files"
  sha256sum --strict --check SHA256SUMS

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

1. checks out the tagged source on a one-job JIT ephemeral RP1 runner;
2. produces a statically linked `linux/amd64` binary;
3. verifies the binary architecture and embedded version;
4. records the exact source commit and build metadata in `PROVENANCE.json`;
5. signs `SHA256SUMS` using the workflow's GitHub OIDC identity and Sigstore's
   public transparency log; and
6. binds the archive, provenance, licence, and third-party notices into one
   signed checksum manifest; and
7. uploads only those six public release assets to this repository.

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
