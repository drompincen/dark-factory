# Sample schema contracts: command center and delivery system

Date: 2026-12-08. Status: **Sample, for review.** These contracts are a starting point for the architecture, not a final schema. They follow `REQUIREMENTS.md` as of this date. Open points are marked with **Q** and listed in §7.

**Implementation language: Java** (David, 2026-12-08), chosen for strong typing, with JVM start-up cost accepted. The HLD remains language-neutral, and the technology decision is recorded in Compass (P-07). The interactive view of the same model is [`data-model.html`](../data-model.html).

## 1. Stores and what each contract covers

| Store | Technology | Contract form | Holds |
|---|---|---|---|
| Reference data | DuckDB, in the command center (P-12) | DDL (§3) | Identities, mappings, outcome definitions; versioned with effective dates (RD-02) |
| Command center store | DuckDB, same database file | DDL (§4) | Messages, file drops, resolutions, sessions, checkpoints, conversations: the only shared scratch |
| Atlas | Repository of dated records (P-07) | JSON Schema (§5) | Commitments, briefs, progress items, outcome measurements, decisions |
| Delivery record, evidence store | Git and the evidence store | JSON Schema (§5) | Signal records, laps, evidence packs |
| Compass | Repository | Referenced by ID only | Journeys, principles, technical decisions, rulebook |

All writes go through the single writer (C-02). DuckDB permits one writing process per database file, so the single writer is that process, and every other session reads in read-only mode.

## 2. Entity-relationship diagram

```mermaid
erDiagram
    DIRECTIVE ||--|| OUTCOME_DEF : "has business outcome"
    OBJECTIVE ||--|| OUTCOME_DEF : "has contributing outcome"
    OUTCOME_DEF }o--o| OUTCOME_DEF : "contributes to"
    LEAD ||--o{ DIRECTIVE : owns
    LEAD ||--o{ REMIT : leads
    LEAD ||--o{ OBJECTIVE : proposes
    LEAD ||--o{ SOURCE : registers
    LEAD ||--o{ RIGHT : "is granted"
    DIRECTIVE ||--o{ OBJECTIVE : "is served by"
    REMIT ||--o{ SYSTEM : owns
    OBJECTIVE ||--o{ MISSION : "is served by"
    REMIT ||--o{ MISSION : "rolls up"
    MISSION }o--o{ SYSTEM : touches
    MISSION }o--o| MISSION : "merged into"
    MISSION ||--o{ SESSION : "runs in"
    SESSION ||--o{ CHECKPOINT : writes
    SESSION ||--|| CONVERSATION : "ingested as"
    MESSAGE }o--o| MISSION : "addressed to owner of"
    FILE_DROP }o--|| MESSAGE : "attached to"
    RESOLUTION |o--|| MESSAGE : resolves
    RESOLUTION }o--|{ MISSION : "resumes, merges or creates"
    NN }o--o{ MISSION : "applies to"
    OUTCOME_DEF ||--o{ OUTCOME_MEASUREMENT : "measured by"
    LEAD ||--o{ COMMITMENT : makes
    OBJECTIVE ||--o{ COMMITMENT : "is the subject of"
    LEAD ||--o{ M2M_BRIEF : "receives"
    OBJECTIVE ||--o{ PROGRESS_ITEM : "advanced by"
    SOURCE ||--o{ PROGRESS_ITEM : "reports"
    MISSION ||--o{ SIGNAL_RECORD : publishes
    MISSION ||--o{ LAP : runs
    MISSION ||--o{ EVIDENCE_PACK : assembles
    MESSAGE |o--o{ DECISION : "quoted by"
    OBJECTIVE }o--o| OBJECTIVE : "short-term serves long-term"
    EXTERNAL_LINK }o--|| JIRA_ISSUE : links
    EXTERNAL_LINK }o--|| GIT_COMMIT : links
    EXTERNAL_LINK }o--|| DIRECTIVE : "initiative to"
    EXTERNAL_LINK }o--|| OBJECTIVE : "epic or story to"
    GIT_COMMIT }o--|| SYSTEM : "in repository of"
    MEMBER ||--o{ MEMBERSHIP : has
    MEMBERSHIP }o--|| LEAD : "works with"
    MEMBERSHIP }o--|| REMIT : "works in"
    MEMBER ||--o{ ALIAS : "known as"
    ALIAS |o--o{ JIRA_ISSUE : "assignee of"
    ALIAS |o--o{ GIT_COMMIT : "author of"
    TRACK_INSTANCE ||--o{ TRACK_LEASE : "is leased through"
    TRACK_LEASE }o--o| LEAD : "to lead"
    TRACK_LEASE }o--o| MISSION : "or to mission"
    TRACK_INSTANCE }o--o{ SYSTEM : runs
    BRANCH_RULE }o--|| TRACK_INSTANCE : "deploys to"
    TRACK_ACTIVITY }o--|| TRACK_INSTANCE : "observed on"
    TRACK_ACTIVITY }o--|| LEAD : "attributed to"
    TRACK_ACTIVITY }o--o| OBJECTIVE : "for feature of"
    REPOSITORY }o--|| SYSTEM : "code of"
    REPOSITORY ||--o{ BRANCH : has
    BRANCH }o--o| TRACK_INSTANCE : "deploys to"
    BRANCH ||--o{ GIT_COMMIT : contains
    TRACK_ACTIVITY }o--o{ BRANCH : "inferred from"
```

## 3. Reference data (DuckDB DDL)

