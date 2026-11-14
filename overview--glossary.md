# Glossary

These terms describe what the capture shows and how pcaps become reports.
Protocol observations should not be confused with confirmed root causes.

| Term | Meaning in this project | Implementation |
| --- | --- | --- |
| Capture | A regular file with recognized pcap or pcapng magic bytes, no larger than 100,000,000 bytes | `src/pcap_triage/decoder.py` |
| tshark | Wireshark's command-line decoder, run as a local subprocess | `src/pcap_triage/decoder.py` |
| Packet fact | A `Packet` containing frame/time references, normalized addresses, and allowlisted fields | `src/pcap_triage/decoder.py` |
| Frame | The original 1-based packet number reported by tshark | `src/pcap_triage/models.py` |
| Relative timestamp | Seconds relative to tshark's capture origin, not wall-clock analysis time | `src/pcap_triage/decoder.py` |
| Evidence | A frame number and relative timestamp, stored in an immutable `Evidence` dataclass | `src/pcap_triage/models.py` |
| Finding | A diagnostic observation with meaning, endpoints, evidence, next checks, and alternatives | `src/pcap_triage/models.py` |
| Severity | Troubleshooting priority; current rules emit `warning` or `info` | `src/pcap_triage/analysis.py` |
| Confidence | Confidence in the reported interpretation; not the probability of a root cause | `src/pcap_triage/analysis.py` |
| Complete | Analysis finished within decoder and tracking limits; not a network-health claim | `src/pcap_triage/analysis.py` |
| Incomplete | Decoding failed/timed out or a tracking/packet limit omitted analysis | `src/pcap_triage/analysis.py` |
| Samples | A bounded set of representative evidence plus total occurrence count | `src/pcap_triage/analysis.py` |
| TCP stream | A conversation identified by tshark's `tcp.stream`, used as a flow key | `src/pcap_triage/analysis.py` |
| SYN | A TCP setup flag; repeated SYNs with no reverse traffic can trigger a low-confidence finding | `src/pcap_triage/analysis.py` |
| Zero window | A TCP receiver advertised no available receive-buffer space | `src/pcap_triage/analysis.py` |
| Retransmission fraction | Flagged data retransmissions divided by observed data-bearing TCP packets, not a packet-loss estimate | `src/pcap_triage/analysis.py` |
| DNS transaction | Matching addresses, ports, transaction ID, and TCP stream when present | `src/pcap_triage/analysis.py` |
| ClientHello / ServerHello | Visible TLS handshake types used to check whether a reply was observed | `src/pcap_triage/analysis.py` |
| DHCP progress | An observed Offer, Request, or ACK for a tracked client/MAC and transaction ID | `src/pcap_triage/analysis.py` |
| APIPA | IPv4 link-local addressing in `169.254.0.0/16`; it can be intentional | `src/pcap_triage/analysis.py` |
| Snap length | The packet-byte capture limit; shorter captured length than original length is reported as truncation | `src/pcap_triage/analysis.py` |

Continue with [Features](features) for interpretation or
[Data models](reference--data-models) for fields and types.
