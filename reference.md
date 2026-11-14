# Reference

Use these pages for exact declarations and contracts rather than diagnostic interpretation.

- [Configuration](reference--configuration): CLI arguments, decoder bounds, analyzer constants and exit codes.
- [Data models](reference--data-models): internal packet/summaries and the versioned report schema.
- [Dependencies](reference--dependencies): Python, tshark, build and development requirements.

The entry point is declared in `pyproject.toml` and implemented by `main()` in `src/pcap_triage/cli.py`. The shared report contract is `Report` in `src/pcap_triage/models.py`; there is no hosted API or separate formal export API.

For behavior, start with [features](features), [reporting](features--reporting) or [architecture](overview--architecture).
