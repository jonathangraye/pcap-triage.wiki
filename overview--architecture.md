# Architecture

pcap-triage is a synchronous CLI wrapped around a streaming tshark subprocess.
Python retains selected facts and bounded summaries, then builds one report for
all output formats.

## Component map

```mermaid
graph LR
    CLI[CLI] -->|open and validate| Input[Capture file]
    Input -->|inherited stdin| Shark[tshark]
    Shark -->|field rows| Facts[Packet facts]
    Facts -->|consume| Rules[Analyzer]
    Rules -->|rank findings| Report[Report]
    Report -->|serialize| Render[Renderer]
    Render -->|write| Output[Terminal or file]
```

The command entry is declared in `pyproject.toml`. Both the installed
`pcap-triage` command and `python -m pcap_triage` reach `main()` in
`src/pcap_triage/cli.py`; the module wrapper is
`src/pcap_triage/__main__.py`.

| Boundary | Implementation | Responsibility |
| --- | --- | --- |
| CLI and filesystem | `src/pcap_triage/cli.py` | Arguments, output protection, exit codes |
| Decoder subprocess | `src/pcap_triage/decoder.py` | Input validation, field selection, parsing, timeout |
| Analysis | `src/pcap_triage/analysis.py` | Bounded state, diagnostic rules, ranking, limitations |
| Shared contract | `src/pcap_triage/models.py` | `Evidence`, `Finding`, and `Report` dataclasses |
| Presentation | `src/pcap_triage/render.py` | Safe terminal, JSON, and Markdown output |

The tracked snapshot contains seven runtime Python files and 910 physical lines.
Including tests and development helpers, Python accounts for 1,811 lines across
15 files; packaging uses one 29-line TOML file. Blank lines and comments count.
See [By the numbers](by-the-numbers) for the full breakdown.

## File-to-fact boundary

`open_capture()` in `src/pcap_triage/decoder.py` opens a regular file, checks the
100,000,000-byte size limit and recognized magic bytes, then resets an unbuffered
descriptor to the start. tshark reads that descriptor through `-r -`; the file's
name never becomes a shell command.

`decode()` in `src/pcap_triage/decoder.py` creates an isolated temporary
configuration. `_decode()` invokes tshark with name resolution disabled, a
metadata field allowlist, and no shell. A timer kills a decoder that exceeds its
budget. Parsing produces `Packet` facts with validated frame numbers, finite
relative timestamps, normalized addresses, and typed accessor helpers.

The allowlist excludes payloads, HTTP headers, URLs, and DNS query names.
tshark still parses the original capture internally. The subprocess is not an
OS sandbox, and its protocol-state memory is separate from Python's limits.
See [Capture decoding](features--capture-decoding) and
[Security](security).

## Facts-to-findings boundary

`Analyzer` in `src/pcap_triage/analysis.py` tracks TCP streams, outstanding DNS
transactions, DNS error groups, DHCP transactions, IPv4 link-local addresses,
and capture-wide quality samples. `Samples` stores a total count and at most
five representative frame/time pairs.

Rules run against these summaries when `Analyzer.report()` constructs the
report. Thresholds are module constants, not configuration-file settings.
Missing-response checks use captured elapsed time, not the decoder's wall-clock
runtime. Their confidence remains low even after a wait threshold is met.

`analyze()` in `src/pcap_triage/analysis.py` catches `DecodeError`, preserves
facts already consumed, and closes the input iterator. Closing the decoder
generator also releases its subprocess and temporary configuration.

## Completion and presentation

`Report` in `src/pcap_triage/models.py` distinguishes `complete` from
`incomplete`. Decoder errors and tracking limits make analysis incomplete.
Truncation, malformed-packet observations, and a report-only 200-finding display
limit do not independently change that status. Completion never means the
traffic is healthy.

`Analyzer.report()` in `src/pcap_triage/analysis.py` sorts findings by severity,
confidence, rule, endpoints, and first evidence frame. `render()` in
`src/pcap_triage/render.py` consumes the same serialized model for every format,
removing unsafe control characters and escaping Markdown where needed.

`main()` in `src/pcap_triage/cli.py` writes either standard output or a protected
report file. Its success code reflects completion, not whether findings exist.
The full contract is in [Data models](reference--data-models).
