# AGENTS

This public repository contains RP1 binary release assets and public operator
documentation only. The RP1 chain source remains in the private
`RP-ONE/rp1-chain` repository.

## Rules

- Never copy chain source, private configuration, credentials, keys, or build
  logs into this repository.
- Release assets are limited to packaged binaries, checksums, signatures,
  provenance, the approved binary licence, and third-party notices.
- Keep immutable releases enabled and keep ruleset `20594140` active with no
  bypass actors and both update and deletion restrictions for every tag.
- `RP1_RELEASES_TOKEN` must remain the sole release-writing identity during a
  publication run and be scoped only to Contents write on this repository.
- Keep `RP1_RELEASES_CONTROLS_TOKEN` separate with no Contents access. GitHub
  requires Administration write to disclose ruleset bypass actors; the release
  workflow uses it only for read-only safeguard checks.
- Feature branch names must not contain `codex`.
- Use an authorized RP-ONE maintainer account for GitHub actions.
- Use `fix:` or `feat:` commit prefixes and open pull requests into `main`.
- Verify every documented URL and checksum command before publishing.
