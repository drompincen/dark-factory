# The `cc` command line: verbs for every anchor concept

Date: 2026-12-08. Status: **Proposed, in review.** This file extends the CLI specification in design v0.4 (`command-center/DESIGN.md` §13) to every anchor concept in [`CONCEPTS.md`](CONCEPTS.md). It is a specification only, and this repository contains no program. The implementation is in Java (decided 2026-12-08), with domain and view types as sketched in [`SCHEMA.md`](SCHEMA.md).

## 1. Grammar and self-documentation

Every command has the form `cc <noun> <verb> [<id>] [--flags]`. Nouns are the anchor concepts and verbs are a small fixed set. The CLI documents itself from the same Java types that define the commands, so the help text cannot drift from the behaviour.

| Command | What it prints |
|---|---|
| `cc help` | Every noun with a one-line definition taken from CONCEPTS.md, grouped as in that file |
| `cc <noun> --help` | The noun's definition, its store, its fields with types, its relationships, its verbs, who may run each write verb, and two worked examples |
| `cc <noun> <verb> --help` | Arguments, flags, the view type returned, the requirement IDs it implements, and whether it reads or writes |
| `cc concepts [<noun>]` | The anchor concept entry, the same text as CONCEPTS.md |
| `cc schema <noun> [--json-schema]` | The field contract for the noun, or the generated JSON Schema of its view type |
| `cc whoami` | The role the session runs as, and the write verbs that role may use |

**Standard verbs**

| Verb | Kind | Meaning |
|---|---|---|
| `list` | Read | Rows of the noun, filtered by flags. Default output is a table; `--json` returns the view type. |
| `show <id>` | Read | One entry with its relationships, as of now or `--as-of <date>` (reference data is versioned, RD-02) |
| `history <id>` | Read | Every version of a reference-data entry, with the writer and authority of each |
| `tree <id>` | Read | The entry and everything that rolls up to it or from it |
| `search "<text>"` | Read | Text and meaning search where the noun is indexed |
| Domain verbs | Write | Named for the act, for example `accept`, `lease`, `resume`, `merge`. There is no generic `update`. |

**Rules for every write verb**

| Rule | Source |
|---|---|
| It goes through the single writer, which checks schema, size and the caller's write authority. A refused write prints the rule that refused it. | C-02, G-07 |
| It takes `--reason "<text>"`, which is recorded with the change. | G-01 |
| A change that only the manager may make takes `--quote <MSG-id>`, pointing to his own words. Without it, the writer refuses. | P-09, MX-06 |
| `--plan` shows what would change, and which records and views would be affected, without writing. | C-03 |
| It never deletes. Reference data is retired with `retire`. | RD-02 |

**Output and exit codes.** Human-readable tables by default, `--json` for the typed view (MX-09), `--as-of` for point-in-time reads. Every output starts with its data date (`dataAsOf`). Exit codes: 0 success, 2 refused by write authority, 3 failed validation, 4 not found, 5 stale data beyond threshold.

## 2. Intent

| Command | Kind | Who may write | Notes | IDs |
|---|---|---|---|---|
| `cc directive list [--rank] [--lead <id>]` | Read | | Ranked list with outcome status | I-01 |
| `cc directive show <DIR-id>` / `tree <DIR-id>` | Read | | `tree` shows objectives, missions and outcomes beneath it | M-10 |
| `cc directive set <DIR-id> --statement --rank --horizon --lead` | Write | Manager (`--quote`) | Creates a new version | I-01, P-09 |
| `cc directive confirm-candidate <JIRA-key>` | Write | Manager (`--quote`) | Turns an imported initiative into a directive | EX-03 |
| `cc directive retire <DIR-id>` | Write | Manager (`--quote`) | | RD-02 |
| `cc outcome list [--directive <id> \| --objective <id>]` | Read | | Baseline, latest, target, trend | RD-06 |
| `cc outcome define <parent-id> --metric --baseline --target --window --source --attribution` | Write | Manager for directives (`--quote`); manager accepts for objectives | Completeness is checked by the writer | RD-07, RD-08 |
| `cc outcome measure <OUT-id>` | Write | M2M agent, by code | Reads the source by the recorded rule and writes the dated value to Atlas | RD-09 |
| `cc outcome history <OUT-id>` | Read | | Measurements over time | RD-09 |
| `cc objective list [--lead] [--period] [--horizon long\|short]` | Read | | | I-02, EX-01 |
| `cc objective propose --directive --lead --horizon [--parent <OBJ-id>]` | Write | M2M agent or DS-CoS, recording a lead's proposal | Lands as proposed | I-02, P-13 |
| `cc objective accept <OBJ-id>` | Write | Manager, in M2M | Refused without a complete contributing outcome | RD-08 |
| `cc nn list` / `show <NN-id>` | Read | | State: holding, at risk or breached | I-04 |
| `cc nn set <NN-id> --statement --check` | Write | Manager (`--quote`) | | P-09 |

