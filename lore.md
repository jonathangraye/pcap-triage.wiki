# Lore

The repository currently has one recorded phase: its initial import on
**2026-11-14**. There is not enough Git history to divide it into multiple eras,
describe migrations, or infer why older implementations were replaced.

## Initial import, November 2026

Commit `26d6045`, dated **2026-11-14**, introduced the CLI, diagnostic rules,
report formats, synthetic test infrastructure, benchmarks, and contributor
guidelines together. Its subject is “Add local packet capture triage CLI.”

The imported design separates tshark metadata extraction in
`src/pcap_triage/decoder.py` from conservative interpretation in
`src/pcap_triage/analysis.py`. `src/pcap_triage/models.py` and
`src/pcap_triage/render.py` establish a shared report rather than separate
diagnoses for each format. These are visible implementation choices, not
reconstructed explanations for an undocumented migration.

The first package version is `0.1.0`, recorded in `pyproject.toml` and
`src/pcap_triage/__init__.py`. `AGENTS.md` notes that no message convention
predated initialization.

## Longest-standing features

All current features arrived in the same **2026-11-14** commit, so none has
survived more recorded refactors than another.

| Feature group | Introduced | Recorded later changes | Source |
| --- | --- | ---: | --- |
| TCP, DNS, TLS, DHCP/APIPA and capture checks | 2026-11-14 | 0 | `src/pcap_triage/analysis.py` |
| Timed, local tshark decoding | 2026-11-14 | 0 | `src/pcap_triage/decoder.py` |
| Terminal, JSON and Markdown reports | 2026-11-14 | 0 | `src/pcap_triage/render.py` |
| Synthetic captures and protocol fixtures | 2026-11-14 | 0 | `tests/captures.py` |
| Near-limit capture benchmark | 2026-11-14 | 0 | `tests/benchmark.py` |

## Validation milestone, November 2026

`BENCHMARKS.md` records measurements from **2026-11-14**: approximately 99.5 MB
of synthetic UDP traffic in each capture format, with all expected frames
analyzed. The recorded decode/analysis times are 1.931 seconds for pcap and
2.039 seconds for pcapng. They describe that workload and environment, not a
general performance guarantee.

The test design imported on **2026-11-14** includes fake-decoder lifecycle
checks in `tests/test_decoder_cli.py`, rule and capture-boundary tests in
`tests/test_analysis.py`, and real tshark coverage for both formats in
`tests/test_integration.py`.

## Deprecations and rewrites

No deprecated feature, removed subsystem, major rewrite, or release tag is
evident in the one-commit history available on **2026-11-14**. A large initial
import is not itself evidence of a rewrite. Future entries should cite dated
commits or tags rather than invent stages before the repository existed.

## Growth trajectory

As of **2026-11-14**, the recorded trajectory is a single 20-file import:
one seven-file runtime package, eight test/helper files, and five root
documentation/configuration files. There are no recorded package additions or
post-import growth periods yet.

See [By the numbers](by-the-numbers) for the counting method and
[Architecture](overview--architecture) for the current design.