Every reference-data table carries the same versioning columns. A change inserts a new version. Rows are never updated in place and never deleted, only retired (RD-02).

```sql
-- Abridged: each table below ends with the common versioning columns, shown once here:
--   version      INTEGER   NOT NULL,
--   valid_from   TIMESTAMP NOT NULL,
--   valid_to     TIMESTAMP,              -- NULL = current
--   retired      BOOLEAN   NOT NULL DEFAULT false,
--   written_by   VARCHAR   NOT NULL,     -- role or person
--   authority    VARCHAR,                -- MSG- id quoting the manager's words (MX-06), when required
--   PRIMARY KEY (id, version)

CREATE TYPE mission_kind  AS ENUM ('journey_change','quality','refactor','documentation','planning');
CREATE TYPE mission_mode  AS ENUM ('delivery','watcher');
CREATE TYPE mission_state AS ENUM ('active','asleep','merged','closed');
CREATE TYPE nn_state      AS ENUM ('holding','at_risk','breached');
CREATE TYPE source_kind   AS ENUM ('tracker','repository','release_record','dashboard');
CREATE TYPE attribution   AS ENUM ('holdback','staged_exposure','before_after','lead_judgement');

CREATE TABLE lead (
  id VARCHAR,                 -- LEAD-007
  name VARCHAR NOT NULL,
  delegate_id VARCHAR,        -- another LEAD- or a person id (Q4)
  channel VARCHAR,            -- how lead-facing items reach them (P-13, O-13)
  /* versioning columns */);

CREATE TABLE remit (
  id VARCHAR,                 -- REM-03
  name VARCHAR NOT NULL,
  lead_id VARCHAR NOT NULL,   -- one accountable lead per remit (P-01)
  /* versioning columns */);

CREATE TABLE system (
  id VARCHAR,                 -- SYS-payments
  name VARCHAR NOT NULL,
  owning_remit_id VARCHAR NOT NULL,   -- M-11
  /* versioning columns */);

CREATE TABLE directive (
  id VARCHAR,                 -- DIR-2027Q1-02
  statement VARCHAR NOT NULL, -- the manager's words
  rank INTEGER NOT NULL,
  owning_lead_id VARCHAR NOT NULL,    -- I-01 (Q1)
  horizon_end DATE NOT NULL,
  outcome_id VARCHAR NOT NULL,        -- business outcome (RD-06)
  /* versioning columns; authority required */);

CREATE TABLE objective (
  id VARCHAR,                 -- OBJ-2027M01-17
  directive_id VARCHAR NOT NULL,
  lead_id VARCHAR NOT NULL,
  remit_id VARCHAR NOT NULL,          -- (Q3)
  period VARCHAR NOT NULL,            -- e.g. 2027-01 (Q5)
  horizon VARCHAR NOT NULL CHECK (horizon IN ('long_term','short_term')),  -- epic or story (EX-01)
  parent_objective_id VARCHAR,        -- a short-term objective's long-term objective
  statement VARCHAR NOT NULL,
  outcome_id VARCHAR NOT NULL,        -- contributing outcome; required for acceptance (RD-08)
  accepted_in VARCHAR,                -- M2M meeting reference
  /* versioning columns */);

CREATE TABLE outcome_definition (
  id VARCHAR,                 -- OUT-031
  parent_kind VARCHAR NOT NULL CHECK (parent_kind IN ('directive','objective')),
  parent_id VARCHAR NOT NULL,
  contributes_to VARCHAR,             -- OUT- of the directive outcome; required when parent_kind = 'objective'
  statement VARCHAR NOT NULL,
  metric VARCHAR NOT NULL,
  metric_definition VARCHAR NOT NULL,
  unit VARCHAR NOT NULL,
  good_direction VARCHAR NOT NULL CHECK (good_direction IN ('up','down')),
  baseline_value DOUBLE,              -- NULL only while baseline_pending
  baseline_as_of DATE,
  baseline_pending_until DATE,        -- RD-08
  target_value DOUBLE NOT NULL,
  horizon_end DATE NOT NULL,
  window_days INTEGER NOT NULL,       -- measurement window
  cadence VARCHAR NOT NULL,           -- review cadence
  expected_effect VARCHAR,            -- objective outcomes: contribution and assumption
  source_id VARCHAR NOT NULL,
  measurement_rule VARCHAR NOT NULL,  -- query or rule text, versioned with the row
  attribution attribution NOT NULL,
  guardrails JSON,                    -- [{metric, tolerance}]
  owner VARCHAR NOT NULL,
  /* versioning columns */);

CREATE TABLE source (
  id VARCHAR,                 -- SRC-114
  lead_id VARCHAR NOT NULL,
  remit_id VARCHAR NOT NULL,
  kind source_kind NOT NULL,
  locator VARCHAR NOT NULL,           -- URL or adapter key
  /* versioning columns */);

CREATE TABLE non_negotiable (
  id VARCHAR,                 -- NN-2
  statement VARCHAR NOT NULL,
  check_rule VARCHAR NOT NULL,
  scope VARCHAR NOT NULL DEFAULT 'global',   -- (Q6)
  /* versioning columns; authority required */);

CREATE TABLE rights_entry (
  id VARCHAR,
  lead_id VARCHAR NOT NULL,
  decision_class VARCHAR NOT NULL,
  rule VARCHAR NOT NULL,              -- e.g. inform_only, review_window, lead_decides
  /* versioning columns; authority required */);

CREATE TABLE mission (
  id VARCHAR,                 -- MIS-142
  purpose VARCHAR NOT NULL,           -- one line, kept current for matching (PF-03)
  objective_id VARCHAR NOT NULL,      -- one objective (I-03)
  remit_id VARCHAR NOT NULL,
  kind mission_kind NOT NULL,
  mode mission_mode NOT NULL,
  state mission_state NOT NULL,
  finish_line VARCHAR NOT NULL,
  finish_line_confirmed_by VARCHAR,   -- remit lead, recorded with source (P-13)
  enables_outcome_id VARCHAR,         -- the objective outcome it moves or enables (RD-08)
  expected_effect VARCHAR,            -- journey-change missions (M-05)
  merged_into VARCHAR,                -- MIS- when state = 'merged' (PF-07)
  last_activity TIMESTAMP,
  created_by_resolution VARCHAR,      -- RES- (PF-02)
  /* versioning columns */);

CREATE TABLE mission_system  (mission_id VARCHAR, system_id VARCHAR, valid_from TIMESTAMP, valid_to TIMESTAMP);
CREATE TABLE mission_journey (mission_id VARCHAR, journey_ref VARCHAR,  -- J-id (§6e)
                               relation VARCHAR CHECK (relation IN ('changes','guards')));
```

