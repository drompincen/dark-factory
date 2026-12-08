# Hardening the model: JSON, Python or Java

Date: 2026-12-08. Status: **Decided: Java** (David, 2026-12-08), chosen for strong typing, with JVM start-up cost accepted; the high-level design stays language-neutral. The rest of this note, written before the decision, is kept as the record. Sample contracts: [`architecture/SCHEMA.md`](../architecture/SCHEMA.md).

Original status: **Proposal** for the owner's decision. It answers the owner's question of whether to harden the command center model in JSON, Python or Java, with a CLI on top for listing leads, missions, directives and the rest. The conceptual model it hardens is shown in [`data-model.html`](../data-model.html).

## Recommendation

Write the schema first and build the CLI in Python.

1. **Schema as the source of truth, in two text forms.**
   - **DuckDB DDL** for the stored entities: the tables, keys, foreign keys, enumerations (mission kind, mode and state) and effective dating (RD-02). Reference data and the command center store already run on DuckDB (P-12), so the schema should be expressed in the store's own language. It should not be a second model that has to be kept in step with it.
   - **JSON Schema** for the typed records that move between sessions: signal record, handover, checkpoint, message, file drop, resolution, progress item and outcome measurement. The single writer validates every record against these schemas and rejects anything oversized or malformed (G-07).
2. **A Python CLI over the schema.** It has one command per noun, with `list`, `show` and the write verbs the roles allow. The record models are generated from the JSON Schema, so validation is never written twice.
3. **Java only if the command center becomes a multi-user, long-running service in a JVM estate.** P-13 makes it a single-user tool, so this does not apply today.

JSON alone is not an option, because JSON is a format and not a means of enforcement. It can describe the records, but it cannot enforce keys, roll-ups or write authority, and it provides no CLI.

## Comparison

| Criterion | JSON files only | Python | Java |
|---|---|---|---|
| Enforces relationships and keys | No. Relationships are conventions. | Yes, through the DuckDB constraints and the writer | Yes, through the DuckDB constraints and the writer |
| Fit with DuckDB | Not applicable | Native in-process client; DuckDB's most used binding | JDBC driver; works, but with more ceremony |
| Time to a working `list` and `show` CLI | Not applicable | Short | Longer, with more scaffolding |
| Use by agent sessions | Agents edit files directly, which bypasses the writer | Agents call `cc`; the output is easy to read and to pipe | Agents call `cc`; JVM start-up cost on each call |
| Typing and refactoring safety | None | Adequate with generated models and a type checker | Strong |
| Operational fit | No service | Single user, in-process, small footprint | Better suited to a shared, long-running service |

## One constraint the design must respect

DuckDB allows one process to write to a database file at a time. Other processes can only open it read-only. This fits the single writer (C-02), but it fixes the shape of the design. Every write from every session must go through one writer process, either the CLI service or a small daemon that the CLI calls. Sessions must never open the database file for writing themselves. Reads, such as `list`, `show` and search, can open the file read-only.

## Proposed command surface

The entries below are illustrative. The final names belong in the HLD.

| Noun | Read | Write (role that may write) |
|---|---|---|
| `directive` | `list`, `show <id>`, `tree <id>` (objectives, missions, outcome) | `set` (manager only, quoting his message, MX-06) |
| `objective` | `list --lead --period`, `show` | `accept` (manager, in M2M) |
| `outcome` | `list --directive\|--objective`, `show`, `history` | `define` (manager); `measure` (M2M agent, by code) |
| `lead`, `remit`, `system`, `source` | `list`, `show` | `register` (on the manager's acceptance) |
| `mission` | `list --state asleep --remit --objective`, `show`, `board` | `create`, `resume`, `merge`, `close`, `sleep` (Ops, MX-00) |
| `session` | `list --mission --role`, `show` | `start`, `pause`, `end` (lane manager) |
| `convo` | `search "<text>" --mission --objective` | Ingested by code only |
| `msg` | `thread cos\|ops\|m2m\|mission <id>` | `send` (manager), `--file` |
| `gps`, `m2m` | Directive and NN status; lead status | None |

## Where the code should live

This repository holds documents only, and its conventions exclude executable scripts. I propose a separate command center repository holding the DDL, the JSON Schemas and the Python CLI. This repository would keep the conceptual model and the requirements, and Compass would record the technology decision (P-07). The owner decides.

## Sequence

1. Agree the conceptual model ([`data-model.html`](../data-model.html)).
2. Write the DDL and the JSON Schemas, then load a small, synthetic reference data set.
3. Build the read-only CLI (`list`, `show`, `tree`, `search`), which is enough to list leads, missions and directives.
4. Add writes through the single writer, with validation and write authority by role.
5. Build the dialogs, the mission board and the tabs on top of the same commands.
