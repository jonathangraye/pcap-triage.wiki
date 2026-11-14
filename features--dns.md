# DNS
Active contributors: jonathan

Purpose: Describe exact DNS transaction matching, explicit error responses, and
the limits of unanswered-query observations.

## Transaction matching

`Packet` in `src/pcap_triage/decoder.py` exposes DNS ID, response flag, response
code, transport ports, and TCP stream when present. `Analyzer.consume()` in
`src/pcap_triage/analysis.py` dispatches to `consume_dns()` only when a DNS ID
and both IP endpoints exist.

The outstanding-request key is:

```text
(client IP, client port, server IP, server port, DNS ID, TCP stream)
```

UDP uses an empty stream value. Port selection prefers a nonzero UDP port,
otherwise the corresponding TCP port. A response reverses its endpoint/port
orientation to reconstruct the request key, then removes only that exact
outstanding entry. A response with a different ID, port, address, or TCP stream
cannot clear it.

Repeated requests with the same key accumulate in a `Transaction` and its
`Samples`. After a matching response removes an entry, later reuse of the key
starts a fresh transaction. Conversely, outstanding queries that reuse the full
key are combined: no query-name or question-type comparison disambiguates them.
Retries with new IDs or source ports remain separate, not one retry group.

## Explicit responses and missing replies

Any nonzero response code contributes to `dns.error_response`, independently of
whether a matching request was captured. Errors group by responding server IP
and code, not client, query, or server port.

Codes 1 through 5 are labeled format error, server failure, name not found,
not implemented, and refused. Other nonzero codes retain their numeric label.
All have high confidence in the observed error response. NXDOMAIN, code 3,
is **informational** because negative lookups can be legitimate; other nonzero
codes are warnings. The finding includes an `rcode` metric.

At report time, `Analyzer.other_findings()` considers outstanding requests only
when at least 5 captured seconds have elapsed since their first request.
One or two requests produce informational `dns.unanswered`; at least 3 produce
a warning. Both remain low confidence. The clock is the capture-wide maximum
timestamp, not wall-clock waiting or time since the last retry. A short capture
can therefore produce no missing-reply finding.

## Evidence, privacy, and changes

`Finding` in `src/pcap_triage/models.py` records total matching events, endpoints,
next checks, alternatives, and up to five representative frame/time references.
Error evidence points to responses; unanswered evidence points to requests.

The decoder allowlist intentionally excludes DNS names. Python does not store
them or copy them into reports, even though tshark reads the original capture.
Reports still contain sensitive endpoint metadata. Encrypted DNS is not diagnosed.
See [Security](security) and [Capture quality](features--capture-quality).

Modify matching in `consume_dns()` and interpretation in `other_findings()`.
`DNS_ATTEMPTS` and `DNS_WAIT_SECONDS` are source constants, not CLI flags.
Preserve port/ID isolation and add address/stream and reuse cases when changing
matching behavior.

## Key source files

| File | Role |
| --- | --- |
| `src/pcap_triage/decoder.py` | DNS metadata without query names |
| `src/pcap_triage/analysis.py` | Transaction keys, response grouping, rules |
| `src/pcap_triage/models.py` | Finding/evidence schema |
| `tests/test_analysis.py` | ID/port matching, wait and severity tests |
| `tests/captures.py` | Synthetic DNS builders |
| `tests/test_integration.py` | Real-decoder DNS cases in both formats |
