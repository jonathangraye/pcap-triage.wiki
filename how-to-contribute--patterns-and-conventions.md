# Patterns and conventions

Keep protocol decoding, diagnostic interpretation, and presentation separate.
The project favors deterministic rules, bounded state, and explicit uncertainty
over speculative root-cause claims.

## Python and package boundaries

`AGENTS.md` specifies Python 3.11+, four-space indentation, a 100-character line
limit, snake-case functions/modules, and PascalCase classes. Ruff's configured
checks are in `pyproject.toml`. Type hints and dataclasses follow the surrounding
source.

`pyproject.toml` has no runtime Python dependencies. Keep Scapy and cryptography
in the development path; production packet decoding belongs in
`src/pcap_triage/decoder.py`, not in imported fixture builders.

## Facts before interpretation

`Packet` and its numeric/address helpers in `src/pcap_triage/decoder.py` normalize
decoder metadata. `Samples`, `Flow`, and `Transaction` in
`src/pcap_triage/analysis.py` aggregate facts. `Evidence`, `Finding`, and `Report`
in `src/pcap_triage/models.py` define the serialized output contract.

Change extraction in the decoder, thresholds and interpretations in the
analyzer, and presentation in `src/pcap_triage/render.py`. A new finding should
include observable counts, representative frames, actionable next checks, and
plausible alternatives. Do not turn an absent response into a proven outage.

`Analyzer.old_enough()` in `src/pcap_triage/analysis.py` compares captured
timestamps. It is not a sleep or a network probe. Missing-reply rules retain
low confidence after their threshold.

## Errors and partial results

`InputError` and `DecodeError` are defined in `src/pcap_triage/decoder.py`.
`main()` in `src/pcap_triage/cli.py` turns input/dependency/output failures into
exit `2`. `analyze()` in `src/pcap_triage/analysis.py` catches decoder failures
and preserves already-consumed evidence in an incomplete report, which leads
to exit `3`.

The analyzer closes its iterator in a `finally` block. The decoder's own cleanup
kills and reaps a still-running process, cancels/joins its timer, closes stdout,
and releases temporary configuration. Preserve this lifecycle when adding early
returns or resource limits.

## Bounded state and stable output

Thresholds and tracker bounds live in `src/pcap_triage/analysis.py`.
`Samples.add()` counts all tracked occurrences but stores at most five examples.
New tracker keys beyond a cap are omitted with an explicit limitation.

Tracking/packet limits make analysis incomplete. The separate 200-finding
display cap only adds a limitation and truncates the ranked list; it does not
by itself change completion status. Preserve this distinction in documentation
and tests.

`Analyzer.report()` sorts findings deterministically. Preserve rule identifiers
and the versioned report contract in `src/pcap_triage/models.py`; do not add
format-specific analysis.

## Safe text and files

`safe_text()` in `src/pcap_triage/render.py` strips ANSI sequences and replaces
Unicode control-category characters. Markdown escaping is an extra presentation
step, not an anonymization guarantee.

Output guards in `src/pcap_triage/cli.py` check both paths and the final opened
descriptor. Keep race, hardlink, symlink, and no-clobber protections when changing
file output. Never use customer captures in committed tests.

See [Testing](how-to-contribute--testing), [Data models](reference--data-models), and
[Security](security).