## 4. Command center store (DuckDB DDL)

These are append-only operational records. The single writer writes them, and every session reads them.

```sql
CREATE TYPE dialog     AS ENUM ('cos_tab','m2m_tab','mission_board');
CREATE TYPE recipient  AS ENUM ('ds_cos','ops','m2m','mission_owner');
CREATE TYPE res_action AS ENUM ('resume','add','merge','create');
CREATE TYPE role_name  AS ENUM ('ds_cos','ops','m2m','platform_ops','comms','mission_owner','builder','checker','scribe','watcher');

CREATE TABLE message (
  id VARCHAR PRIMARY KEY,     -- MSG-20261208-0042
  dialog dialog NOT NULL,
  sender VARCHAR NOT NULL,            -- 'manager' or a role
  recipient recipient NOT NULL,
  mission_id VARCHAR,                 -- for mission_board
  body VARCHAR NOT NULL,              -- verbatim; agent replies are size-capped (G-07), the manager's are not
  in_reply_to VARCHAR,
  sent_at TIMESTAMP NOT NULL);

CREATE TABLE file_drop (
  id VARCHAR PRIMARY KEY,     -- FIL-...
  message_id VARCHAR NOT NULL,
  filename VARCHAR NOT NULL,
  content_ref VARCHAR NOT NULL,       -- blob location (Q8)
  sha256 VARCHAR NOT NULL,
  scan_result VARCHAR NOT NULL,       -- clean | redacted | rejected
  summary VARCHAR,                    -- size-capped
  ref_ids VARCHAR[],                  -- reference-data IDs it concerns
  promoted_to VARCHAR);               -- Compass, Atlas or reference-data ID, if promoted (MX-05)

CREATE TABLE resolution (
  id VARCHAR PRIMARY KEY,     -- RES-...
  request_message_id VARCHAR,
  requested_by VARCHAR NOT NULL,      -- manager or ds_cos
  candidates JSON NOT NULL,           -- [{mission_id, score, evidence[]}]
  conversations_cited VARCHAR[],      -- CV-03
  action res_action NOT NULL,
  mission_ids VARCHAR[] NOT NULL,
  decided_at TIMESTAMP NOT NULL);

CREATE TABLE session (
  id VARCHAR PRIMARY KEY,     -- SES-...
  role role_name NOT NULL,
  mission_id VARCHAR,
  lane_manager role_name NOT NULL,
  started_at TIMESTAMP NOT NULL,
  ended_at TIMESTAMP,
  end_reason VARCHAR);                -- cadence | threshold | sleep | recovery

CREATE TABLE checkpoint (
  id VARCHAR PRIMARY KEY,     -- CHK-...
  session_id VARCHAR NOT NULL,
  kind VARCHAR NOT NULL CHECK (kind IN ('handover','checkpoint','degraded')),
  carry_forward JSON NOT NULL,        -- SESSIONS.md §4 tier 1, size-capped
  pointers VARCHAR[] NOT NULL,
  readback_passed BOOLEAN,
  written_at TIMESTAMP NOT NULL);

CREATE TABLE conversation (
  id VARCHAR PRIMARY KEY,     -- CNV-...
  session_id VARCHAR NOT NULL UNIQUE,
  summary VARCHAR NOT NULL,           -- size-capped (CV-04)
  ref_ids VARCHAR[] NOT NULL,
  transcript_ref VARCHAR NOT NULL,    -- opened only on request
  ingested_at TIMESTAMP NOT NULL);
-- Holdout checker sessions are never inserted here (CV-05).
```

## 5. Records outside DuckDB (JSON Schema, abridged)

Each record is validated by the single writer. Only the required fields are shown here.

```json
{
  "$id": "signal-record.v1",
  "type": "object",
  "required": ["mission_id", "written_at", "state", "finish_line_status", "asks", "risks", "pointers"],
  "properties": {
    "mission_id": { "type": "string", "pattern": "^MIS-" },
    "written_at": { "type": "string", "format": "date-time" },
    "state": { "enum": ["active", "asleep", "merged", "closed"] },
    "finish_line_status": { "type": "string", "maxLength": 200 },
    "asks": { "type": "array", "maxItems": 3, "items": { "type": "string", "maxLength": 160 } },
    "risks": { "type": "array", "maxItems": 3, "items": { "type": "string", "maxLength": 160 } },
    "pointers": { "type": "array", "maxItems": 5, "items": { "type": "string" } }
  },
  "additionalProperties": false
}
```

