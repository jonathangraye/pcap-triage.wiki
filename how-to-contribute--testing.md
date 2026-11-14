# Testing

Tests separate rule interpretation from decoder behavior, then verify the complete
pipeline using synthetic captures and real tshark. Run commands from the repository
root in the development environment described in [Tooling](how-to-contribute--tooling).

## Select a layer

```sh
python -m pytest -q
python -m pytest -q tests/test_analysis.py
python -m pytest -q tests/test_decoder_cli.py
python -m pytest -q -m integration
```

`tests/test_analysis.py` builds normalized metadata directly through
`tests/test_analysis.py::packet()`, `tests/test_analysis.py::tcp()`,
`tests/test_analysis.py::dns()`, and `tests/test_analysis.py::dhcp()`.
`tests/test_analysis.py::ids()` extracts rule identifiers for assertions.
These tests do not require tshark. They cover count/time boundaries, reverse
traffic and progress suppression, DNS transaction matching, data-bearing
retransmission denominators, TLS visibility, APIPA uncertainty, and capture
quality. They also check evidence frames, low-confidence missing replies,
deterministic output, partial evidence, and monkeypatched resource caps.

For a rule change, add healthy, triggering, and near-boundary cases; verify
confidence and alternative explanations, not just the rule identifier.
Consult the relevant [feature page](features) for exact conditions.

## Decoder and CLI regressions

`tests/test_decoder_cli.py::line()` builds field-ordered metadata;
`tests/test_decoder_cli.py::fake_decoder()` creates an executable Python script
standing in for tshark. `tests/test_decoder_cli.py` tests input magic and size
checks, malformed metadata, missing dependencies, spawn failures, timeout and
partial-report behavior, and per-line bounds. It also checks safe subprocess
arguments/environment, rendering escapes, output permissions, no-clobber,
symlink/hardlink guards, and files appearing during analysis.
Some cases exercise POSIX-specific facilities; the FIFO test explicitly skips
where unavailable. Fake-decoder success does not replace real-decoder validation.

## Real tshark and synthetic files

`tests/test_integration.py` marks all its tests `integration`. Its main matrix
crosses 14 healthy/failure scenarios with pcap and pcapng, checking completion,
packet counts, rules, and valid evidence frames. Additional cases cover empty,
truncated, corrupt, hostile-filename, entry-point/rendering, and payload-exclusion
behavior.

`tests/conftest.py::tshark()` uses normal executable discovery and skips when
discovery raises the input/dependency exception. It does not skip arbitrary
decoder failures or incompatible fields; report all skips explicitly.

`tests/captures.py::scenario()` builds synthetic protocol traffic.
`tests/captures.py::write_capture()` writes either format, while explicit MACs
avoid ARP lookup during serialization. Nothing sends packets.
`tests/benchmark.py` is a separate near-limit UDP workload, not a pytest test or
worst-case protocol test. See [Tooling](how-to-contribute--tooling) for its limits and
[Debugging](how-to-contribute--debugging) for failed or incomplete reports.
