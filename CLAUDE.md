# CLAUDE

Read [AGENTS.md](AGENTS.md) first. This is a public binary distribution
repository, not the RP1 chain source repository.

Keep all changes safe for public disclosure. Releases contain only versioned
RP1 binaries, checksums, signatures, provenance, the approved binary licence,
and third-party notices. Never add source code, secrets, validator keys,
private infrastructure details, or unredacted build logs. Immutable releases
and the no-bypass update/deletion tag ruleset are required safeguards that must
remain enabled and active.
The release writer has Contents-only access. A separate no-Contents controls
credential is used only to read immutable-release and full ruleset state.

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
