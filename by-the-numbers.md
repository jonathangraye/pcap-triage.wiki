# By the numbers

Data collected on **2026-11-14**, at commit `26d6045` on `main`. These numbers
describe the 20 tracked files before wiki generation, excluding this wiki,
ignored examples, virtual environments, caches, and generated install metadata.

## Size

Physical lines include comments and blank lines; they are not a statement about
executable-code volume or test coverage.

| Language or format | Files | Physical lines |
| --- | ---: | ---: |
| Python | 15 | 1,811 |
| Markdown | 3 | 263 |
| TOML | 1 | 29 |
| Git ignore rules | 1 | 9 |
| Total | 20 | 2,112 |

```mermaid
xychart-beta horizontal
    title "Tracked physical lines"
    x-axis [Python, Markdown, TOML, Ignore]
    y-axis "Lines" 0 --> 1900
    bar [1811, 263, 29, 9]
```

`src/pcap_triage/` contains seven runtime files and 910 lines. `tests/` contains
eight files and 901 lines, including three `test_*` modules totaling 609 lines
and five fixture/helper/package files totaling 292 lines. The shared
test-and-helper/runtime line ratio is **0.99**, or **0.67** counting only the
three test modules. Neither ratio measures behavioral coverage.

The root has three documentation files, `AGENTS.md`, `README.md`, and
`BENCHMARKS.md`, plus `pyproject.toml` and `.gitignore`. There is one application
package, not a monorepo.

## Activity

Git history contains one commit: `26d6045`, “Add local packet capture triage CLI,”
dated **2026-11-14**. There are no later changes to compare.

| Period | Recorded commits |
| --- | ---: |
| Week of 2026-11-09 | 1 |
| November 2026 | 1 |
| Last 90 days at collection | 1 |

Every tracked file was introduced in that commit. This is an initial import,
not evidence of a sustained churn hotspot or activity trend.

| Largest introduced files | Added physical lines | Changes after introduction |
| --- | ---: | ---: |
| `src/pcap_triage/analysis.py` | 480 | 0 |
| `tests/test_decoder_cli.py` | 278 | 0 |
| `tests/test_analysis.py` | 229 | 0 |
| `src/pcap_triage/decoder.py` | 218 | 0 |
| `README.md` | 176 | 0 |

## Bot-attributed commits

One of one commits (**100%**) contains a `Co-authored-by` trailer identifying
`factory-droid[bot]`. The numerator counts commits with a bot co-author trailer,
not lines written by a bot. This is a lower bound on AI-assisted work: inline
tools can leave no Git attribution. No contributor rankings are included.

## Complexity

| Group | Files | Average physical lines per file |
| --- | ---: | ---: |
| Runtime package | 7 | 130.0 |
| Tests and helpers | 8 | 112.6 |
| Root documentation/configuration | 5 | 60.2 |

Static inspection of relative imports finds a deepest chain of four modules:
`src/pcap_triage/__main__.py` → `src/pcap_triage/cli.py` →
`src/pcap_triage/analysis.py` → `src/pcap_triage/decoder.py`.
This counts module edges, not runtime stack depth or standard-library imports.

There are 29 top-level public-named class/function definitions: 11 in
`src/pcap_triage/decoder.py`, seven in `src/pcap_triage/analysis.py`, four each in
`src/pcap_triage/cli.py` and `src/pcap_triage/render.py`, and three in
`src/pcap_triage/models.py`. “Public-named” means no leading underscore; the
package has no formal `__all__` export contract, and imported names/constants
are excluded from this count.

`pyproject.toml` declares zero runtime Python dependency packages, one build
requirement, and four development dependency declarations. tshark is a separate
external runtime executable. See [Dependencies](reference--dependencies).

See [Architecture](overview--architecture) for boundaries and
[Lore](lore) for the limited history behind the snapshot.
