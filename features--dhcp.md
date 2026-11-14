# DHCP and APIPA
Active contributors: jonathan

Purpose: Explain how IPv4 lease-negotiation observations and link-local addresses become evidence-backed findings, without treating missing packets as confirmed DHCP failure.

## Discovery progress

`Analyzer.consume_dhcp()` in `src/pcap_triage/analysis.py` aggregates DHCPv4 facts from `Packet` in `src/pcap_triage/decoder.py`. The key is exactly `(lowercase client hardware address, numeric dhcp.id)`. Different transaction IDs remain separate, even for the same client; there is no cross-transaction retry total.

The hardware-address guard rejects an empty value, a value longer than 47 characters, or any character outside hexadecimal digits and colons. It uses the first comma-separated field occurrence. This is a character/length guard, not strict validation of six colon-separated octets. Rejected identifiers do not enter DHCP tracking.

Each `Transaction` in `src/pcap_triage/analysis.py` records Discover samples and a persistent progress flag:

| DHCP message ID | Effect for the same key |
| --- | --- |
| `1` — Discover | Increment the request count and retain representative evidence |
| `2` — Offer | Mark progress |
| `3` — Request | Mark progress |
| `5` — ACK | Mark progress |
| Other IDs | No Discover count or progress change |

`dhcp.discover_unanswered` requires at least **three Discovers**, no observed progress, and at least **five captured seconds** from the first Discover to the latest timestamp anywhere in the analyzed capture. It does not wait five wall-clock seconds or require five seconds after the final retry. An Offer, Request, or ACK for that key suppresses the finding regardless of its position in the consumed sequence; this is not a full DHCP state machine or lease-success check.

The result is a warning with low confidence. Suggested checks cover scope availability, server logs, VLAN placement, relay/helper configuration, forwarding, and snooping policy. Missing Offers can reflect capture visibility rather than a failed server.

## Link-local observations

During `Analyzer.consume()`, each distinct source or destination IPv4 address beginning `169.254.` receives samples, at most once per packet per address. `ip.apipa` is informational with high confidence in address presence, not in DHCP failure. Intentional link-local operation is an explicit alternative.

Only decoded IP endpoints drive this rule: ARP-only references do not qualify. There is no DHCPv6 rule, and ordinary IPv4 address presence does not establish whether DHCP succeeded or failed. Check [capture quality](features--capture-quality) before interpreting absent replies.

## Integration and changes

Change extraction in the decoder, aggregation in `consume_dhcp()`, and interpretation in `other_findings()`. Keep threshold changes centralized and test transaction separation, progress suppression, and capture boundaries. Tracking and evidence bounds are documented in [configuration](reference--configuration); shared-code counts are in [By the numbers](by-the-numbers).

## Key source files

| Repository-root path | Role |
| --- | --- |
| `src/pcap_triage/analysis.py` | DHCP keys, thresholds, APIPA samples, findings |
| `src/pcap_triage/decoder.py` | DHCP metadata allowlist and numeric accessors |
| `tests/test_analysis.py` | Progress IDs, transaction separation, wait boundary |
| `tests/captures.py` | Synthetic DHCP and APIPA scenarios |
| `tests/test_integration.py` | Real-decoder cases in both capture formats |
