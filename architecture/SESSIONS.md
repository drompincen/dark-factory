# Session lifecycle and handover protocol

Date: 2026-12-08. Status: **Settled** (David, 2026-12-08), except where a point is marked as an assumption. This file defines how agent sessions are started, paused, resumed, ended and handed over. The aim is that sessions can be compacted and distilled for continuity while keeping enough context to stay useful.

## 1. Why sessions rotate

A long-running agent session accumulates context until it is too large, too stale or too costly to use well. Each role therefore runs in sessions of bounded length. Continuity comes from the handover, not from keeping a session alive.

## 2. Rotation cadence

| Role | Default rotation | Also rotates when |
|---|---|---|
| DS-CoS | Monthly, after the M2M cycle | Context budget threshold reached |
| Ops | Weekly | Context budget threshold reached |
| M2M agent | Weekly, after the weekly progress run | Context budget threshold reached |
| Mission owner | At mission end, or at the context threshold | Paused for a long block, or reassigned |
| Builders | Daily, per mission | The task changes system, or the context threshold is reached |
| Checkers, scribes | At mission end, or at the context threshold | Assumption: same as builders when the mission runs for many days |
| Platform ops, comms | Assumption: weekly | Context budget threshold reached |
| Watcher (watcher-mode missions) | Assumption: weekly | Context budget threshold reached |

Cadences and thresholds are configurable (open decision O-08). A rotation is never skipped because a session "still has room". The cadence is the default, and the threshold forces an earlier rotation.

## 3. Lifecycle authority: who manages whose sessions

| Manager of the lane | Can create, pause, resume and end sessions of |
|---|---|
| Mission owner | Its own swimlane: the mission's builders, checkers and scribes, or its watcher in watcher mode |
| Ops | M2M agent, mission owners, DS-CoS |
| DS-CoS | Ops |
| Assumption: Ops | Platform ops, comms, and watchers on missions that have no mission owner |

Rules:

- **Within the swimlane only.** A mission owner manages sessions only for its own mission, within the session cap and budget for that mission. It cannot touch another mission's crew.
- **Mutual cover between CoS and Ops.** Ops manages DS-CoS sessions and the DS-CoS manages Ops sessions. Their rotations never fall in the same window. Before either rotates, the other must have finished its own handover and been running stably for a set period. This means neither handover happens while the other's successor is still reading in.
- **Lifecycle actions are records.** Create, pause, resume and end are typed records written through the single writer (C-02). They show who acted, on which session, why, and with which handover or checkpoint.
- **No self-termination without a handover.** A session may request its own end. It is ended only after its handover record has been accepted, or by its lane manager through the recovery path (§7).
- **Holdout isolation survives handover.** A holdout checker's handover is stored in the holdout service, never in the general delivery record. Only the next holdout checker reads it. The mission owner sees only that a handover happened.

## 4. The handover record

A handover is a typed record under the communication guardrails (G-07). It is distilled, not truncated. It has two tiers.

**Carry-forward tier (must read, capped):**

| Field | Content |
|---|---|
| Identity | Role, swimlane or mission, outgoing session ID, period covered |
| Purpose now | One or two lines on what this role is currently trying to achieve, traced to objectives |
| State | Where things stand, one line per open item, each with a pointer |
| Commitments and deadlines | What this role has promised and by when |
| Decisions needed | Open questions and escalations, each with its needed-by date |
| Decisions made this period | One line each, with a pointer to the decision record |
| Do-not-redo | Approaches tried and abandoned, one line each, with the reason |
| Risks | Current risks to NNs, budgets or deadlines |
| Next actions | The first three to five actions for the incoming session, in order |
| Read first | Up to five pointers to the records the incoming session should open first |

**Reference tier (pointers only, read on demand):** links to signal records, laps, briefs, decision log entries and Compass pages. No payloads.

**Where scratch goes:** working data that another session will need is written to the command center (P-12), never to local files or side branches; the handover points to it.

**What does not go in a handover:** durable knowledge. Lessons, principles and technical decisions go to Compass. Directives, commitments and progress go to Atlas. The handover carries only in-flight state and points to the rest. This keeps handovers small as the system ages.

