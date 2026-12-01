# Threat Model

**Attacker:** has compromised the log storage account.

| Attacker CAN | Attacker CANNOT |
|---|---|
| Read the log file | Read the HMAC keys |
| Modify entries | Modify trusted checkpoints |
| Delete entries | Control the trusted logger |
| Reorder entries | Change the verifier |
| Truncate the log | |
| Rewrite the whole file | |

**Required trust boundary:** the storage attacker must not have access to keys
or write access to checkpoints. This prototype uses separate directories; the
operator must establish the required isolation with access controls.

**Goal:** hide an unauthorized `payroll.db` export.

**Out of scope:** stolen HMAC key; full admin compromise (logger, verifier, or vault).

**Honest limits:** cannot detect events that were never logged; does not hide log
contents; assumes no attacker action between a log write and its checkpoint.

Mode D additionally requires a complete, current, stable checkpoint set and an
independently supplied expected log identity. Matching stale log/checkpoint
prefixes can pass; the format has no separate trusted freshness marker. Directory
separation in this prototype does not establish separate credentials. POSIX
creation modes do not enforce Windows ACLs, and existing directories retain their
permissions. Provision the trusted stores with independent access controls.

Immutable checkpoint publication prevents conflicting concurrent publication; it does not add store snapshot
locking, multiwriter logger support, or a transaction spanning log and checkpoint.
File flushing/publication is not a power-loss durability guarantee for directory
entries; abrupt termination may leave temporary files or incomplete key creation.