| Record | Store | Required fields (abridged) |
|---|---|---|
| `progress-item.v1` | Atlas | id, objective_id, mission_id (optional), source_id, class (delivered, in_progress, untraced), observed_at, evidence pointer |
| `outcome-measurement.v1` | Atlas | outcome_id, value, as_of, source_id, rule_version |
| `commitment.v1` | Atlas | id, lead_id, objective_id, period, statement, status, agreed_in |
| `m2m-brief.v1` | Atlas | lead_id, period, data_date, sections 1 to 5 (each size-capped), last_commitments |
| `weekly-report.v1` | Atlas | id, lead_id (or portfolio), week, data_date, mapping_rule_version, per directive: outcome status, objectives, delivered, commitments, track activity, untraced, risks |
| `report-export.v1` | Atlas | report_id, format (confluence, jira, markdown, pdf), sha256, exported_at, sent_to (target, if posted), sent_by (manager) |
| `decision.v1` | Atlas | id, decided_by, decision_class, statement, evidence pointers, quoted message_id (MX-06) |
| `question.v1` | Delivery record | id, mission_id, asked_by (role), text, blocked_work, topic, route_level, status |
| `proposed-answer.v1` | Delivery record | id, question_id, proposed_by (ds_cos), text, relies_on (recorded answer ids), topic_class, window_ends_at, needs_manager (true for rights, NN or directive topics), outcome (released, disagreed, edited, rejected) |
| `lap.v1` | Delivery record | mission_id, lap number, contract, result, revert, lesson |
| `evidence-pack.v1` | Evidence store | mission_id, release manifest, finish line as met, holdout result, track fidelity, gaps, reversal plan |

## 6. Java shape (illustrative)

```java
public enum MissionKind { JOURNEY_CHANGE, QUALITY, REFACTOR, DOCUMENTATION, PLANNING }
public enum MissionMode { DELIVERY, WATCHER }
public enum MissionState { ACTIVE, ASLEEP, MERGED, CLOSED }

public record MissionId(String value) { /* validates ^MIS-\d+$ */ }
public record Versioning(int version, Instant validFrom, Instant validTo, boolean retired,
                         String writtenBy, Optional<MessageId> authority) {}

public record Mission(MissionId id, String purpose, ObjectiveId objective, RemitId remit,
                      MissionKind kind, MissionMode mode, MissionState state, String finishLine,
                      Optional<OutcomeId> enablesOutcome, Optional<MissionId> mergedInto,
                      Instant lastActivity, Versioning v) {}

public sealed interface Resolution permits Resume, Add, Merge, Create {}
```

The CLI (`cc`) maps one command per noun onto these types, for example `cc lead list`, `cc mission list --state asleep --remit REM-03`, `cc directive tree DIR-2027Q1-02` and `cc convo search "<text>"`. The full surface is in [`reviews/2026-12-08-model-hardening-proposal.md`](../reviews/2026-12-08-model-hardening-proposal.md).

## 6a. External sources: Jira and git (DuckDB DDL)

Raw extracts are loaded by the CLI into staging tables, for example `cc ingest jira --file issues.json --lead LEAD-007` and `cc ingest git --repo <path> --since 2026-12-01`. The mapping step then writes external links. Staging tables are replaced on each load, while external links are versioned (EX-02).

```sql
CREATE TABLE ext_jira_issue (
  issue_key VARCHAR PRIMARY KEY,      -- e.g. PAY-1423
  issue_type VARCHAR NOT NULL,        -- initiative | epic | story | task | sub-task
  parent_key VARCHAR,
  summary VARCHAR NOT NULL,
  status VARCHAR NOT NULL,
  assignee VARCHAR,
  project VARCHAR NOT NULL,
  lead_id VARCHAR,                    -- whose Jira this came from
  updated_at TIMESTAMP NOT NULL,
  resolved_at TIMESTAMP,
  extracted_at TIMESTAMP NOT NULL);

CREATE TABLE ext_git_commit (
  repo VARCHAR NOT NULL,
  sha VARCHAR NOT NULL,
  author VARCHAR NOT NULL,            -- attribution only (Q7)
  committed_at TIMESTAMP NOT NULL,
  message_first_line VARCHAR NOT NULL,
  jira_keys VARCHAR[],                -- from the commit message and Jira development links
  files_changed INTEGER,
  extracted_at TIMESTAMP NOT NULL,
  PRIMARY KEY (repo, sha));

-- Repository-to-system mapping is held on the repository table (§6d).

CREATE TABLE jira_mapping_rule (      -- per lead, versioned (EX-03)
  id VARCHAR, lead_id VARCHAR NOT NULL,
  issue_type VARCHAR NOT NULL,
  maps_to VARCHAR NOT NULL CHECK (maps_to IN ('directive_candidate','long_term_objective','short_term_objective','progress_item','ignore')),
  /* versioning columns */);

CREATE TABLE external_link (
  id VARCHAR,
  external_kind VARCHAR NOT NULL CHECK (external_kind IN ('jira','git')),
  external_ref VARCHAR NOT NULL,      -- issue key, or repo@sha
  ref_kind VARCHAR NOT NULL,          -- directive | objective | mission | system | progress_item
  ref_id VARCHAR NOT NULL,
  state VARCHAR NOT NULL CHECK (state IN ('candidate','confirmed','rejected')),
  /* versioning columns; authority required to confirm a directive */);

-- Lead spotlight (EX-06): working views in DuckDB, not records.
CREATE VIEW lead_spotlight_untraced AS
  SELECT c.repo, c.sha, c.author, c.committed_at, c.message_first_line, rs.system_id
  FROM ext_git_commit c
  LEFT JOIN repository rs ON rs.id = c.repo AND rs.valid_to IS NULL
  WHERE NOT EXISTS (SELECT 1 FROM external_link l
                    WHERE l.external_kind = 'git' AND l.external_ref = c.repo || '@' || c.sha
                      AND l.state = 'confirmed');
```

