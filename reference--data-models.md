# Data models

Internal packet facts feed bounded summaries. Only the versioned report dataclasses form the shared serialized contract used by terminal, JSON and Markdown output.

## Internal packet and summaries

`Packet` in `src/pcap_triage/decoder.py` is a frozen dataclass with `frame: int`, `time: float`, normalized `src: str` and `dst: str` (empty if absent), and `fields: dict[str, str]`. The dictionary retains raw selected tshark field strings, not payload bytes or arbitrary dissector fields.

`Packet.n(key, default=0)` parses the first numeric occurrence, including hexadecimal and boolean spellings; `Packet.has(key)` tests a nonempty field; `Packet.values(key)` parses all comma-separated numeric occurrences into a tuple. `parse_packet()` in `src/pcap_triage/decoder.py` validates field count, finite relative time, positive frame number and IP addresses. These internal accessors do not turn every raw field into a separately validated schema property.

The mutable summaries in `src/pcap_triage/analysis.py` are not serialized:

| Class | State |
| --- | --- |
| `Samples` | `count`, `examples: list[Evidence]`, nullable `first_time`, `last_time`. Counts all matched observations but retains only the first five example frames in consumption order. |
| `Flow` | `endpoints`, sender `directions`, `packets`, `data_packets`, nullable `syn_sender`; sample groups `syn`, `resets`, `retransmits`, `zero_windows`, `hello`, `fatal`; booleans `syn_ack`, `peer_after_syn`, `server_hello`; numeric `alert_codes` set. |
| `Transaction` | `endpoints`, `requests: Samples`, `progressed: bool`. Used for outstanding DNS and DHCP progress summaries. |

`Analyzer` in `src/pcap_triage/analysis.py` owns these maps and capture-wide quality counters. Tracking limits are described in [configuration](reference--configuration); matching and protocol interpretation belong to the [feature pages](features).

## Serialized contract

`Evidence`, `Finding` and `Report` in `src/pcap_triage/models.py` are dataclasses. `Report.to_dict()` recursively uses `dataclasses.asdict()`; it does not perform rendering sanitation or enforce enum types.

### Evidence

| Field | Type | Meaning |
| --- | --- | --- |
| `frame` | integer | Original capture frame reference, starting at one. |
| `time_seconds` | float | tshark's capture-relative timestamp, not an epoch timestamp. |

Each finding contains at most five representative evidence entries, not all matching frames. For example, six matching observations can produce `count: 6` and five entries such as `{"frame": 1, "time_seconds": 0.0}` through `{"frame": 5, "time_seconds": 4.0}`. Counts describe rule observations, not necessarily unique network incidents.

### Finding

| Field | Type / contract |
| --- | --- |
| `rule` | String identifier such as `tcp.reset` or `dns.error_response`. |
| `severity` | String; current rules emit `warning` or `info`. The ordering map also recognizes `critical`. |
| `confidence` | String: `high`, `medium` or `low` in current rules. |
| `title`, `observed`, `meaning` | Strings separating the label, directly observed behavior and possible interpretation. |
| `endpoints` | List of strings: address/port pairs, a server address or DHCP client identifier; empty for capture-wide findings. IPv6 address/port pairs use brackets. |
| `count` | Integer number of observations represented by the sample group. |
| `evidence` | List of `Evidence` objects, serialized as dictionaries. |
| `next_checks`, `alternatives` | Lists of actionable-check and alternative-explanation strings. |
| `metrics` | Generic `dict[str, int \| float]`, default `{}`; no separate typed metrics model. Current examples are `rcode`, `data_packets` and `retransmission_fraction`. |

### Report

| Field | Type / contract |
| --- | --- |
| `schema_version` | String, currently `"1.0"`. |
| `capture` | String; CLI supplies the capture basename, not its parent path. |
| `status` | String: `complete` or `incomplete`. |
| `summary` | Human-readable result string, not a stable machine classification. |
| `packet_count` | Integer packets consumed into analysis, possibly partial. |
| `duration_seconds` | Float: maximum minus minimum consumed relative timestamp, rounded to six decimals; zero for no packets. Not wall-clock runtime. |
| `findings` | Ranked list of `Finding` dictionaries. |
| `limitations` | List of baseline caveats and applicable quality, error or limit messages. |

## Ordering, completeness and rendering

`Analyzer.report()` in `src/pcap_triage/analysis.py` sorts by severity (`critical`, `warning`, `info`), confidence (`high`, `medium`, `low`), rule, endpoint tuple and first evidence frame. It retains the first 200 ranked findings and reports how many were omitted.

Decoder errors and exceeded tracking/packet limits make status `incomplete`. The report-only 200-finding cap does not. Empty captures, truncated/malformed observations, timestamp disorder and the one-direction visibility caveat do not alone change status. Thus `complete` describes processing, not healthy traffic.

`render()` in `src/pcap_triage/render.py` sanitizes a dictionary copy for all formats, removes terminal controls, escapes Markdown/HTML syntax, and emits JSON with ASCII escaping and nonfinite numbers disallowed. Raw `to_dict()` strings and rendered JSON can therefore differ. See [reporting](features--reporting) and [security](security).
