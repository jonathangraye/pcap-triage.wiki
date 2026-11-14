# Capture quality
Active contributors: jonathan

Purpose: Separate observations about captured traffic from decoder failures and analysis limits, so report completion is not mistaken for complete network visibility.

## Packet-level evidence

`Analyzer` in `src/pcap_triage/analysis.py` consumes `Packet` facts from `src/pcap_triage/decoder.py`. Two capture-wide counters produce informational, high-confidence findings:

- `capture.truncated`: `frame.cap_len` is smaller than `frame.len`. Snap length omitted packet bytes, potentially hiding higher-layer information.
- `capture.malformed`: tshark supplied a nonempty `_ws.malformed` field. The dissector could not decode the packet normally.

Each `Samples` accumulator in `src/pcap_triage/analysis.py` counts affected packets and retains at most five frame/time references, passed into `Evidence` in `src/pcap_triage/models.py`. These are observations, not proof of bad network traffic: truncation, offload, unsupported protocols, and dissector behavior can explain decoding anomalies.

A valid header-only capture can finish with zero packets and status `complete`. Its summary explicitly says that no traffic diagnosis is possible. An empty byte file is different: input validation rejects it before analysis.

## Timing and direction limitations

Any decrease from one consumed packet timestamp to the next adds a timestamp-order limitation. The analyzer still uses minimum and maximum timestamps for overall duration and does not reorder packets. Timing-based rules remain less reliable.

The one-direction limitation requires **all three** conditions:

1. At least three tracked TCP flows.
2. At least ten packets across those flows.
3. Every tracked flow has exactly one observed source `(IP address, port)` direction.

It does not apply to all UDP traffic or prove a broken SPAN/TAP. All connection attempts receiving no reply can also produce the pattern. These timing/direction notices are limitations, not separate findings.

## What incomplete means

`analyze()` catches `DecodeError`, preserves already-consumed evidence, and adds its message to report limitations. Decoder timeout, nonzero exit, invalid metadata, or an oversized metadata row can therefore yield a partial report.

Tracker overflow omits new keys while continuing eligible existing state; the packet cap stops further analysis. Either makes status `incomplete`. Bounds cover TCP flows, DNS transactions/error groups, DHCP transactions, link-local addresses, and total analyzed packets; see [configuration](reference--configuration) for values.

The separate **200-finding report cap** keeps the first ranked findings and explains how many were omitted. It **does not** independently mark status incomplete. Neither truncation nor malformed-packet findings independently change completion status. `complete` means no recorded decoder error or analysis-limit omission, not healthy traffic or guaranteed two-way visibility.

## Integration and changes

Quality collection belongs in `Analyzer.consume()`; capture findings belong in `other_findings()` and report-wide notices/status in `report()`. Keep [capture decoding](features--capture-decoding) errors distinct from protocol observations. Test both partial preservation and status when changing limits; [reporting](features--reporting) explains presentation. Shared-code statistics are in [By the numbers](by-the-numbers).

## Key source files

| Repository-root path | Role |
| --- | --- |
| `src/pcap_triage/analysis.py` | Quality samples, visibility notices, completion |
| `src/pcap_triage/decoder.py` | Input validation and decoder errors |
| `src/pcap_triage/models.py` | Evidence and report status |
| `tests/test_analysis.py` | Empty input, timing, direction, limits, partial results |
| `tests/test_integration.py` | Header-only, truncated, malformed, and corrupt captures |
