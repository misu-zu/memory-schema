# Memory Schema

Read this file before creating or modifying memory records. Keep records concise and omit optional fields only when they are genuinely inapplicable.

## Levels and status

```python
ImportanceLevel = Literal[
    "L0_invariant",
    "L1_active_decision",
    "L2_active_issue",
    "L3_working_note",
    "L4_historical_detail",
    "L5_scratch",
]

DetailLevel = Literal["index", "summary", "detail", "source"]
RecordStatus = Literal["active", "archived", "deprecated", "scratch"]
RecordMode = Literal["minimal", "standard", "detailed", "forensic"]
```

## Source references

```python
@dataclass
class SourceRef:
    ref_type: Literal["task", "patch", "archive", "conversation", "file"]
    ref_id: str
    note: str | None = None
```

Prefer stable file paths, task IDs, patch IDs, commit IDs, or user-provided conversation labels. Mark a claim with no durable source as `confidence="low"`.

## Decision

```python
@dataclass
class Decision:
    id: str
    anchors: list[str]
    topic: str
    choice: str
    status: Literal["tentative", "active", "deprecated"]
    confidence: Literal["low", "medium", "high"]
    scope: str
    rationale: str
    alternatives: list[str]
    source_refs: list[SourceRef]
    review_when: str | None
    supersedes: list[str]
```

Create a decision only for an explicit choice. Repeated discussion is not agreement.

## Open issue

```python
@dataclass
class OpenIssue:
    id: str
    anchors: list[str]
    topic: str
    status: Literal["open", "blocked", "partially_resolved", "resolved"]
    question: str
    current_understanding: str
    next_action: str | None
    source_refs: list[SourceRef]
    resolved_by: str | None
```

Keep an issue visible until an explicit resolution source exists.

## Conflict

```python
@dataclass
class Conflict:
    id: str
    anchors: list[str]
    topic: str
    competing_positions: list[str]
    reason: str
    resolution_status: Literal["unresolved", "resolved"]
    next_action: str | None
    source_refs: list[SourceRef]
    resolved_by: str | None
```

Visible conflict is safer than an unsupported merge.

## Patch

```python
@dataclass
class ContextPatch:
    patch_id: str
    status: Literal["proposed", "merged", "rejected", "superseded"]
    created_at: str
    base_snapshot_id: str | None
    affected_anchors: list[str]
    add_or_update_decisions: list[str]
    add_or_update_issues: list[str]
    add_or_update_conflicts: list[str]
    archive_targets: list[str]
    source_refs: list[SourceRef]
    assumptions: list[str]
    merge_notes: str | None
```

## Identifiers and anchors

Use stable searchable identifiers:

```text
ADR-0001
ISSUE-0001
CONFLICT-0001
TASK-YYYYMMDD-001
PATCH-YYYYMMDD-HHMMSS-slug
ARCHIVE-YYYYMMDD-slug

concept:evaluation-window
component:context-loader
decision:ADR-0001
issue:ISSUE-0001
conflict:CONFLICT-0001
task:TASK-YYYYMMDD-001
source:path-or-conversation-label
```

Prefer semantic anchors that survive wording changes. Add a Japanese alias when it narrows meaning or preserves a project term.

## Snapshot rules

Use an ISO-like sortable ID such as `SNAP-20260620-153045`. Increment it only after a successful merge into active memory. A proposed patch does not change the active snapshot.
