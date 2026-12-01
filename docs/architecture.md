# Architecture

The runner generates one seeded event stream, writes identical events through
four independently configured loggers, verifies untouched baselines, and applies
four attacks to separate copies. It checks the actual transformations, verifies
each result, and reverifies untouched controls before reporting outcomes.

| Component | Module | Contributor / trust boundary |
|---|---|---|
| Event generation | `events.py` | Lucas; trusted synthetic input |
| JSONL schema and canonical bytes | `schema.py`, `serialization.py` | Shared contracts; Lucas serialization implementation |
| A–D loggers | `loggers.py` | Lucas; D integrates Ashton's checkpoint API; trusted |
| Persistent historical keys and anchors | `keyring.py`, `checkpoints.py` | Ashton, with integration corrections; trusted |
| Attacker-writable JSONL | Logger output | Untrusted storage |
| Storage-only transformations | `attacks.py` | Julian; never opens trusted stores |
| Verification | `verifier.py` | Julian; trusted mode/identity/store configuration |
| Experiment and CLI | `experiment.py`, `cli.py` | Julian and team integration |

```text
events -> logger -> JSONL log <- attack copies
             |
             +-> protected keys/checkpoints
                            |
log/copy + trusted configuration + stores -> verifier -> report
```

Separate directories represent the trust boundary in this prototype; real
isolation requires independent access controls. See [interfaces](interfaces.md)
for record formats and APIs and [threat model](threat-model.md) for assumptions.
