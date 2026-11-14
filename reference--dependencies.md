# Dependencies

The runtime uses Python's standard library plus an external tshark executable. Development packet-building libraries are not runtime decoding dependencies.

## Declared requirements

`pyproject.toml` is the authoritative packaging declaration:

| Role | Exact declaration | Purpose |
| --- | --- | --- |
| Build requirement | `setuptools>=68` | PEP 517 build backend is `setuptools.build_meta`. |
| Python | `requires-python = ">=3.11"` | Minimum supported interpreter. |
| Runtime Python packages | `dependencies = []` | No third-party Python runtime dependency packages. |
| Development extra | `pytest>=8,<10` | Unit and integration test runner. |
| Development extra | `scapy>=2.6,<3` | Synthetic packets and pcap/pcapng capture writers. |
| Development extra | `cryptography>=43` | Cryptographic support used by Scapy's TLS facilities in development fixtures. |
| Development extra | `ruff>=0.11,<1` | Configured Python lint checks. |

These are dependency constraints, not exact installed-version pins or claims about the newest available releases. Transitive development dependencies are separate from the empty runtime Python dependency list.

The `pcap-triage` console script targets `pcap_triage.cli:main`, implemented in `src/pcap_triage/cli.py`. See [getting started](overview--getting-started) for installation and [tooling](how-to-contribute--tooling) for local commands.

## External tshark

`find_tshark()` in `src/pcap_triage/decoder.py` first uses `shutil.which("tshark")`. If absent, it checks the executable macOS bundle path `/Applications/Wireshark.app/Contents/MacOS/tshark`. Otherwise it raises an `InputError` with installation guidance and the CLI exits `2`. There is no automatic installation or download.

tshark is a native external program, not a Python package supplied by `pip install`. No tshark version range is declared in `pyproject.toml`; the selected executable must support the requested fields and preferences. A process that starts but rejects required fields or fails during decoding yields an incomplete report and exit `3`, rather than the missing-dependency result.

`decode()` in `src/pcap_triage/decoder.py` streams metadata from that executable. It does not import Scapy or cryptography, and installing either does not replace the tshark requirement. See [capture decoding](features--capture-decoding).

## Development-only packet generation

`tests/captures.py` imports Scapy's Ethernet/IP/TCP/UDP, DNS and DHCP layers, plus `TLSClientHello`, `TLSServerHello`, `TLS` and `TLSAlert` for visible TLS test exchanges. The explicit cryptography development requirement supports those Scapy TLS facilities; it does not add report decryption or application key management.

Capture builders serialize synthetic packets locally and use explicit MAC addresses to avoid ARP lookup during serialization. `tests/test_integration.py` then sends these files through real tshark for both pcap and pcapng cases. Integration tests skip when tshark is unavailable, so installing the development extra alone does not guarantee real-decoder coverage. See [testing](how-to-contribute--testing) for skip disclosure and validation scope.
