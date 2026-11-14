# Features
Active contributors: jonathan

Purpose: Map the supported observations and explain how shared packet facts
become evidence-backed findings.

## Supported capabilities

| Area | What the rules observe |
| --- | --- |
| [TCP](features--tcp) | Unanswered SYN attempts, resets, data retransmissions, zero windows |
| [DNS](features--dns) | Explicit error responses and exact transactions without observed replies |
| [TLS](features--tls) | Visible fatal alerts and ClientHello without visible ServerHello |
| [DHCP and APIPA](features--dhcp) | DHCPv4 discovery without progress and IPv4 link-local addresses |
| [Capture quality](features--capture-quality) | Truncated/malformed packets and visibility limitations |
| [Capture decoding](features--capture-decoding) | Local pcap/pcapng validation and timed tshark extraction |
| [Reporting](features--reporting) | Ranked terminal, JSON, and Markdown output from one report |

## Shared flow

`Packet` in `src/pcap_triage/decoder.py` contains normalized endpoints,
frame/time references, and allowlisted metadata. `Analyzer.consume()` in
`src/pcap_triage/analysis.py` updates bounded `Flow`, `Transaction`, and
`Samples` summaries. `Analyzer.report()` evaluates rules, sorts findings, and
constructs `Report` in `src/pcap_triage/models.py`.

Each finding separates observations from interpretation, includes representative
evidence, and supplies next checks and alternative explanations. Missing-response
rules use captured elapsed time and remain low confidence. Completion describes
analysis coverage, not network health.

## Boundaries and extension points

There are no network probes, runtime Python packages, or network API. HTTP
diagnosis, decryption, encrypted DNS inspection, and DHCPv6 are outside the rule
set. Recognition depends on tshark and the capture observation point.

Change extraction in the decoder, aggregation/rules in the analyzer, and output
in `src/pcap_triage/render.py`. Extend synthetic cases alongside rule changes.
Thresholds are source constants, not CLI flags; see
[Configuration](reference--configuration).

These features share modules rather than independent implementations. Repository
counts belong in [By the numbers](by-the-numbers), not per-feature LOC totals.

## Key source files

| File | Role |
| --- | --- |
| `src/pcap_triage/decoder.py` | Metadata extraction and packet facts |
| `src/pcap_triage/analysis.py` | Shared state, rules, ranking, limitations |
| `src/pcap_triage/models.py` | Evidence, finding, and report contract |
| `tests/test_analysis.py` | Focused rule and boundary tests |
| `tests/test_integration.py` | Real-decoder protocol scenarios |
