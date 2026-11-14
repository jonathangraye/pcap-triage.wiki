# Security

pcap-triage processes local, potentially untrusted captures and limits what enters a report. These are implemented boundaries, not an OS sandbox or a security-audit conclusion.

## Capture and decoder boundary

`open_capture()` in `src/pcap_triage/decoder.py` opens input read-only, verifies that the opened descriptor is a regular file, checks its initial size against 100,000,000 bytes, and accepts recognized pcap/pcapng magic bytes. Full structural validation belongs to tshark. The size check does not make file contents immutable if another process changes them.

The input handle is unbuffered so Python's cursor matches the inherited OS descriptor cursor. After the magic check, it seeks back to zero before tshark reads standard input. Input is not rewritten.

`decode()` and `_decode()` in `src/pcap_triage/decoder.py` launch tshark with an argument list, not a shell. The capture filename is not interpolated into a command; `-r -` reads the already-open handle. `-n` disables name resolution. Analysis makes no network requests or lookup calls.

tshark still parses the original untrusted bytes with the current user's privileges. There is no OS sandbox. The executable found on `PATH`, or the macOS application-bundle fallback, must itself be trusted. Timeouts, bounded lines and platform-conditional `O_NONBLOCK`/`O_NOFOLLOW` flags are safeguards, not universal process or filesystem isolation.

Each decode uses a temporary `WIRESHARK_CONFIG_DIR`, removes `SSLKEYLOGFILE` from the copied child environment, and passes an empty `tls.keylog_file` preference. This isolates personal configuration/key-log inputs rather than offering supported application environment settings. The rest of the environment is inherited.

Decoder output is checked for field count, strict UTF-8, finite timestamps, positive frame references and valid IP/numeric metadata. Lines over 65,536 bytes are rejected. A timer kills an overdue decoder; cleanup kills and waits for a remaining process. Raw decoder stderr is discarded. Failures can produce a clearly incomplete report containing earlier observations. See [capture decoding](features--capture-decoding).

## Data retained

`FIELDS` in `src/pcap_triage/decoder.py` requests selected frame, endpoint, TCP, DNS-code/transaction, TLS-handshake/alert, DHCP and malformed-packet metadata. It requests no DNS query names, HTTP headers, URLs, credentials, decrypted content or payload fields.

This is data minimization, not anonymization. tshark sees the whole capture, and reports retain IP addresses, ports, DHCP hardware identifiers, the capture basename, relative times and frame references. Both reports and original captures remain sensitive. Repository guidance in `AGENTS.md` prohibits committing customer captures, reports, credentials or payloads.

## Output and display boundary

`check_output()` and `main()` in `src/pcap_triage/cli.py` reject output symlinks, capture-path aliases and capture hardlinks. Without `--force`, exclusive creation also prevents overwriting a file that appears during analysis. With `--force`, the final opened descriptor must be a regular file and must not match the original capture's device/inode before truncation. New reports request mode `0600`; existing files are not chmodded. Writing is not an atomic replacement transaction.

`safe_text()`, `clean()` and `markdown_text()` in `src/pcap_triage/render.py` remove ANSI sequences, replace Unicode control-category characters, and escape Markdown punctuation plus HTML delimiters. JSON rendering sanitizes strings too. See [reporting](features--reporting) and the [schema](reference--data-models).

## Regression coverage

`tests/test_decoder_cli.py` covers hostile rendering text, sanitized decoder arguments/environment, timeout and line limits, descriptor position, symlinks, hardlinks and output races. `tests/test_integration.py` covers a hostile filename and verifies that synthetic HTTP credential/payload markers do not enter the report. These tests document particular protections, not exhaustive sandbox guarantees.
