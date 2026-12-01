# Reproduction and submission validation

## Clean installed-package evaluation

Requires Python >=3.10. On macOS/Linux, from the repository root:

```sh
python3 -m venv /tmp/itis6200-venv
/tmp/itis6200-venv/bin/python -m pip install ".[dev]"
/tmp/itis6200-venv/bin/python -m pip check
mkdir /tmp/itis6200-tests
cp tests/*.py /tmp/itis6200-tests/
cd /tmp
/tmp/itis6200-venv/bin/python -m pytest -q -rs --import-mode=importlib /tmp/itis6200-tests
/tmp/itis6200-venv/bin/tamperlog experiment --output-dir /tmp/itis6200-runs --event-count 50 --seed 42
```

Use fresh temporary paths if those already exist. Copying tests outside the
checkout avoids the project's pytest `pythonpath = ["src"]` setting and verifies
the non-editably installed package. Security keys remain random even with seed 42;
events and outcomes reproduce, but C/D tags and artifact hashes will differ.
Inspect the exported `results.json`: all four baselines must be `VALID`, each
with 50 records; all 16 results must have a valid 50-record `control_result`, an
applied attack, and the expected outcome in the [README](../README.md).

The CLI exports a report even when individual modes cannot run; exit code zero
alone is insufficient. Never publish `trusted/`, HMAC keys, or an entire keyed
run directory. Only a summary matrix and validation counts are retained here.

## Platform limits

Historical team validation on November 25 reported 485 passing tests on Ubuntu
and 482 passed / 3 failed on Windows: two symlink privilege failures and one POSIX
`0600` assertion. These remain disclosed rather than skipped or weakened.
Windows operators must provision ACL isolation separately. Checkpoint publication
requires same-directory hard links; unsupported filesystems fail explicitly.
Current submission measurements below apply only to the recorded environment.

## Submission measurement — 2026-12-01

Measured on macOS 26.6.2 arm64, Python 3.13.3, pytest 9.2.0:

- Fresh isolated virtual environment; non-editable wheel installation succeeded.
- `pip check`: no broken requirements. Streamlit absent; only the optional dev
  dependency remains. Installed module bytes matched the submission source.
- Full suite copied outside the checkout: **485 passed, 0 failed, 0 skipped**.
- Actual installed CLI experiment: **50 events, seed 42**, payroll export at
  sequence 25, checkpoint interval 1.
- All four untouched baselines valid with 50 records each.
- All 16 attacks applied, all 16 post-attack controls valid with 50 records each.
- Measured outcomes: 7 detections, 9 misses; no blocked/error/unverifiable cells.

| Attack | A | B | C | D |
|---|---|---|---|---|
| Modify | MISSED | MISSED | DETECTED | DETECTED |
| Delete | MISSED | MISSED | DETECTED | DETECTED |
| Reorder | MISSED | MISSED | DETECTED | DETECTED |
| Truncate | MISSED | MISSED | MISSED | DETECTED |

Security source and all tests were retained unchanged from the original baseline.
Local Markdown file references resolve. Generated trusted state remains outside
both submission repositories; no keys or complete keyed run directory is included.
The initial sandboxed dependency download was blocked by network restrictions;
the approved retry succeeded. No current-environment test limitation was observed.
Windows results above are historical and were not rerun for this submission.
