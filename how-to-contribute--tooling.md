# Tooling

The runtime is a Python CLI backed by a separately installed tshark executable.
Packaging, linting, synthetic capture generation, and scale measurements remain
local development tools; no checked-in CI/CD pipeline exists.

## Packaging and checks

`pyproject.toml` requires Python 3.11+, uses `setuptools.build_meta` with
`setuptools>=68`, and discovers packages under `src/`. Runtime Python
dependencies are empty. The console entry point resolves to
`src/pcap_triage/cli.py::main()`; `src/pcap_triage/__main__.py` also supports
`python -m pcap_triage`.

From the repository root in an activated environment:

```sh
python -m pip install -e '.[dev]'
python -m pytest -q
ruff check .
```

The development extra declares `pytest>=8,<10`, `scapy>=2.6,<3`,
`cryptography>=43`, and `ruff>=0.11,<1`. Scapy builds synthetic files, with
cryptography supporting its TLS fixtures; neither is imported by the runtime.
See [Dependencies](reference--dependencies).

`pyproject.toml` points pytest at `tests/` and declares `integration` and `scale`
markers. The standalone benchmark is not collected merely because a `scale`
marker exists. Ruff uses a 100-character line limit and selects `E`, `F`, `I`,
`B`, and `UP` checks. There is no configured coverage-percentage threshold.
See [Testing](how-to-contribute--testing) for layers and explicit integration skips.

## Generate examples

```sh
python -m tests.generate_examples
python -m tests.generate_examples --output-dir examples-new
```

`tests/generate_examples.py::main()` writes seven synthetic pcapng examples to
`examples/` by default and refuses to replace an existing target. Use a fresh
directory instead of deleting user files. Generation checks each target as it
goes, so an error is not a transactional rollback of files already created.
The builders in `tests/captures.py` use explicit MACs and never transmit traffic.
`.gitignore` excludes `*.pcap`, `*.pcapng`, `reports/`, development environments,
caches, and the conventional `benchmark-results.json` filename.

## Measure scale separately

```sh
python -m tests.benchmark
python -m tests.benchmark --megabytes 10
```

`tests/benchmark.py` defaults to approximately 99.5 decimal MB per format;
`--megabytes` accepts 0.1 through 100. It generates temporary pcap and pcapng
files, checks all expected packets and complete/no-finding results, and prints
JSON with elapsed analysis time and separate Python/tshark peak RSS. File
generation is outside the timed worker; temporary files are cleaned up.

`BENCHMARKS.md` records dated macOS measurements, not a performance guarantee.
The single-conversation 1,442-byte UDP workload does not stress many flows,
reassembly, or unusual dissectors. `tests/benchmark.py` imports Unix
`resource` directly, so it does not run unchanged on native Windows.
That benchmark limitation is separate from the CLI installation guidance in
[Getting started](overview--getting-started).
