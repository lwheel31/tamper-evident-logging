# Tamper-Evident Logging — ITIS 6200 code submission

A command-line experiment comparing four logging mechanisms against an attacker
who controls stored logs. This is an academic prototype using synthetic events.

This independent submission derives from the original team project,
[lwheel31/tamper-evident-logging](https://github.com/lwheel31/tamper-evident-logging),
at commit `3609293a67dc7f9ca2cd522487e5965cb623f483`. The original presentation
repository is preserved. Contributors: Lucas Wheeler (events, serialization,
Modes A–C and D append integration), Ashton (key and checkpoint persistence), and
Julian Roberts (verification, attacks, experiments, CLI integration, testing and
integration review), with shared contracts and team review. Existing author
metadata and module ownership are retained.

## System and threat model

One deterministic event stream is written as JSONL in each mode. The storage-only
attacker can read, modify, delete, reorder, truncate, or rewrite log files, but
cannot read HMAC keys, alter trusted checkpoints, or control logger/verifier code.
The experiment targets a synthetic unauthorized `payroll.db` export. Verifier
mode, store paths, and Mode D's expected identity come from trusted configuration.

| Mode | Implementation | Guarantee under this attacker model |
|---|---|---|
| A: plaintext | Validate schema, identity consistency and consecutive zero-based sequence numbers. | No cryptographic integrity; plausible edits and sequence repair pass. |
| B: SHA-256 chain | Hash canonical record bytes including the previous tag, starting from 64 zeroes. | Detects unrepaired changes; an attacker can rebuild the entire public chain. |
| C: HMAC chain | HMAC-SHA256 over the same fields, including historical key ID; compare tags with `hmac.compare_digest`. | Detects the tested content/order changes; an authentic prefix still passes. |
| D: HMAC plus checkpoints | C plus a protected `(log_id, seq, tag)` checkpoint for every record and independently expected identity. | Detects all four tested attacks with a complete, current, protected checkpoint set. |

Canonical JSON covers `log_id`, `seq`, `timestamp`, `event_type`, `details`,
`key_id`, and `prev_tag`, excluding `tag`. Keys are sorted, separators fixed,
non-ASCII escaped, and bytes UTF-8 encoded; signed payloads reject floats and
non-string object keys. C/D persist fresh 32-byte random keys, retain historical
keys during rotation, and load each record's historical key. D uses checkpoint
interval **1**. Strict verification rejects malformed or ambiguous records.
See [architecture](docs/architecture.md), [interfaces](docs/interfaces.md), and
[threat model](docs/threat-model.md) for detailed contracts.

## Install and evaluate

Requires Python **3.10 or newer** and a filesystem supporting same-directory
hard links for immutable checkpoint publication. Runtime code uses only Python's
standard library; `pytest` is the development dependency. No graphical interface
or Streamlit installation is required.

From the root of this repository on macOS/Linux:

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -e ".[dev]"
python -m pip check
python -m pytest -q -rs
tamperlog experiment --output-dir /tmp/tamperlog-itis6200-runs --event-count 50 --seed 42
```

On Windows, create the environment with `py -m venv .venv`, activate with
`.venv\Scripts\Activate.ps1`, and choose an output directory outside the checkout.
Historical Windows test limitations are described in [reproduction](docs/reproduction.md).
For a clean, non-editable installation tested outside the source tree, follow
that reproduction guide. `tamperlog --help` and `tamperlog experiment --help`
show the available CLI. `experiment` is the only implemented subcommand;
individual operations are available as Python APIs.

Each invocation creates a fresh private `run-*` directory. It exports
`events.json`, original and attacked JSONL files, `results.json`, and `matrix.md`.
It also creates private `trusted/` state for C/D. **Never commit HMAC key files,
trusted stores, or complete keyed experiment directories.** Default
`experiment-results/` output and trusted-state paths are ignored. Keep custom
output paths outside the repository. Only reviewed, nonsecret summaries belong
in the submission.

## Attacks, controls and expected results

Every attack starts from a separate byte-identical original. With 50 events and
seed 42, the payroll export has zero-based sequence **25**.

| Attack | Applied transformation |
|---|---|
| Modify | Change the export filename to `reports/q3.xlsx`, retaining other details. |
| Delete | Remove the payroll export record. |
| Reorder | Swap the export and the following event; the export remains present. |
| Truncate | Retain only records before the export, removing it and the tail. |

A repairs sequences after delete/reorder. B rebuilds sequences, previous links,
and public hashes after every attack. C/D retain original authentication data;
attacks never access keys or checkpoints. These are explicit evasion strategies,
not identical byte edits across all modes. Full-log fabrication is an unimplemented
extra API and is not one of the four experiments.

| Attack | A | B | C | D |
|---|---|---|---|---|
| Modify | MISSED | MISSED | DETECTED | DETECTED |
| Delete | MISSED | MISSED | DETECTED | DETECTED |
| Reorder | MISSED | MISSED | DETECTED | DETECTED |
| Truncate | MISSED | MISSED | MISSED | DETECTED |

This is the expected matrix; [validation](docs/reproduction.md) records actual
submission measurements. All four untouched baselines must verify 50 records.
Each of the 16 cases also reverifies its untouched control, checks unchanged
source evidence and, for D, unchanged checkpoint snapshots.

`DETECTED` means the requested attack executed and the verifier rejected the
result with valid controls. `MISSED` means it accepted the attacked artifact
with valid controls; for reorder, this means altered chronology passed, not
that the export disappeared. `CANNOT_VERIFY`, `BLOCKED`, and `ERROR` are not
detections. CLI exit code zero means a report was exported; inspect the report
for valid baselines, controls, and outcomes. See [methodology](docs/experiments.md).

## Assumptions and limitations

Keys and checkpoints must be protected by independent access controls; separate
prototype directories alone do not provide that boundary. Assume stable captured
artifacts, complete/current trusted stores, and no attacker action between a log
write and checkpoint publication. Matching stale log/checkpoint prefixes can
pass if the trusted store is rolled back. No independent freshness marker, store
snapshot locking, multiwriter logger support, or atomic log/checkpoint transaction
is implemented. POSIX file modes do not establish Windows ACL protection.

The system does not provide confidentiality, HMAC nonrepudiation, or evidence of
events never logged. A/B/C accept an existing empty file; D has no trusted empty
history marker and fails closed. C permits valid prefixes and replay of signed
logs. Timestamp syntax does not establish event truth or chronology. There are
no explicit resource limits, and crash/power-loss durability is not guaranteed.

## AI disclosure

AI tools assisted implementation, tests, integration review, documentation, and
the original presentation under student direction. This cleanup also used OpenAI
Codex for repository preparation and validation. Historical tool/operator records
and the scope of removed presentation work remain in [AI usage](docs/ai-usage.md).
The team remains responsible for understanding and explaining the implementation
and its security claims.
