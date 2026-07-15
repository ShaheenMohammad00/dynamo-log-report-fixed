# dynamo/log-report — repaired Terminal-Bench 2 (Harbor) task

Fixed task for Project Dynamo "Fix the Broken Terminal-Bench Task".

## Layout

```
log-report/
├── task.toml
├── instruction.md
├── environment/
│   ├── Dockerfile          # digest-pinned; no leaked solution
│   └── access.log
├── solution/
│   ├── solve.sh
│   └── solve.py
└── tests/
    ├── test.sh             # writes /logs/verifier/reward.txt + ctrf.json
    └── test_outputs.py     # 5 value checks ↔ instruction criteria
```

## Verify locally

Requires Docker + Harbor:

```bash
pip install harbor
harbor run -p log-report -a oracle      # expect reward 1.0
harbor run -p log-report --agent nop    # expect reward 0.0
```

Paste `reward.txt` and ctrf summaries from those runs into the assessment form.
