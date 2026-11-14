# Development workflow

Use a focused local change, synthetic regression tests, and a reviewable pull
request. These steps apply the guidance in `AGENTS.md`; they do not describe
enforced branch protection or an existing CI pipeline.

## Set up and scope

Follow [Getting started](overview--getting-started) for Python 3.11+ and
tshark installation. From the repository root, create an environment and install
the development extra declared in `pyproject.toml`:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[dev]'
```

Create a descriptive topic branch from the intended base, normally `main`.
Keep unrelated work separate and inspect the current working tree before editing.
Choose the affected [feature](features) and state the behavior you
intend to change, including when it must not trigger.

## Make the smallest coherent change

Keep metadata extraction in `src/pcap_triage/decoder.py`, rules and thresholds in
`src/pcap_triage/analysis.py`, the shared report contract in
`src/pcap_triage/models.py`, and presentation in `src/pcap_triage/render.py`.
CLI argument and file handling belong in `src/pcap_triage/cli.py`.

Follow [Patterns and conventions](how-to-contribute--patterns-and-conventions). Preserve
deterministic ordering, explicit uncertainty, bounded tracking, iterator cleanup,
and input/output safety. Use only synthetic test data; the builders in
`tests/captures.py` set explicit MAC addresses to avoid Scapy ARP lookups.

## Validate locally

Start with the relevant test module, then run the standard checks:

```sh
python -m pytest -q
ruff check .
```

Use [Testing](how-to-contribute--testing) to select real-decoder, boundary, rendering, or filesystem
regressions. Decoder changes need both pcap and pcapng exercised with real tshark.
Disclose integration skips rather than calling a skipped run full validation.
The separate benchmark is useful for scale-sensitive changes, not part of the
default test run.

## Review and hand off

Review the final diff for accidental artifacts and sensitive data before
committing. Use a concise imperative subject as recommended by `AGENTS.md`.
A pull request should explain behavior changes, reference relevant issues,
list actual validation commands and outcomes, and identify skipped checks.
Update `README.md` or the relevant documentation when interfaces or limitations
change. There is no checked-in release or deployment automation to invoke.