## 3. People and accountability

| Command | Kind | Who may write | Notes | IDs |
|---|---|---|---|---|
| `cc lead list` / `show <LEAD-id>` | Read | | Remits, objectives, members, leases | P-01 |
| `cc lead register --name --channel` | Write | Manager | | P-13 |
| `cc remit list` / `show <REM-id>` | Read | | Systems, missions, lead | P-01 |
| `cc remit assign <REM-id> --lead <id>` | Write | Manager | One lead per remit | P-01 |
| `cc member list [--lead] [--remit] [--unmapped]` | Read | | `--unmapped` lists aliases with no member | RS-01, RS-05 |
| `cc member show <MEM-id>` | Read | | Memberships and current work | RS-03 |
| `cc member add --name` / `join <MEM-id> --lead --remit [--primary]` / `leave` | Write | Manager | Versioned memberships | RS-01 |
| `cc member alias <MEM-id> --jira <name> \| --git <name-or-email>` | Write | Manager | Never guessed | RS-02 |
| `cc rights list [--lead]` / `cc rights set` | Read / Write | Manager (`--quote`) | | P-09 |

## 4. Work

| Command | Kind | Who may write | Notes | IDs |
|---|---|---|---|---|
| `cc mission list [--state active\|asleep\|merged\|closed] [--kind] [--mode] [--remit] [--objective] [--idle-days N]` | Read | | The mission board as a table | PF-01, MX-02 |
| `cc mission show <MIS-id>` | Read | | Signal record, sessions, owner dialog, evidence | MX-02 |
| `cc mission find "<request>"` | Read | | Runs resolution without acting: candidates, scores, conversations cited | PF-02, CV-03 |
| `cc mission create --objective --remit --kind --finish-line --purpose` | Write | Ops | Refused if `find` shows a strong match, unless `--despite <MIS-id>` with a reason | PF-02, MX-00 |
| `cc mission resume <MIS-id>` / `sleep <MIS-id>` | Write | Ops; owner for `sleep` | Resume starts the owner from its checkpoint | PF-04, PF-08 |
| `cc mission add <MIS-id> --request <MSG-id>` | Write | Ops | Adds a request to an active mission | PF-02 |
| `cc mission merge <MIS-id> --into <MIS-id>` / `split` | Write | Ops; lead's confirmation where roll-up changes | | PF-06, PF-07 |
| `cc mission close <MIS-id> --finish-line-met \| --retire` | Write | Ops, with lead confirmation for the last mission of an objective | | PF-06 |
| `cc mission mode <MIS-id> --watcher \| --delivery` | Write | Recorded remit lead decision | Hand-over steps per I-09 | I-08, I-09 |
| `cc sweep run [--scope weekly\|monthly]` / `cc sweep list` | Write / Read | Ops (weekly), DS-CoS (monthly) | Produces proposals, not changes | PF-05 |
| `cc journey list [--system] [--remit] [--lead] [--directive] [--mission]` / `show <J-id> [--version]` | Read | | From the Compass index; `show` gives stages, features, observed outcomes, scenarios and observations | I-07, JM-03 |
| `cc journey coverage [<J-id>] [--directive]` | Read | | Automated share of observed outcomes and scenarios, last full pass | JM-09 |
| `cc journey propose <J-id> --mission <MIS-id>` | Write (proposal) | Journey-change mission owner | Opens the new map version as a Compass change; stage leads confirm | JM-12 |
| `cc journey confirm <J-id> --stage <n> --lead <id> --source <ref>` | Write | Ops | Records a stage lead's confirmation received through their own channel (P-13) | JM-05 |
| `cc segment list` / `show <SEG-id>` | Read | | Shared runs of stages and the journeys using them | JM-01 |
| `cc scenario list [--journey] [--variant]` / `show <S-id>` | Read | | Visible scenarios only; holdout scenarios show as counts | JM-06 |
| `cc scenario run <S-id> --track <TT-id>` | Write (evidence) | Checker | Runs the scenario's automated observations; manual ones are listed as gaps | JM-07, JM-11 |
| `cc observation list [--journey] [--status manual\|assisted\|automated] [--system]` / `show <id>` | Read | | Method, interface, environments, last result | JM-07 |
| `cc observation link-test <J-id>/OO<n> --repo <id> --path <p> \| --test-id <id>` | Write | Ops | Registers a lead's own test by reference; never edits it | JM-08 |
| `cc system list` / `show <system>` | Read | | From the Compass system catalogue: interfaces, repositories, features; remit and lead from reference data | JM-13 |