| Jira | Command center | Store | Note |
|---|---|---|---|
| Initiative | Directive (candidate until the manager confirms) | Reference data | P-09 |
| Epic | Long-term objective | Reference data | Accepted in M2M |
| Story | Short-term objective, serving its epic's objective | Reference data | Accepted in M2M |
| Task, sub-task | Short-term objective or progress item, by lead rule | Reference data or Atlas | O-14 |
| Status change to done, with release | Progress item, delivered once released with result observed | Atlas | M-02 |
| Git commit | Evidence: attribution, changes by others, untraced work | DuckDB staging | Never progress (M-02) |
| Weekly report | Dated record per lead and portfolio | Atlas | EX-05 |

## 6b. Team roster (DuckDB DDL)

```sql
CREATE TABLE member (
  id VARCHAR,                 -- MEM-044
  name VARCHAR NOT NULL,
  level VARCHAR,              -- e.g. junior, senior (Q14)
  /* versioning columns */);

CREATE TABLE membership (     -- who works with which lead, in which remit (RS-01)
  id VARCHAR,
  member_id VARCHAR NOT NULL,
  lead_id VARCHAR NOT NULL,
  remit_id VARCHAR NOT NULL,
  is_primary BOOLEAN NOT NULL,        -- one primary membership per member at a time
  share_pct INTEGER,                  -- optional allocation (Q15)
  /* versioning columns */);

CREATE TABLE member_alias (   -- links extracts to members (RS-02)
  member_id VARCHAR NOT NULL,
  kind VARCHAR NOT NULL CHECK (kind IN ('jira_assignee','git_author','git_email')),
  value VARCHAR NOT NULL,
  PRIMARY KEY (kind, value));

-- Who is working on what, per lead (RS-03). Working view, not a record.
CREATE VIEW lead_team_work AS
  SELECT ms.lead_id, m.id AS member_id, m.name, ms.remit_id AS member_remit,
         j.issue_key, j.issue_type, j.status, l.ref_id AS objective_id,
         o.remit_id AS work_remit, (o.remit_id <> ms.remit_id) AS cross_remit
  FROM membership ms
  JOIN member m ON m.id = ms.member_id AND m.valid_to IS NULL
  JOIN member_alias a ON a.member_id = m.id AND a.kind = 'jira_assignee'
  JOIN ext_jira_issue j ON j.assignee = a.value
  LEFT JOIN external_link l ON l.external_kind = 'jira' AND l.external_ref = j.issue_key
                           AND l.ref_kind = 'objective' AND l.state = 'confirmed'
  LEFT JOIN objective o ON o.id = l.ref_id AND o.valid_to IS NULL
  WHERE ms.valid_to IS NULL;
```

## 6c. Test track instances, leases and inferred activity (DuckDB DDL)

```sql
CREATE TYPE track_state AS ENUM ('available','leased','resetting','out_of_service');
CREATE TYPE confidence  AS ENUM ('high','medium','low');

CREATE TABLE track_instance (          -- reference data (TT-01)
  id VARCHAR,                 -- TT4
  name VARCHAR NOT NULL,
  baseline_ref VARCHAR NOT NULL,       -- seeded synthetic baseline
  state track_state NOT NULL,
  /* versioning columns */);

CREATE TABLE track_instance_system (instance_id VARCHAR, system_id VARCHAR, valid_from TIMESTAMP, valid_to TIMESTAMP);

CREATE TABLE track_lease (             -- reference data, temporal (TT-02)
  id VARCHAR,                 -- LSE-...
  instance_id VARCHAR NOT NULL,
  lessee_kind VARCHAR NOT NULL CHECK (lessee_kind IN ('lead','mission')),
  lessee_id VARCHAR NOT NULL,          -- LEAD- or MIS-
  starts_at TIMESTAMP NOT NULL,
  ends_at TIMESTAMP,                   -- NULL = open-ended
  reset_at_start BOOLEAN NOT NULL DEFAULT true,
  /* versioning columns; written by Ops */);

CREATE TABLE branch_deploy_rule (      -- per lead, where the pipeline's mapping is known (TT-04)
  id VARCHAR,
  lead_id VARCHAR NOT NULL,
  repo VARCHAR NOT NULL,
  branch_name VARCHAR NOT NULL,        -- exact branch from the pipeline configuration; no naming convention exists
  instance_id VARCHAR NOT NULL,
  /* versioning columns */);

CREATE TABLE track_activity (          -- command center store; derived, rebuilt on each extract
  instance_id VARCHAR NOT NULL,
  lead_id VARCHAR NOT NULL,
  feature_key VARCHAR NOT NULL,        -- Jira key, or the branch name when no key is found
  objective_id VARCHAR,                -- through external_link, when confirmed
  first_seen TIMESTAMP NOT NULL,
  last_seen TIMESTAMP NOT NULL,
  basis VARCHAR NOT NULL CHECK (basis IN ('deploy_log','branch_rule','commit_inference')),
  confidence confidence NOT NULL,      -- deploy_log = high; branch_rule = medium or high; inference = low or medium
  evidence VARCHAR[] NOT NULL,         -- commit and issue references
  built_with_rule_version INTEGER NOT NULL);
```

