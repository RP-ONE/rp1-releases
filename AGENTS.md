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

## Testing rules

- Never write unit tests after writing the code.
- Prefer end-to-end (E2E) tests as the main way to test. Use them to check that complex features work.
- Make E2E tests produce an artifact that can be checked and reproduced.
- If you need to test a system in isolation, first list all the ways it could fail. Then write the code.
- For complex features, use realistic E2E scenarios with medium or high complexity. Don't test only the simplest successful case.
- Avoid tautological tests that only confirm what the code already says.
- Avoid tests that only detect whether code changed.
- For bug fixes, add a regression test only when existing behavior tests leave a real gap.
- Clean up old junk tests: when you touch a test suite, delete tautological, change-detector, duplicate, and obsolete tests instead of maintaining them.
