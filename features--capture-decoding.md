# Capture decoding
Active contributors: jonathan

Purpose: Explain the local file-to-metadata boundary, its defensive checks, and how decoder interruption still permits a partial report.

## Input and dependency checks

`open_capture()` in `src/pcap_triage/decoder.py` opens input read-only, requesting nonblocking mode where available so special files such as FIFOs do not hang validation. `fstat()` requires a regular file no larger than **100,000,000 bytes**. The first four bytes must match a supported classic pcap variant or pcapng magic; compressed captures are rejected. This checks recognition, not full structural validity: tshark handles damaged contents.

The binary handle is **unbuffered** and rewound to offset zero after inspection. This matters because tshark inherits the descriptor as stdin: Python read-ahead must not leave its operating-system offset beyond the header. `main()` in `src/pcap_triage/cli.py` keeps that handle open through analysis.

`find_tshark()` checks `PATH`, then the executable bundled at `/Applications/Wireshark.app/Contents/MacOS/tshark`. Missing or unstartable dependencies raise `InputError`, as do input validation failures.

## Selected metadata, not packet payloads

`decode()` and `_decode()` in `src/pcap_triage/decoder.py` invoke an argument list without a shell. `-r -` reads the inherited input, `-n` disables name resolution, and `-T fields` selects an allowlist. Fields include frame references/lengths, IP endpoints, TCP stream/ports/flags/analysis markers, UDP ports, numeric DNS/TLS/DHCP metadata, the DHCP hardware address, and a malformed marker. No raw payload, URL, HTTP header, or DNS-name field is requested.

Rows are tab-separated with repeated occurrences comma-aggregated. `parse_packet()` requires the exact column count, a positive frame number, finite relative timestamp, and normalized IP addresses. `Packet.n()` reads the first numeric occurrence; `Packet.values()` preserves numeric aggregates. Helpers accept decimal, `0x` hexadecimal, and case-insensitive true/false values; absent scalar fields use defaults. Selected protocol fields are interpreted through these accessors during analysis.

## Isolation, bounds, and cleanup

Each decode uses a temporary `WIRESHARK_CONFIG_DIR`, removes `SSLKEYLOGFILE`, and explicitly clears `tls.keylog_file`. Sequence-number analysis is enabled. This isolates personal configuration/key-log settings; it is not an OS sandbox.

A timer kills tshark after the default 120-second budget, configurable by the CLI. Stdout reads request at most **65,537 bytes**, rejecting rows above the 65,536-byte limit before parsing. UTF-8 decoding is strict. Stderr is discarded: errors use generic messages rather than exposing decoder diagnostics.

`Analyzer`/`analyze()` in `src/pcap_triage/analysis.py` preserve consumed packets on `DecodeError`, producing an incomplete report. Their iterator close also handles early packet-limit termination. Decoder cleanup cancels the timer, kills/reaps a running process, closes stdout, joins the timer, and releases temporary configuration. Python tracking bounds do **not** bound tshark's own memory.

## Key source files

| Repository-root path | Role |
| --- | --- |
| `src/pcap_triage/decoder.py` | Validation, allowlist, parsing, subprocess lifecycle |
| `src/pcap_triage/cli.py` | Handle lifetime, dependency lookup, timeout option |
| `src/pcap_triage/analysis.py` | Partial reports and iterator closure |
| `tests/test_decoder_cli.py` | Fake-decoder, environment, offset, timeout, row-limit regressions |

Change extraction and normalization here, not in renderers. See [architecture](overview--architecture), [capture quality](features--capture-quality), [security](security), and [By the numbers](by-the-numbers).
