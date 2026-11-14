# Debugging

Begin with the CLI exit code and report completion status, then isolate input,
decoding, analysis, or output handling. Use synthetic reproductions whenever
possible and keep customer metadata out of issues and committed fixtures.

## Exit 2: arguments, dependency, input, or output

`src/pcap_triage/cli.py::main()` returns `2` for input/dependency/output exceptions;
argument parsing also exits `2` for invalid options. Check:

1. `pcap-triage --help` and the supplied options. Timeout must be finite and positive.
2. tshark installation and executable permissions.
   `src/pcap_triage/decoder.py::find_tshark()` searches `PATH`, then the standard
   macOS Wireshark application bundle.
3. Input readability and format. `src/pcap_triage/decoder.py::open_capture()`
   accepts regular, uncompressed pcap/pcapng files up to 100,000,000 bytes based
   on magic bytes, not the extension. Recognized magic alone does not establish
   that the remainder is valid.
4. Output path, parent directory, permissions, and existing files. Choose a new
   report path before considering `--force`. Symlinks, special files, and the
   capture itself, including hardlinks, are invalid output targets.

An output failure can occur after analysis, so a missing saved report does not
necessarily mean decoding never started. See [Reporting](features--reporting).

## Exit 3: incomplete analysis

Inspect JSON `status`, `packet_count`, `summary`, and `limitations`.
`src/pcap_triage/analysis.py::analyze()` retains consumed evidence after a decoder
exception. Timeouts, nonzero decoder exits, invalid metadata, and tracking/packet
limits make reports incomplete. Findings describe only observed, retained data.

`src/pcap_triage/decoder.py::decode()` defaults to a 120-second timeout. If the
limitation explicitly says timeout, a larger `--timeout` can help legitimate
slow decoding; it does not remove input or tracker limits. A report-only
finding cap is different: it discloses omitted findings without by itself
making analysis incomplete.

Decoder stderr is discarded, not stored in a log. The wrapper's failure messages
are deliberately generic and cannot identify the exact dissector complaint.
Compare tshark versions and reproduce with synthetic traffic using the
[decoder tests](how-to-contribute--testing). Do not assume the CLI exposes a debug-log flag
or a dashboard backend.

## Inspect metadata and evidence safely

`src/pcap_triage/decoder.py::parse_packet()` expects exactly the tab-separated
columns in `src/pcap_triage/decoder.py::FIELDS`, valid UTF-8, finite timestamps,
positive frame numbers, and valid IP addresses. Numeric helpers accept hex and
boolean values; repeated fields use comma aggregation. First-occurrence endpoint
selection can obscure nested traffic. Reproduce parsing issues with the
synthetic line helper in `tests/test_decoder_cli.py` rather than dumping payloads.

Inspect representative frame numbers locally in Wireshark. Reports retain only
five examples per group, not every matching frame, and still expose addresses,
ports, timing, and filenames. Review before sharing.

For absent replies, check capture boundaries, reverse-path visibility, SPAN/TAP
configuration, truncation, timestamp order, and protocol recognition before
changing a rule. A one-direction warning is a visibility clue, not proof of
failure. Exit `0` means completed analysis, not network health; exit `130` means
interruption. See [Capture quality](features--capture-quality),
[Capture decoding](features--capture-decoding), and [Security](security).