## 5. Environments and release

| Command | Kind | Who may write | Notes | IDs |
|---|---|---|---|---|
| `cc track list` / `show <TT-id>` | Read | | Lessee, systems, state, idle days, inferred activity | TT-01, TT-06 |
| `cc track lease <TT-id> --lead <id> \| --mission <id> [--until]` | Write | Ops | Resets to baseline at lease start | TT-02 |
| `cc track release <TT-id>` / `cc track reallocate <TT-id> --to` | Write | Ops; manager decides conflicts | | TT-02, TT-06 |
| `cc activity list [--track] [--lead] [--min-confidence]` | Read | | Inferred, with basis and evidence | TT-04 |
| `cc activity explain <TT-id> <feature>` | Read | | Shows the evidence chain behind one inference | TT-04 |
| `cc track runbook [<section>]` | Read | | From Compass: topology, reset, seed data sets, deployment, stubs, observation adapters | JM-14 |
| `cc proof status <MIS-id>` | Read | | v0.4 | D§13 |
| `cc shot <MIS-id> <journey> <stage> <system>` | Write (evidence) | Checker | v0.4. Does not accept the work | D§13 |
| `cc evidence show <MIS-id>` | Read | | Acceptance stays with the remit lead | E-01 |

## 6. Sources and signals

| Command | Kind | Who may write | Notes | IDs |
|---|---|---|---|---|
| `cc source list [--lead]` / `register --lead --kind --locator` | Read / Write | Manager, on acceptance | | RD-01 |
| `cc repo list [--stale]` / `show <repo>` | Read | | Last sync, system, lead | RB-01, RB-03 |
| `cc repo register <repo> --system --lead --source` | Write | Manager | | RB-01 |
| `cc branch list [--repo] [--active-days N] [--track <TT-id>]` / `show` | Read | | Head, Jira links, merge state, deploy target | RB-01 |
| `cc sync run [--repo <repo>]` / `cc sync status` | Write / Read | Sync process; manager on demand | Read-only to the leads' repositories | RB-02, RB-05 |
| `cc ingest jira --file <extract> --lead <id>` | Write | Manager | Loads staging, then runs mapping | EX-02 |
| `cc ingest git --repo <repo> [--since]` | Write | Manager | For repositories the sync cannot reach | EX-02 |
| `cc jira map-rule set --lead --type <issue-type> --to <target>` | Write | Manager | Per-lead mapping rules | EX-03 |
| `cc link list [--unconfirmed]` / `confirm <link-id>` / `reject` | Read / Write | Manager | External links from Jira or git to reference data | EX-02 |
| `cc commit list [--untraced] [--system] [--member]` | Read | | Evidence only, never progress | EX-04 |
| `cc progress list [--lead] [--objective] [--class]` | Read | | Delivered, in progress, untraced | M-01 to M-03 |
| `cc signal show <MIS-id>` | Read | | The latest signal record | G-06 |

## 7. M2M, decisions and reports

