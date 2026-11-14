# Getting started

Install Python and tshark, then try a synthetic capture before handling customer
data. The CLI runs locally and does not need packet-capture privileges.

## Install

`pyproject.toml` requires Python 3.11 or newer and declares no runtime Python
packages. tshark is a separate executable, discovered by `find_tshark()` in
`src/pcap_triage/decoder.py`.

On macOS:

```sh
brew install wireshark
git clone https://github.com/jonathangraye/pcap-triage.git
cd pcap-triage
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
pcap-triage --help
```

On Linux, install tshark through the distribution's package manager. On Windows,
install Wireshark and put its executable directory on `PATH`. The standard macOS
Wireshark application bundle is also recognized. These setup routes are
documented in `README.md`; platform-specific behavior should be validated in
your environment.

The CLI in `src/pcap_triage/cli.py` never installs dependencies automatically.
Live capture, root privileges, and ChmodBPF are not required for reading files.

## Try synthetic traffic

The development dependencies in `pyproject.toml` include Scapy and cryptography
for fixture generation:

```sh
python -m pip install -e '.[dev]'
python -m tests.generate_examples
pcap-triage examples/synthetic-dhcp.pcapng
```

`tests/generate_examples.py` writes seven demonstration captures and refuses to
replace an existing file. If examples already exist, use them or choose a new
directory with `--output-dir`; do not delete user files to rerun the generator.
The builders in `tests/captures.py` use explicit synthetic MACs and do not send
traffic.

The DHCP example produces a low-confidence warning about repeated Discovers
without observed lease-negotiation progress, with evidence frames and next
checks. Read [DHCP and APIPA](features--dhcp) for the exact conditions.

## Analyze a capture

```sh
pcap-triage capture.pcapng
pcap-triage capture.pcapng --format json --output report.json
pcap-triage capture.pcapng --format markdown --output report.md
pcap-triage capture.pcapng --timeout 180
```

`open_capture()` in `src/pcap_triage/decoder.py` accepts uncompressed pcap and
pcapng magic bytes up to 100,000,000 bytes. Extensions do not determine the
format. For a filename beginning with a hyphen, put options first and the
capture after `--`.

`check_output()` and the final descriptor checks in `src/pcap_triage/cli.py`
protect the input and prevent accidental report replacement. Existing report
files require `--force`; symlinks are not valid output targets.

## Interpret the result

`Analyzer.report()` in `src/pcap_triage/analysis.py` separates severity from
confidence and adds alternative explanations. “No supported issues detected”
means only that supported rules did not find a signal. Encryption, a partial
capture, or unsupported protocols can hide a problem.

`main()` in `src/pcap_triage/cli.py` returns `0` for completed analysis, `2` for
input/dependency/output errors, `3` for incomplete analysis, and `130` for a user
interrupt. Findings do not themselves cause a nonzero exit.

For development, run `python -m pytest -q` and `ruff check .` from the activated
environment. See [Testing](how-to-contribute--testing),
[Configuration](reference--configuration), and [Security](security).
