# Sprints

Sprints are the time boxes ODG uses to track findings. They are used to:

- align the due dates of findings: a finding is assigned to the sprint ending on or after its
  SLA-based due date (adjustable per finding type via `sprint_assignment_offset` in the findings
  configuration)
- group findings into GitHub issues: one issue per finding type and artefact group per sprint
  (see [issue replicator](../concepts/03-issue-replicator.md))
- create GitHub milestones (configured via `issue_replicator.mappings[].milestones`)
- evaluate `sprintRules` of special components (e.g. `frozenFrom` / `frozenUntil`)

## Default Behaviour

Sprint configuration is **optional**. If no sprint source is configured, ODG uses a **1-day
cadence**, equivalent to:

```yaml
features_cfg:
  sprints:
    sprint_name_pattern: "%Y-%m-%d"
    days_per_sprint: 1
    cycles: 1
    offset: 0
```

Each day is one sprint named after its end date, e.g. `2026-12-13`. Findings are due on exactly the
day calculated from their SLA. The issue replicator creates one GitHub milestone per day with
findings, e.g. `sprint-2026-12-13` (using the default milestone prefix `sprint-`).

## Configuration Options

There are three ways to configure sprints, plus the default. They are evaluated in this order and
the first match wins:

1. **Generator**: `features_cfg.sprints.sprint_name_pattern` is set. Sprints are generated from
   the parameters below.
2. **File in a GitHub repository**: `features_cfg.sprints.repoUrl` is set. The sprints are read
   from the file `sprintsRelpath` in that repository (default branch).
3. **Explicit list**: the top-level `sprints` value of the bootstrapping chart. It is rendered into
   the `sprints` configmap, which the delivery-service reads via `SPRINTS_PATH`.
4. **Default**: if none of the above is configured, the 1-day cadence described above is used.

### Generator

```yaml
features_cfg:
  sprints:
    sprint_name_pattern: "%y%S%C"
    start_date: 2025-01-08
    future_threshold_days: 365
    days_per_sprint: 14
    cycles: 2
    offset: -2
    meta:
      offsets:
        - name: release_decision
          display_name: Release Decision
          offset_days: -1
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `sprint_name_pattern` | string | - | Required. Formats the sprint name from its end date via Python's `strftime`. Extra codes: `%S` is the zero-padded sprint number of the year, `%C` is the current cycle (`a`, `b`, ...). |
| `start_date` | date | `2025-01-08` | ISO-8601 date from which sprints are generated. Keep it constant (see [below](#adopting-a-custom-configuration)). |
| `future_threshold_days` | int | `365` | Number of days into the future to generate sprints for. Must exceed the longest SLA of any finding configuration. |
| `days_per_sprint` | int | `14` | Length of a sprint in days. |
| `cycles` | int | `2` | Splits a sprint into sub-cycles indicated by `%C`. `0` or `1` disables cycles. |
| `offset` | int | `-2` | Derives a sprint's name from the end date of a relative sprint, e.g. to start the first sprint of the year in February. |
| `meta` | object | see below | Additional sprint dates, see [Metadata](#metadata). |

The defaults in this table apply once `sprint_name_pattern` is set. They differ from the 1-day
default cadence that applies when nothing is configured.

### Explicit List

```yaml
sprints:
  meta:
    offsets:
      - name: release_decision
        display_name: Release Decision
        offset_days: -1
  sprints:
    - name: "2501a"
      end_date: "2025-01-21"
    - name: "2501b"
      end_date: "2025-02-04"
```

| Option | Type | Description |
|--------|------|-------------|
| `sprints[].name` | string | Human-readable sprint name, unique within the list. |
| `sprints[].end_date` | date | ISO-8601 date that marks the end of the sprint. |
| `meta` | object | See [Metadata](#metadata). |

### File in a GitHub Repository

```yaml
features_cfg:
  sprints:
    repoUrl: github.com/my-organisation/my-config-repository
    sprintsRelpath: sprints/sprints.yaml
```

The file has the same format as the [explicit list](#explicit-list).

### Metadata

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `meta.offsets[].name` | string | - | Unique name of an additional date of interest, e.g. `release_decision`. |
| `meta.offsets[].display_name` | string | - | Name used for display purposes. |
| `meta.offsets[].offset_days` | int | - | Offset in days relative to the sprint's `end_date`. |
| `meta.finding_due_date_offset_name` | string | `end_date` | Name of the date used as the due date of findings. |

If a `release_decision` offset is configured, the issue replicator uses this date instead of the
end date to compute issue ids. Named offsets can also be referenced by `sprintRules` of special
components and by `issue_replicator.mappings[].milestones.due_date.date_name`.

## Examples

Weekly sprints, named after the week of the year:

```yaml
features_cfg:
  sprints:
    sprint_name_pattern: "%Y-w%W"
    days_per_sprint: 7
    cycles: 1
    offset: 0
```

Biweekly sprints with two cycles each (e.g. `2501a`, `2501b`) and a release decision one day
before the sprint ends:

```yaml
features_cfg:
  sprints:
    sprint_name_pattern: "%y%S%C"
    meta:
      offsets:
        - name: release_decision
          display_name: Release Decision
          offset_days: -1
```

## Adopting a Custom Configuration

Start with the default and only configure sprints once your release process requires a different
cadence. Choose the configuration carefully before you switch: sprint end dates are part of the
GitHub issue ids. Changing the cadence or the `start_date` changes the sprint end dates, so
existing issues are closed and new ones are created. Keep `start_date` constant once it is set.