| Command | Kind | Who may write | Notes | IDs |
|---|---|---|---|---|
| `cc commitment list [--lead] [--period]` / `record` | Read / Write | Manager, from the M2M meeting | | M-06 |
| `cc brief show <LEAD-id> [--period]` / `generate` | Read / Write | M2M agent | | M-06 |
| `cc decision list [--due] [--class]` / `show` | Read | | The decision log; `--due` is Decide today | M-07 |
| `cc decision record --class --statement --quote <MSG-id>` | Write | Manager | | MX-06 |
| `cc report weekly [--lead <id> \| --portfolio] [--publish]` | Read / Write | M2M agent; `--publish` writes to Atlas | | EX-05 |
| `cc report export <RPT-id> --format confluence\|jira\|markdown\|pdf [--out <path>]` | Write (record) | Manager | Records the export and its hash in Atlas; the file is for the manager to send | EX-07 |
| `cc report send <RPT-id> --to confluence:<page> \| jira:<issue>` | Write (external) | Manager only | Posts to the lead's registered target with scoped credentials; `--plan` previews | EX-07, P-13 |
| `cc report target set <LEAD-id> --confluence <page> \| --jira <issue>` | Write | Manager | Registers where a lead's reports go | EX-07 |
| `cc spotlight <LEAD-id>` | Read | | The lead spotlight views in DuckDB | EX-06 |
| `cc question queue` / `review` / `answer` / `escalate` / `ask` | As v0.4 | As v0.4 | Unchanged from design v0.4 | D§13 |
| `cc proposal list [--expiring <minutes>] [--needs-manager]` / `show <id>` / `disagree <id> --edit "<text>" \| --reject` | Read / Write | Manager for `disagree` | The answer queue on the CoS tab. Release on expiry is by code, never by this command | D§13, R-06 |

## 8. Dialogs, sessions and conversations

| Command | Kind | Who may write | Notes | IDs |
|---|---|---|---|---|
| `cc msg send cos\|ops\|m2m "<text>" [--file <path>]...` | Write | Manager | CoS tab dialog | MX-01 |
| `cc msg send m2m-tab "<text>"` | Write | Manager | M2M tab dialog | MX-01a |
| `cc msg send mission <MIS-id> "<text>" [--file <path>]` | Write | Manager | Wakes an asleep mission | MX-02, MX-04 |
| `cc msg thread cos\|ops\|m2m\|mission <MIS-id>` | Read | | The dialog as a typed thread | MX-09 |
| `cc file show <FIL-id> [--open]` | Read | | Summary by default; `--open` is a bounded request | MX-05 |
| `cc file promote <FIL-id> --to compass\|atlas\|refdata` | Write | Owner of the target | | MX-05 |
| `cc resolution show <RES-id>` | Read | | Candidates and evidence | PF-02 |
| `cc session list [--role] [--mission]` / `show` | Read | | | G-08 |
| `cc session start\|pause\|resume\|end <SES-id>` | Write | Lane manager only | Authority matrix in SESSIONS.md §3 | G-08 |
| `cc handover show <SES-id>` / `cc handover write` | Read / Write | Outgoing session | Read-back checked by code | SESSIONS.md §4 |
| `cc convo search "<text>" [--mission] [--objective] [--since]` | Read | | Summaries and pointers | CV-02 |
| `cc convo show <CNV-id> [--transcript]` | Read | | Transcript only on request | CV-04 |

## 9. Views

The v0.4 `cc tab <name>` commands become `cc view <name>`, and `cc tab` remains as an alias.

| Command | Returns (view type) | IDs |
|---|---|---|
| `cc view home` | `HomeView`: Decide today, Are we moving, Leads | M-07 |
| `cc view gps [--directive <id>] [--mission <id>]` | `GpsView`, read only | MX-08 |
| `cc view m2m [--lead <id>]` | `LeadView`, including the latest weekly report and its export actions | MX-01a, M-04, EX-07 |
| `cc view cos` | `CosView`: the answer queue with time left in each review window, decisions, escalations and the CoS dialog | MX-01, R-06 |
| `cc view board [--state asleep]` | `MissionBoardView` | MX-02 |
| `cc view ops` | Tracks, leases, sessions, sweeps | TT-06, PF-05 |

## 10. Worked examples

```
$ cc mission find "reduce settlement exceptions on transfers"
dataAsOf 2026-12-08T20:15Z  refData v412
MIS-142  asleep   quality  REM-03  score 0.86  cites CNV-2291, CNV-2304
MIS-201  closed   refactor REM-03  score 0.41
Suggested action: resume MIS-142   (cc mission resume MIS-142 --reason "...")

$ cc track list
TT1  LEAD-002  leased since 2026-10-01  idle 0d   3 features (high, medium, medium)
TT4  LEAD-007  leased since 2026-11-12  idle 9d   1 feature (low)   flagged: idle
TT9  —         available

$ cc directive set DIR-2027Q1-02 --rank 1 --reason "board priority"
refused (exit 2): directive changes need the manager's words; add --quote <MSG-id>
```

The output above is illustrative. The identifiers and figures are synthetic.