| Basis | When it applies | Confidence |
|---|---|---|
| Deployment log | The lead's CI/CD deployment log is a registered source | High |
| Pipeline mapping | The lead's pipeline configuration names the branch that deploys to the instance (`branch_deploy_rule`, recorded as an exact branch, not a naming pattern) | High when Jira links the branch to an issue, otherwise medium |
| Jira development link | Jira links an issue to a branch, commit or pull request in a repository whose system runs on the leased instance | Medium |
| Commit inference | No mapping and no link. A recent commit by a member of the lead holding the lease, with a Jira key in the message or pull request title, in a repository whose system runs on the instance | Low, or medium with several corroborating commits |

There is no branch naming convention, so a branch name is never used on its own as evidence.

## 6d. Repositories and branches (DuckDB DDL)

A sync process keeps these tables current on a schedule and on push events where available (RB-02). Each refresh writes through the single writer.

```sql
CREATE TABLE repository (               -- reference data identity + synced state (RB-01)
  id VARCHAR,                 -- e.g. 'git.example/payments/ledger'
  system_id VARCHAR NOT NULL,
  remit_id VARCHAR NOT NULL,
  lead_id VARCHAR NOT NULL,             -- whose source it is
  source_id VARCHAR NOT NULL,           -- registered source (RD-01)
  default_branch VARCHAR NOT NULL,
  sync_interval_minutes INTEGER NOT NULL,
  last_synced_at TIMESTAMP,             -- RB-03
  /* versioning columns */);

CREATE TABLE branch (                   -- command center store; current state, history by retirement
  repo_id VARCHAR NOT NULL,
  name VARCHAR NOT NULL,
  head_sha VARCHAR NOT NULL,
  last_commit_at TIMESTAMP NOT NULL,
  last_author_alias VARCHAR,            -- resolves to a member (RS-02)
  jira_keys VARCHAR[],                -- from Jira development links and commits, not from the name
  merged BOOLEAN NOT NULL DEFAULT false,
  merged_into VARCHAR,
  deploys_to_instance VARCHAR,          -- from pipeline configuration or deployment record (TT-04)
  first_seen TIMESTAMP NOT NULL,
  retired_at TIMESTAMP,                 -- deleted upstream (RB-04)
  synced_at TIMESTAMP NOT NULL,
  PRIMARY KEY (repo_id, name, first_seen));

CREATE TABLE sync_run (
  id VARCHAR PRIMARY KEY,
  repo_id VARCHAR NOT NULL,
  trigger VARCHAR NOT NULL CHECK (trigger IN ('schedule','push_event','manual')),
  started_at TIMESTAMP NOT NULL,
  finished_at TIMESTAMP,
  branches_changed INTEGER,
  commits_added INTEGER,
  error VARCHAR);
-- ext_git_commit (§6a) is filled by the same sync; manual extracts use the same table.
```

## 6e. Journeys, scenarios and observations (DuckDB DDL, proposed)

Journey maps, visible scenarios, observation definitions, the system catalogue and the track runbook live in Compass (JM-02, JM-13, JM-14). These tables are the index that code rebuilds from Compass on each Compass change, plus the observation runs, which are live state. Holdout scenario content is never stored here (JM-06).

