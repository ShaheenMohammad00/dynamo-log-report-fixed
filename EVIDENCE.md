# Harbor verification evidence

Generated with Harbor 0.18.0 on 2026-07-14.

## Passing verifier output

### `harbor run -p log-report -a oracle` — reward 1

```
  1/1 Mean: 1.000
┏━━━━━━━━┳━━━━━━━┓
┃ Reward ┃ Count ┃
┡━━━━━━━━╇━━━━━━━┩
│ 1.0    │     1 │
└────────┴───────┘
```

`reward.txt`:
```
1
```

`ctrf` summary:
```json
{"tests": 5, "passed": 5, "failed": 0, "skipped": 0}
```

### `harbor run -p log-report --agent nop` — reward 0

```
  1/1 Mean: 0.000
┏━━━━━━━━┳━━━━━━━┓
┃ Reward ┃ Count ┃
┡━━━━━━━━╇━━━━━━━┩
│ 0.0    │     1 │
└────────┴───────┘
```

`reward.txt`:
```
0
```

`ctrf` summary:
```json
{"tests": 5, "passed": 0, "failed": 5, "skipped": 0}
```

## Prove verifier catches a wrong solution

Temporary bug in `solution/solve.py` (oracle still runs `solve.sh` → `solve.py`):

```python
"total_requests": total + 1,  # intentional bug for verifier proof
```

Re-ran `harbor run -p log-report -a oracle`:

```
┏━━━━━━━━┳━━━━━━━┓
┃ Reward ┃ Count ┃
┡━━━━━━━━╇━━━━━━━┩
│ 0.0    │     1 │
└────────┴───────┘
```

`reward.txt`: `0`

`ctrf` summary: `{"tests": 5, "passed": 4, "failed": 1, "skipped": 0}`

Pytest failure:

```
FAILED test_criterion_3_total_requests_correct
AssertionError: total_requests: expected 6, got 7
```

Bug was reverted after this run; the committed `solve.py` is correct again.
