# queue-backlog-estimator

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check queue-backlog-estimator`. This repository is archived.

Review queue workload plans for backlog and worker-capacity risk.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `capacity-below-arrival` | high | Worker capacity appears below arrival rate | Increase workers, reduce arrival rate, or add backpressure |
| `missing-backlog-limit` | medium | Backlog limit is missing | Set queue depth alerts and discard policy |
| `missing-dlq` | low | Dead-letter queue is missing | Add DLQ handling for poisoned messages |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/queue-backlog-estimator.git
cd queue-backlog-estimator
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
arrival_rate: 500/min worker_capacity: 100/min max_backlog: unknown dlq: none
```

```bash
queue-backlog-estimator examples/sample.txt
```

```text
# queue-backlog-estimator report

Risk level: **high**
Risk score: `9`
Records scanned: `1`

## Findings

- **high** `capacity-below-arrival` in `line:1`: worker capacity appears below arrival rate
  Recommendation: Increase workers, reduce arrival rate, or add backpressure.
- **medium** `missing-backlog-limit` in `line:1`: backlog limit is missing
  Recommendation: Set queue depth alerts and discard policy.
- **low** `missing-dlq` in `line:1`: dead-letter queue is missing
  Recommendation: Add DLQ handling for poisoned messages.
```

A record that passes every check looks like this:

```text
arrival_rate 100/min worker_capacity 250/min max_backlog 1000 dlq enabled
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/queue_backlog_estimator/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
