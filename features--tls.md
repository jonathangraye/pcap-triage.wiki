# TLS
Active contributors: jonathan

Purpose: Explain the two visible TLS checks without implying decryption,
successful application traffic, or a proven certificate root cause.

## Shared TCP state

`Packet` in `src/pcap_triage/decoder.py` exposes allowlisted
`tls.handshake.type`, `tls.alert_message.level`, and `tls.alert_message.desc`
values. `Analyzer.consume_tcp()` in `src/pcap_triage/analysis.py` records them in
the same `Flow` used for [TCP](features--tcp), so packets need a TCP stream and both IP
endpoints to participate.

The decoder requests all field occurrences. `Packet.values()` reads their
comma-separated integers rather than checking just the first value. Handshake
type 1 adds a ClientHello sample; type 2 marks that a ServerHello was visible.
Both can be recognized in one metadata row. Counts are packet counts, not the
number of individual handshake messages in a packet.

These are stream-wide observations, not paired handshake transactions or a
direction-validated TLS state machine. A ServerHello anywhere in the tracked
stream satisfies the visibility check, but does not prove TLS completed.

## Visible fatal alerts

Any packet whose alert-level values include 2 adds one fatal-alert sample.
Description values on those packets accumulate into a set. At report time,
`Analyzer.tcp_findings()` emits `tls.fatal_alert` as a warning with high
confidence, listing sorted numeric description codes, or `unspecified` when
none were available.

The evidence supports the observation that an alert sender rejected or
terminated the exchange. It does not identify a certificate problem or other
root cause by itself. Next checks direct the reader to the sender's TLS and
application logs, supported versions/ciphers, trust settings, and mutual-TLS
requirements. Numeric codes narrow investigation rather than establish a cause.

## ClientHello without ServerHello

`tls.no_server_hello` requires:

- At least one observed ClientHello and no observed ServerHello.
- No fatal alert and no TCP reset anywhere in that tracked flow.
- At least 5 captured seconds since the first ClientHello.

The rule emits a warning with **low confidence**. The wait uses the capture-wide
maximum timestamp, including unrelated later packets, not a live timeout.
An observed reset or fatal alert suppresses this absence-based finding in favor
of explicit event reporting. A warning-level TLS alert does not meet the fatal
suppression condition.

Missing segments, capture boundaries, protocol recognition, and invisible
traffic can hide a reply. No decryption is attempted; encrypted payloads and
most TLS 1.3 alerts cannot be inspected. HTTPS/HTTP diagnosis is outside scope.
See [Capture decoding](features--capture-decoding) and [Security](security).

## Evidence and modification points

`Evidence` and `Finding` in `src/pcap_triage/models.py` carry total event counts
and at most five representative frame/time pairs. Change field extraction in
the decoder, samples in `consume_tcp()`, and suppression/interpretation in
`tcp_findings()`. `TLS_WAIT_SECONDS` is a source constant, not a CLI flag.
Preserve low confidence and test suppression when changing this rule.

## Key source files

| File | Role |
| --- | --- |
| `src/pcap_triage/analysis.py` | TLS flow state and both rules |
| `src/pcap_triage/decoder.py` | Multi-value metadata and decryption isolation |
| `src/pcap_triage/models.py` | Shared evidence and finding contract |
| `tests/test_analysis.py` | Timing, ServerHello/fatal suppression, aggregated types |
| `tests/captures.py` | Synthetic ClientHello, ServerHello, fatal alert |
| `tests/test_integration.py` | Healthy, incomplete, fatal cases in both formats |
