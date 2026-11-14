# TCP
Active contributors: jonathan

Purpose: Explain per-stream TCP observations, their thresholds, and what the
evidence can and cannot establish.

## Stream aggregation

`Packet` in `src/pcap_triage/decoder.py` supplies tshark's `tcp.stream`,
ports, flags, payload length, and analysis markers. `Analyzer.consume_tcp()` in
`src/pcap_triage/analysis.py` ignores packets without both IP endpoints and keys
each `Flow` by the first stream value. A flow retains first-seen endpoints,
source address/port directions, counters, and bounded `Samples`.

The first SYN without ACK establishes `syn_sender`. Only SYN-without-ACK packets
from that sender increase its attempt count. Any subsequently consumed packet
from a different source address/port sets `peer_after_syn`, regardless of its
flags. A SYN/ACK separately sets `syn_ack`. This is a conservative stream summary,
not a complete TCP state machine.

## Finding rules

`Analyzer.tcp_findings()` evaluates the accumulated state at report time:

| Rule | Condition | Severity / confidence |
| --- | --- | --- |
| `tcp.syn_unanswered` | At least 3 tracked SYN attempts, no peer traffic after the first SYN, and at least 3 captured seconds since that SYN | Warning / low |
| `tcp.reset` | Any reset | Warning if a SYN was seen without a SYN/ACK; otherwise info / high |
| `tcp.retransmissions` | At least 3 marked data retransmissions and a fraction of at least 5% | Warning / medium |
| `tcp.zero_window` | Any tshark zero-window marker | Warning / high |

The wait window uses the capture-wide maximum timestamp, so later unrelated
traffic can satisfy it. Reverse traffic suppresses the unanswered-SYN finding;
it need not demonstrate successful setup. Reset severity is likewise based on
observed SYN/SYN-ACK state, not verified application acceptance.

The retransmission denominator is **all observed data-bearing packets in the
stream**, in both directions, including retransmissions. Only `tcp.len > 0`
packets qualify. Ordinary, fast, or spurious retransmission markers count a
packet once; marked ACK-only packets do not count. Metrics include
`data_packets` and `retransmission_fraction`, rounded to six decimal places.
This fraction is not packet loss: reordering, duplicate SPAN packets, offload,
and missing capture packets can affect tshark's analysis.

A zero-window sender is the constrained receiver. Brief backpressure is not
proof of congestion. A reset can also be intentional cleanup or a stale-connection
response.

## Evidence and modification points

`Evidence` and `Finding` in `src/pcap_triage/models.py` preserve counts and up to
five first-observed frame/time examples per event type, not a full trace.
Use those frames to identify senders and inspect surrounding traffic.
See [Capture quality](features--capture-quality) before interpreting absent replies;
[TLS](features--tls) reuses the same flow state.

Change counters in `consume_tcp()`, decisions in `tcp_findings()`, and centralized
constants in the analyzer, not CLI flags. Extend unit boundaries and synthetic
real-decoder scenarios together; see [Testing](how-to-contribute--testing).

## Key source files

| File | Role |
| --- | --- |
| `src/pcap_triage/analysis.py` | `Flow`, `Samples`, TCP thresholds and decisions |
| `src/pcap_triage/decoder.py` | TCP metadata allowlist and accessors |
| `src/pcap_triage/models.py` | Finding/evidence contract |
| `tests/test_analysis.py` | Reply suppression, ratios, evidence bounds |
| `tests/captures.py` | Synthetic TCP traffic builders |
| `tests/test_integration.py` | pcap/pcapng TCP scenarios |
