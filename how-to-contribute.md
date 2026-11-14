# Contributing

Start with `AGENTS.md` and keep changes focused on observable capture evidence.
The checklist below is local contributor guidance, not an automated merge policy.

## Pick up work

- Identify the affected stage using [Architecture](overview--architecture).
- Read the relevant [feature page](features) before changing a rule.
- Agree on the intended behavior and a synthetic reproducer. Never commit customer
  captures, reports, payloads, or credentials.
- Follow [Development workflow](how-to-contribute--development-workflow) and
  [Patterns and conventions](how-to-contribute--patterns-and-conventions).

## Definition of done

- Keep runtime Python dependencies standard-library-only and preserve local-only
  processing, disabled name resolution, timeouts, and bounded state.
- Preserve deterministic report ordering and the versioned contract in
  `src/pcap_triage/models.py`.
- Add healthy, failure, and capture-boundary tests as appropriate. Check evidence,
  confidence, alternative explanations, and affected safety protections.
- Follow [Testing](how-to-contribute--testing); record commands, results, and real-tshark skips.
  No coverage-percentage threshold is configured.
- Update documentation for changed thresholds, formats, exit codes, or limitations.
- Review the diff for generated files and sensitive data.

## Prepare a pull request

Explain the behavior change, link relevant issues, and include validation and
skipped checks. `AGENTS.md` recommends concise imperative commit subjects such
as `Add DHCP retry checks`. No checked-in CI/CD or release workflow exists;
do not imply that remote checks ran.