```sql
CREATE TYPE scenario_variant   AS ENUM ('happy','alternate','failure','edge');
CREATE TYPE observation_method AS ENUM ('api','ui_check','shot','query','event');
CREATE TYPE automation_status  AS ENUM ('manual','assisted','automated');

CREATE TABLE system_repository (        -- imported from the Compass system catalogue (JM-13)
  system_id VARCHAR NOT NULL, repo_id VARCHAR NOT NULL, compass_ref VARCHAR NOT NULL,
  /* versioning columns */);

CREATE TABLE pipeline_target (          -- imported from the track runbook (JM-14, JM-15b); a declared input to TT-04
  repo_id VARCHAR NOT NULL, pipeline VARCHAR NOT NULL, track_id VARCHAR NOT NULL,
  compass_ref VARCHAR NOT NULL,
  /* versioning columns */);
-- A deployment seen on an instance with no matching row is flagged on the Ops tab (JM-15).

CREATE TABLE feature (                  -- F-id, owned by one system
  id VARCHAR, system_id VARCHAR NOT NULL, name VARCHAR NOT NULL, compass_ref VARCHAR NOT NULL,
  /* versioning columns */);

CREATE TABLE journey (                  -- J-id; index of the Compass map
  id VARCHAR, title VARCHAR NOT NULL, persona VARCHAR NOT NULL,
  directive_id VARCHAR, owner VARCHAR NOT NULL DEFAULT 'manager',   -- JM-05
  compass_ref VARCHAR NOT NULL,          -- folder and commit of the accepted version
  accepted BOOLEAN NOT NULL,             -- true only when every stage lead has confirmed
  /* versioning columns */);

CREATE TABLE segment (id VARCHAR, title VARCHAR NOT NULL, compass_ref VARCHAR NOT NULL /* versioning */);

CREATE TABLE journey_stage (
  journey_id VARCHAR NOT NULL, seq INTEGER NOT NULL,
  segment_id VARCHAR,                    -- set when the stage comes from a shared segment
  phase VARCHAR NOT NULL, system_id VARCHAR NOT NULL, interface VARCHAR NOT NULL,
  feature_id VARCHAR NOT NULL,
  confirmed_by_lead VARCHAR, confirmed_source VARCHAR,   -- JM-05, P-13
  /* versioning columns */);
-- remit and lead of a stage are derived from system_id through reference data, never copied here

CREATE TABLE observed_outcome (         -- 'J-012/OO3'
  id VARCHAR, journey_id VARCHAR NOT NULL, stage_seq INTEGER NOT NULL,
  feature_id VARCHAR NOT NULL, statement VARCHAR NOT NULL,
  /* versioning columns */);

CREATE TABLE scenario (                 -- visible scenarios only
  id VARCHAR, journey_id VARCHAR NOT NULL, variant scenario_variant NOT NULL,
  seed_set VARCHAR NOT NULL,             -- names a seed data set in the track runbook (JM-14)
  nn_ids VARCHAR[], compass_ref VARCHAR NOT NULL,
  /* versioning columns */);

CREATE TABLE scenario_expectation (
  scenario_id VARCHAR NOT NULL, observed_outcome_id VARCHAR NOT NULL,
  expected VARCHAR NOT NULL);            -- expected value, or 'not reached'

CREATE TABLE holdout_count (journey_id VARCHAR NOT NULL, scenarios INTEGER NOT NULL, as_of TIMESTAMP NOT NULL);

CREATE TABLE observation (
  id VARCHAR, observed_outcome_id VARCHAR NOT NULL,
  method observation_method NOT NULL, interface VARCHAR NOT NULL,
  environments VARCHAR[] NOT NULL,       -- spotlight, test_track, production
  status automation_status NOT NULL,
  lead_test_ref VARCHAR,                 -- repo+path or test ID when it is a lead's own test (JM-08)
  /* versioning columns */);

CREATE TABLE observation_run (          -- command center store; append-only
  observation_id VARCHAR NOT NULL, scenario_id VARCHAR, track_id VARCHAR,
  mission_id VARCHAR, ran_at TIMESTAMP NOT NULL,
  result VARCHAR CHECK (result IN ('pass','fail','not_run')) NOT NULL,
  evidence_ref VARCHAR NOT NULL);

-- The writer refuses a journey version with an observed outcome that has no observation (JM-07).
-- Coverage (JM-09) is a view: automated observations / observed outcomes, per journey and directive.
```

## 7. Clarifying questions for the owner

| # | Question | Current assumption in this sample |
|---|---|---|
| Q1 | Is each directive owned by exactly one lead, or can a directive span several leads? | One owning lead (I-01). Other leads serve it through their objectives. |
| Q2 | Can a lead hold more than one remit, and can a remit have more than one lead? | A lead can hold several remits; each remit has exactly one lead. |
| Q3 | Is an objective always within one remit? | Yes. A cross-remit aim is split into one objective per remit. |
| Q4 | Is a delegate always another lead, or can it be anyone? | Any named person, recorded against the lead. |
| Q5 | What is the period for objectives and for directives? | Objectives monthly; directives quarterly (I-01). |
| Q6 | Are non-negotiables always global, or can some apply to one remit or system only? | Global by default, with an optional scope. |
| Q7 | Should people other than leads be stored? | Resolved 2026-12-08: yes, as the team roster (§6b, RS-01). |
| Q8 | Where should dropped files and transcripts be kept: inside DuckDB, or in a file store that DuckDB points to? | A file store, with DuckDB holding the pointer, hash and summary. |
| Q9 | What ID format should be used: readable prefixes (`MIS-142`) or opaque IDs? | Readable prefixes, unique and never reused. |
| Q10 | Is Atlas a git repository of dated files, or should its records also be queryable in DuckDB? | A repository of files, mirrored read-only into DuckDB for queries. |
| Q11 | Should the presentation view types sit in the domain module or in a separate module (§8)? | A separate presentation module that depends on the domain. |
| Q12 | Are directives also initiatives in Jira today, or will Jira initiatives be created from directives? | Initiatives exist and are imported as candidate directives for you to confirm. |
| Q13 | Do all leads use the same Jira hierarchy (initiative, epic, story)? | No; the mapping rule is set per lead. |
| Q14 | Should member level (for example junior or senior) be recorded? | Optional, for context only; never used for ranking. |
| Q15 | Should the roster record how a member's time is split across remits? | Optional percentage; when absent, primary membership only. |
| Q16 | Can a lead hold more than one instance at a time, and can two leads share one? | A lead may hold several; an instance has one lessee at a time. |
| Q17 | Do the leads' pipelines follow a branch naming convention? | Resolved 2026-12-08: no. Inference uses pipeline configuration, Jira development links, commit messages and leases, never branch names alone. |
| Q18 | Who owns a journey that crosses remits? | The manager owns the journey; each system's remit lead confirms their stages (JM-05, O-18). |
| Q19 | Are shared segments (one definition, many journeys) wanted? | Yes, as an option; a journey may also list its stages directly. |

## 8. Presentation layer contracts

The command center is a strongly typed Java model from end to end (David, 2026-12-08). Directives, objectives, outcomes, leads, remits, missions and sessions are domain types. Each tab, session view and dialog has its own **view type**. The UI receives that type serialised to JSON, and the CLI prints the same JSON.

**Rules**