**Size scales with role.** The cap on the carry-forward tier is larger for long-cadence, wide-scope roles and smaller for short-cadence, narrow ones. For example, DS-CoS (monthly) is greater than Ops or M2M (weekly), which is greater than mission owner, which is greater than builder (daily). The specific caps are open decision O-07. The cap must leave enough room for the next session to act without re-deriving the state. That is the "remain useful" test in §6.

## 5. The handover sequence

1. **Trigger.** The cadence or the context threshold fires. The lane manager schedules the rotation.
2. **Write.** The outgoing session writes the handover record. The single writer validates its schema and size, and rejects it back to the outgoing session if it fails.
3. **Start.** The lane manager creates the incoming session, which has the handover record and the role's standing instructions from Compass.
4. **Read-back.** The incoming session posts a read-back: the purpose, the top open items, the deadlines and the next actions, in its own words. A deterministic check compares the read-back with the handover record. Every commitment, deadline and decision needed must be present.
5. **Overlap.** Until the read-back passes, the outgoing session stays available to answer clarifying questions, which are themselves typed records. The overlap is short and bounded.
6. **End.** The lane manager ends the outgoing session. The handover, the read-back and the end are linked in the record.

**Pause and resume** use a **checkpoint**, which has the same schema as a handover but a smaller cap. The paused session's state is not kept live. On resume, a new session reads the checkpoint and posts a read-back, exactly as in a handover.

## 5a. Asleep missions

Most missions are asleep at any time (PF-01). An asleep mission has no live sessions. Its state is its latest checkpoint plus its entries in reference data.

| Step | Who | What happens |
|---|---|---|
| Sleep | Mission owner, or Ops if there is no owner | The crew writes its checkpoints; the owner writes the mission checkpoint; all crew sessions end; the state becomes asleep. |
| Resume | Ops, on a resolved request, a dependency, a source change or a sweep decision | Ops starts a mission owner session from the mission checkpoint. The owner posts a read-back, then restarts the crew it needs, each from its own checkpoint. |
| Merge | DS-CoS or Ops proposes; decided under PF-04 and PF-06 | The survivor's owner writes a merged checkpoint that takes in the absorbed missions' open items, finish-line criteria, do-not-redo entries and risks. Absorbed missions are marked merged; they are not woken. |
| Close | As for merge | A final checkpoint is kept as the closing record. |

When a session ends, hands over or is checkpointed, the conversation is ingested (CV-01), except for holdout checker sessions. Resuming never replays an old session. It always starts a fresh session from the checkpoint, as for a handover.

## 6. Measuring continuity

The command center measures, for each role:

- **Re-ask rate.** Questions the incoming session asks that the handover already answered. A high rate means the handover was too thin.
- **Redo rate.** Work repeated that was on the do-not-redo list or already done.
- **Time to first useful action** after the handover.
- **Handover size** against the cap, and the rejection rate.
- **Missed commitments** that fall across a handover boundary.

These figures appear on the Ops tab. Ops uses them to tune the caps within the limits David sets.

## 7. Recovery when a session dies without a handover

If a session ends abnormally, its lane manager builds a **degraded handover**. The sources are the scribe signal records, the delivery record, Atlas, and the role's last checkpoint. The record is flagged as degraded. The incoming session posts a read-back as usual, and the gap is reported to the DS-CoS, or to Ops if the session that died was the DS-CoS. A degraded handover is never presented as a normal one.

## 8. Required in the deliverables

- **PRINCIPLES.md:** at least one principle on continuity through distilled handover rather than long-lived sessions, and one on keeping durable knowledge out of handovers.
- **HLD.md:** a session manager component, or the responsibility assigned to an existing container. It must include:
  - the handover, checkpoint and read-back schemas;
  - the lifecycle authority matrix enforced by the single writer;
  - the CoS–Ops mutual-cover rule;
  - holdout handover isolation;
  - the recovery path;
  - flow (j): a weekly Ops rotation handed over to its successor, including the read-back check;
  - flow (k): a builder's daily rotation within a mission;
  - flows (p) and (q) in BRIEF.md: request resolution against asleep missions, and the consolidation sweep with a merge.
