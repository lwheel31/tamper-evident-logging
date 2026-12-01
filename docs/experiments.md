# Experiment methodology

The experiment uses real key/checkpoint persistence for C/D, with no fallback
keys or mocked production results. See [validation](reproduction.md) for measured results.

## Running

With the project installed, use:

```sh
tamperlog experiment --output-dir /tmp/tamperlog-experiments --event-count 50 --seed 42
```

From a checkout without the console script installed, the equivalent command is:

```sh
PYTHONPATH=src python3 -m tamperlog.cli experiment --output-dir /tmp/tamperlog-experiments --event-count 50 --seed 42
```

Defaults are 50 events, seed 42, and `experiment-results` as the output container.
Counts must be integers >= 4. Each invocation creates a fresh private `run-*`
directory; existing runs and files are never reused or overwritten. CLI exit code
zero means a report was produced, not that every cell ran or every attack failed.
Invalid arguments or failures preventing report export produce a nonzero exit.

The Python entry point is
`run_experiment(*, output_dir=Path("experiment-results"), event_count=50, seed=42)`;
it returns the same dictionary exported as `results.json`. Its original
no-argument invocation remains supported.

## Method

1. Generate the event stream once and save `events.json`. Find the unique
   `DATA_EXPORT` of `payroll.db`; do not infer targets from altered log metadata.
2. Write identical event content through the four loggers. Mode and expected
   identity (`experiment-A` through `experiment-D`) come from runner configuration.
   C/D generate keys through `keyring.generate_key`, and D uses interval 1.
3. Verify each untouched log and check its content and record count against the
   configured stream. An invalid/unavailable baseline blocks that mode's attacks.
4. Start every attack from a byte-identical copy of the original in its own
   directory. Check the actual output against the requested content/order changes.
   Preserve and hash the original, input copy, intermediate, and final artifacts.
5. Verify the final attack artifact using its configured mode. Reverify the
   untouched control afterward. Check D's trusted checkpoint snapshot for changes.
   Failed controls or changed evidence invalidate attribution of detection.

| Attack | Controlled transformation |
|---|---|
| Modify | Replace the export's filename with `reports/q3.xlsx`; retain other details. |
| Delete | Remove the payroll export record. |
| Reorder | Swap the export with the following event. The export remains present. |
| Truncate | Keep only records before the payroll export, removing it and the tail. |

For A, deletion/reordering includes explicit sequence repair. For B, every attack
includes public sequence/link/tag reconstruction. C/D retain original HMAC tags
and sequence labels, and the runner does not update trusted checkpoints after
baseline generation. These are attacker strategies, not four identical byte edits.
A `MISSED` reordering means the altered chronology passed verification; it does
not mean the payroll export disappeared.

## Outcome definitions

| Outcome | Evidence required |
|---|---|
| `DETECTED` | Requested attack completed, verifier returned invalid, and untouched control/evidence checks passed. |
| `MISSED` | Requested attack completed, verifier accepted it, and untouched control/evidence checks passed. |
| `CANNOT_VERIFY` | Verification/trusted snapshot data is unavailable, or the untouched control no longer establishes a valid comparison. |
| `BLOCKED` | No eligible baseline or other required prerequisite; attack verification was not attempted. |
| `ERROR` | Unexpected execution/I/O/protocol failure, incorrect attack effect, or altered source/checkpoint evidence. |

Initial baselines separately report `VALID`, `INVALID`, `BLOCKED`,
`CANNOT_VERIFY`, or `ERROR`. Raw verifier results remain in JSON even if a later
control check invalidates scoring. `first_bad_seq` records the attacked verifier's
reported position, or null when none was reported. Missing/unimplemented dependencies
are never counted as successful detection. Arbitrary runtime exceptions are
`ERROR`, not automatically dependency failures.