| Rule | Reason |
|---|---|
| View types are separate from domain types. A view is a read-only projection computed by code from the stores (C-04); it is never edited and saved back. | The domain can change without breaking pages, and the reverse. |
| Every view carries `dataAsOf` and the reference-data version it was built from. | A page never presents stale data as current (M2M agent rules). |
| A view carries IDs and pointers, not payloads. Transcripts and files are opened by a separate, bounded request. | Context discipline (P-11, CV-04). |
| The JSON Schema for each view is generated from its Java type, never written by hand. | The Java type is the single source of truth, and the UI and CLI validate against the same contract. |
| Actions offered on a view are listed in the view, each with the CLI command it maps to. The UI shows only what the view lists. | Every action stays on the approval path (C-03), and the UI cannot offer an action the writer would refuse. |

**View types (illustrative)**

```java
public record ViewMeta(Instant dataAsOf, int refDataVersion, List<String> warnings) {}
public record Action(String label, String cliCommand, boolean needsManagerWords) {}

// Home (M-07)
public record CosView(ViewMeta meta, List<ProposalRow> answerQueue, List<DecisionItem> decisions,
                      List<EscalationRow> escalations, DialogThread dialog) {}
public record ProposalRow(ProposalId id, QuestionId question, MissionId mission, String topic,
                          String proposedText, List<AnswerId> reliesOn, Instant windowEndsAt,
                          boolean needsManager, List<Action> actions) {}  // actions: disagree (edit or reject)

public record HomeView(ViewMeta meta, List<DecisionItem> decideToday,
                       List<RemitRow> areWeMoving, List<LeadSummary> leads) {}

// GPS: read only, per mission and per directive (MX-08)
public record GpsView(ViewMeta meta, List<DirectiveStatus> directives, List<NnStatus> nonNegotiables) {}
public record DirectiveStatus(DirectiveId id, String statement, int rank, OutcomeStatus outcome,
                              Course course, List<MissionCourse> missions) {}
public record OutcomeStatus(OutcomeId id, String metric, double baseline, Double latest,
                            double target, LocalDate horizonEnd, Trend trend) {}
public record MissionCourse(MissionId id, String purpose, Course course, String reason) {}
public record NnStatus(NnId id, String statement, NnState state, List<MissionId> atRiskFrom) {}

// M2M: per lead, with a dialog (MX-01a)
public record LeadView(ViewMeta meta, LeadId id, String name, List<CommitmentRow> commitments,
                       List<OutcomeStatus> results, Flow flow, Optional<String> runningInPlaceReason,
                       BriefRef nextBrief, ReportRef latestWeeklyReport, DialogThread dialog) {}
public record ReportRef(ReportId id, LocalDate week, Instant dataAsOf, List<Action> actions) {}  // export, send

// Mission board: the mission owner view, with a dialog per owner (MX-02)
public record MissionBoardView(ViewMeta meta, List<MissionRow> rows, Filters filters) {}
public record MissionRow(MissionId id, String purpose, MissionKind kind, MissionMode mode,
                         MissionState state, ObjectiveId objective, RemitId remit, Course course,
                         Instant lastActivity, int unreadMessages) {}
public record MissionView(ViewMeta meta, MissionRow mission, SignalSummary latestSignal,
                          List<SessionRow> sessions, DialogThread ownerDialog, List<Action> actions) {}

// Sessions and dialogs
public record SessionRow(SessionId id, RoleName role, Instant startedAt, Optional<Instant> endedAt,
                         Optional<CheckpointRef> lastCheckpoint, ConversationRef conversation) {}
public record DialogThread(DialogKind dialog, Recipient with, List<MessageView> messages, boolean waking) {}
public record MessageView(MessageId id, String sender, String body, Instant sentAt,
                          List<FileDropView> files, Optional<ResolutionRef> resolution,
                          Optional<DecisionRef> decision) {}
public record FileDropView(FileDropId id, String filename, String summary, String scanResult) {}
```

**Sample JSON: a mission board row and its dialog**

```json
{
  "meta": { "dataAsOf": "2026-12-08T20:15:00Z", "refDataVersion": 412, "warnings": [] },
  "mission": {
    "id": "MIS-142", "purpose": "Cut settlement exceptions on transfers",
    "kind": "QUALITY", "mode": "DELIVERY", "state": "ASLEEP",
    "objective": "OBJ-2027M01-17", "remit": "REM-03", "course": "ON_COURSE",
    "lastActivity": "2026-11-21T16:02:00Z", "unreadMessages": 0
  },
  "ownerDialog": {
    "dialog": "MISSION_BOARD", "with": "MISSION_OWNER", "waking": true,
    "messages": [
      { "id": "MSG-20261208-0042", "sender": "manager",
        "body": "Pick this up again; the new exception report is attached.",
        "sentAt": "2026-12-08T20:14:10Z",
        "files": [ { "id": "FIL-0193", "filename": "exceptions-nov.csv",
                     "summary": "412 exceptions in November, 61% from two counterparties", "scanResult": "clean" } ] }
    ]
  },
  "actions": [
    { "label": "Put to sleep", "cliCommand": "cc mission sleep MIS-142", "needsManagerWords": false },
    { "label": "Merge into…", "cliCommand": "cc mission merge MIS-142 --into <id>", "needsManagerWords": false }
  ]
}
```

The figures in the sample are synthetic.

Open question **Q11**: should view types live in the same Java module as the domain types, or in a separate presentation module that depends on it? The sample assumes a separate module, so the domain never depends on the UI.
