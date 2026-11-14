# Configuration

Configuration is a small CLI surface. Heuristic thresholds and tracking limits are code constants, not user configuration, CLI options or a configuration-file format.

## Command line

`parser()` and `positive_seconds()` in `src/pcap_triage/cli.py` define:

```text
pcap-triage [--format {terminal,json,markdown}] [--output PATH]
            [--force] [--timeout SECONDS] [--version] [-h] capture
```

| Argument | Contract |
| --- | --- |
| `capture` | Required filesystem path to an uncompressed pcap or pcapng regular file; recognition uses magic bytes, not its extension. Use `--` before a positional path beginning with `-`. |
| `--format` | `terminal` (default), `json` or `markdown`. |
| `--output PATH` | Write a UTF-8 report instead of stdout. Parent directories must already exist. |
| `--force` | Permit replacing an existing regular report's contents, but never a symlink or the capture itself. |
| `--timeout SECONDS` | Floating-point decoder runtime limit; must be finite and strictly positive. Default `120.0` seconds. Zero, negatives, NaN and infinity are rejected. |
| `--version` | Print the program version (`0.1.0`) and exit. |
| `-h`, `--help` | Print argparse help and exit. |

`check_output()` and `main()` in `src/pcap_triage/cli.py` protect output at both preflight and final open. See [security](security) for descriptor checks and permission details.

## Decoder constants and lookup

Declared in `src/pcap_triage/decoder.py`:

| Constant | Value / purpose |
| --- | --- |
| `DEFAULT_TIMEOUT` | `120.0` seconds. |
| `MAX_CAPTURE_BYTES` | `100_000_000` bytes; maximum size checked on initial open. |
| `MAX_LINE_BYTES` | `65_536` bytes per decoder metadata line, including its line ending. |
| `MAGIC` | Four classic pcap endian/time-resolution signatures plus the pcapng section signature. This is not full-file validation. |
| `FIELDS` | Fixed metadata allowlist, not a user-selectable field list. |

`find_tshark()` in `src/pcap_triage/decoder.py` checks `PATH`, then `/Applications/Wireshark.app/Contents/MacOS/tshark` if executable. Missing tshark raises `InputError` with installation guidance, including `brew install wireshark`, and exits `2`; inability to start it is also an input/dependency error. Unsupported fields discovered after launch instead make decoding incomplete.

Temporary `WIRESHARK_CONFIG_DIR`, removed `SSLKEYLOGFILE` and the empty tshark TLS key-log preference are internal isolation behavior, not supported app settings. No application config file exists.

## Analyzer constants

All constants below live in `src/pcap_triage/analysis.py`. Wait windows compare the first relevant observation with the latest decoded capture timestamp, not wall-clock time.

| Constant | Value | Meaning |
| --- | --- | --- |
| `SYN_ATTEMPTS` | `3` | Minimum unanswered initial SYN observations. |
| `SYN_WAIT_SECONDS` | `3.0` | SYN observation window. |
| `DNS_ATTEMPTS` | `3` | Promotes an unanswered DNS transaction from info to warning. |
| `DNS_WAIT_SECONDS` | `5.0` | Unanswered DNS observation window. |
| `TLS_WAIT_SECONDS` | `5.0` | Missing ServerHello observation window. |
| `DHCP_DISCOVERS` | `3` | Minimum Discovers without observed progress. |
| `DHCP_WAIT_SECONDS` | `5.0` | DHCP observation window. |
| `RETRANSMIT_MIN` | `3` | Minimum retransmitted data-bearing packets. |
| `RETRANSMIT_RATIO` | `0.05` | Minimum fraction of data-bearing packets marked retransmitted; both retransmission thresholds apply. |
| `MAX_EXAMPLES` | `5` | Representative evidence frames per sample group. |
| `MAX_FLOWS` | `20_000` | Tracked TCP streams. |
| `MAX_DNS_TRANSACTIONS` | `20_000` | Outstanding DNS transactions; separately also bounds server/rcode error groups. |
| `MAX_DHCP_TRANSACTIONS` | `4_096` | DHCP client/transaction groups. |
| `MAX_ADDRESSES` | `256` | Tracked IPv4 link-local addresses. |
| `MAX_PACKETS` | `1_000_000` | Maximum packets consumed into analysis. |
| `MAX_FINDINGS` | `200` | Ranked report entries retained; report-only cap. |
| `BASE_LIMITATIONS` | Five strings | Always-present visibility, encryption, supported-rule, decoder and metadata-privacy caveats. |

The one-direction visibility warning additionally requires at least three tracked TCP flows and ten tracked TCP packets, with every flow showing only one sender direction. These are inline conditions, not named settings. Interpret rules through the [feature pages](features).

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Complete analysis, even with warnings; also normal help/version exits and handled broken stdout pipes. Not proof of network health. |
| `2` | Argument validation, invalid/unavailable input, missing/unstartable tshark, or protected/unwritable output. |
| `3` | An incomplete report: decoder failure/timeout/invalid metadata or exhausted analysis tracking limits. |
| `130` | Keyboard interrupt; no complete report was produced. |

The 200-finding cap and capture-quality observations alone do not make status incomplete. See [data models](reference--data-models), [capture quality](features--capture-quality) and [debugging](how-to-contribute--debugging).
