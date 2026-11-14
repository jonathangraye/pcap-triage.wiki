# Reporting
Active contributors: jonathan

Purpose: Describe how one ranked report becomes terminal, JSON, or Markdown output while preserving evidence, uncertainty, and file-safety boundaries.

## One report, three views

`Report`, `Finding`, and immutable `Evidence` in `src/pcap_triage/models.py` form the shared dataclass contract. `Report.to_dict()` recursively serializes it; the schema version is `1.0`. See [data models](reference--data-models) for the full field reference rather than treating a renderer as the schema.

`Analyzer.report()` in `src/pcap_triage/analysis.py` combines protocol and capture-quality findings, attaches limitations, and sorts by severity, confidence, rule identifier, endpoints, then first evidence frame. Severity order is critical, warning, info; confidence order is high, medium, low. Current rules emit warning or info. The report retains at most 200 ranked findings and describes omitted findings without independently making analysis incomplete.

A finding separates what was observed from its possible meaning, next checks, and alternative explanations. Its `count` is the total tracked occurrences, not the length of its evidence list: at most five representative frame/time pairs are retained. Evidence times are capture-relative seconds.

Summaries are deliberately generic: zero decoded packets means diagnosis is impossible; no findings means “No supported issues detected.” Other reports summarize retained finding and warning counts, not confirmed root causes. Decoder errors and analysis caps prefix the summary with “Analysis incomplete.”

## Rendering and privacy

`render()` in `src/pcap_triage/render.py` starts from the same cleaned dictionary for all formats:

- Terminal output shows summary, capture, status, counts, findings, evidence, next checks, alternatives, metrics, and limitations.
- JSON emits the shared structure with indentation, ASCII escaping, and non-finite numbers disallowed.
- Markdown presents the same information with headings and additional text escaping.

`safe_text()` removes ANSI escape sequences and replaces Unicode control-category characters with spaces. Recursive `clean()` sanitizes strings and dictionary keys. `markdown_text()` additionally escapes HTML-sensitive characters and Markdown punctuation.

This is display safety, not anonymization. No full raw payloads or DNS names enter the report model, but endpoint metadata, frame references, and the capture **basename** remain customer-sensitive. See [security](security).

## Guarded output and extension points

`main()` and `check_output()` in `src/pcap_triage/cli.py` choose stdout or `--output`. Existing files require `--force`; symlink destinations and paths/hardlinks to the capture are rejected. Final descriptor checks require a regular file distinct from the opened capture before truncation. New output files are requested with mode `0600`; exclusive creation without force prevents a late-arriving file from being overwritten.

Change diagnostic content in analysis, schema in models, presentation in render, and filesystem handling in CLI. Preserve shared semantics and escaping across formats. Consult [configuration](reference--configuration) for flags and exit codes, and [By the numbers](by-the-numbers) for shared-code statistics.

## Key source files

| Repository-root path | Role |
| --- | --- |
| `src/pcap_triage/models.py` | Versioned report contract |
| `src/pcap_triage/analysis.py` | Ranking, summaries, evidence and finding bounds |
| `src/pcap_triage/render.py` | Three formats and text sanitization |
| `src/pcap_triage/cli.py` | Output lifecycle and descriptor guards |
| `tests/test_decoder_cli.py` | Format consistency, escaping, overwrite and link protection |
