# pcap-triage

pcap-triage helps support engineers make a first pass through a customer packet
capture. It produces plain-English observations, original frame references, and
specific next checks using local, deterministic rules.

## What it does

The CLI in `src/pcap_triage/cli.py` accepts a pcap or pcapng file. The decoder in
`src/pcap_triage/decoder.py` asks tshark for selected metadata, and the rules in
`src/pcap_triage/analysis.py` look for TCP, DNS, TLS, DHCPv4, IPv4 link-local, and
capture-quality signals. Reports use terminal text, JSON, or Markdown.

The tool does not upload captures, call AI services, perform DNS lookups, or
decrypt application traffic. It also does not establish a root cause: missing
replies may reflect capture visibility rather than a failed service. Those
limits are part of every report through `BASE_LIMITATIONS` in
`src/pcap_triage/analysis.py`.

## Start here

| Goal | Page |
| --- | --- |
| Install and try synthetic traffic | [Getting started](overview--getting-started) |
| Understand the file-to-report pipeline | [Architecture](overview--architecture) |
| Interpret supported observations | [Features](features) |
| Learn packet and report vocabulary | [Glossary](overview--glossary) |
| Extend a rule or fix behavior | [Contributing](how-to-contribute) |
| Automate report consumption | [Data models](reference--data-models) |
| Check handling of customer data | [Security](security) |

## Scope of this wiki

This documentation describes commit `26d6045` on `main`. The package version in
`src/pcap_triage/__init__.py` is `0.1.0`. The repository has one local CLI package,
synthetic tests, and development helpers, not a hosted service or network API.
See [By the numbers](by-the-numbers) for the dated snapshot and counting
method.
