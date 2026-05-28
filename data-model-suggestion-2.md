# Data Model Suggestion 2: Event-Sourced / Audit-First (CQRS)

> Project: Project Portfolio Management · Created: 2026-05-12

## Philosophy

This model treats the event store as the single source of truth. Every state change across the PPM system — project created, resource assigned, budget approved, health score updated, risk escalated — is recorded as an immutable event in an append-only log. The current state of any entity is derived by replaying its events. Separate read models (materialised views) are projected from the event stream to serve queries efficiently.

This architecture directly addresses two of the project's most critical AI-native requirements: (1) full audit trails for governance compliance (ISO 21505), and (2) temporal querying for AI health inference ("what was the project's state three weeks before it went red?"). Because every change is an event with a timestamp, the system can reconstruct any point-in-time state without bi-temporal column gymnastics. The AI health inference engine can consume the event stream directly, correlating patterns across event types (budget burn acceleration + missed milestones + declining action item closure) to predict project distress.

The trade-off is operational complexity. CQRS requires maintaining both the event store and read projections, handling eventual consistency between them, and building replay/rehydration logic. This is the pattern used by financial trading systems, healthcare record systems, and compliance-heavy platforms where "what happened and when" is as important as "what is true now."

**Best for:** Organisations where full audit trail and temporal querying are non-negotiable requirements, and where AI needs access to the complete history of state changes for health inference and pattern detection.

**Trade-offs:**
- (+) Complete, immutable audit trail — every change is permanently recorded with who, what, when
- (+) Time-travel queries: reconstruct any entity's state at any past point in time
- (+) AI health inference can consume the event stream as training data for pattern detection
- (+) Natural fit for compliance (ISO 21505 governance, GDPR data subject access requests)
- (+) Event replay enables schema evolution: add new read projections without migrating old data
- (-) Higher operational complexity: two data paths (write to events, project to read models)
- (-) Eventual consistency between event store and read models (typically < 100ms)
- (-) Storage grows faster than a mutable model (events are never deleted)
- (-) Debugging requires understanding event replay, not just inspecting current state
- (-) More complex for simple CRUD operations that don't benefit from event history

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 21505:2017 (Governance) | Every governance decision (gate review, budget approval, status change) is a permanent, auditable event |
| ISO 21504:2022 (Portfolio Management) | Portfolio component lifecycle modelled as event streams; portfolio-level views are read projections aggregating across component streams |
| ANSI/EIA-748 (EVM) | EVM metrics computed from event streams: work completed events + cost incurred events = BCWP/ACWP over any time window |
| GDPR Article 15 (Right of Access) | Event store provides complete record of all data processing for any data subject |
| OCSF (Open Cybersecurity Schema Framework) | Event schema structure influenced by OCSF's activity/category/type taxonomy for structured audit logging |
| PMI PMBOK 7th Edition | Project lifecycle transitions are first-class events, enabling process compliance verification |
| RFC 5545 (iCalendar) | Resource availability events projected into iCalendar-compatible read models |

---

## Event Store (Write Side)

```sql
-- Core event store: append-only, partitioned by month
CREATE TABLE events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id       UUID NOT NULL,          -- aggregate root ID (project, portfolio, resource, etc.)
    stream_type     VARCHAR(50) NOT NULL,    -- project, portfolio, programme, resource, work_package
    organisation_id UUID NOT NULL,
    event_type      VARCHAR(100) NOT NULL,   -- e.g. 'project.created', 'resource.assigned', 'budget.approved'
    event_version   INTEGER NOT NULL,        -- version within stream for optimistic concurrency
    payload         JSONB NOT NULL,          -- event-specific data
    metadata        JSONB NOT NULL DEFAULT '{}',
    -- metadata example: {"user_id": "...", "ip": "...", "correlation_id": "...", "causation_id": "..."}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

-- Create monthly partitions (example for 2026)
CREATE TABLE events_2026_01 PARTITION OF events
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
CREATE TABLE events_2026_02 PARTITION OF events
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
-- ... (automated partition creation via pg_partman or cron)

-- Optimistic concurrency control: unique stream_id + version
CREATE UNIQUE INDEX idx_events_stream_version ON events(stream_id, event_version);
CREATE INDEX idx_events_stream ON events(stream_id, created_at);
CREATE INDEX idx_events_org ON events(organisation_id, created_at);
CREATE INDEX idx_events_type ON events(event_type, created_at);

-- Aggregate version tracking for optimistic concurrency
CREATE TABLE aggregates (
    stream_id       UUID PRIMARY KEY,
    stream_type     VARCHAR(50) NOT NULL,
    organisation_id UUID NOT NULL,
    current_version INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_aggregates_org ON aggregates(organisation_id);
```

### Event Type Catalogue

```sql
-- Event type registry for documentation and schema validation
CREATE TABLE event_type_registry (
    event_type      VARCHAR(100) PRIMARY KEY,
    category        VARCHAR(50) NOT NULL,    -- portfolio, project, resource, financial, governance, ai
    description     TEXT NOT NULL,
    payload_schema  JSONB NOT NULL,          -- JSON Schema for validating event payloads
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Example event types and their payload structures:

-- 'project.created'
-- payload: {
--   "name": "Cloud Migration Phase 2",
--   "portfolio_id": "uuid",
--   "programme_id": "uuid",
--   "manager_id": "uuid",
--   "methodology": "agile",
--   "budget_approved": 500000,
--   "budget_currency": "USD",
--   "start_date": "2026-06-01",
--   "target_end_date": "2027-03-31"
-- }

-- 'project.status_changed'
-- payload: {
--   "previous_status": "planning",
--   "new_status": "active",
--   "reason": "Sponsor approved at gate review"
-- }

-- 'project.health_assessed'
-- payload: {
--   "overall_health": "amber",
--   "schedule_health": "amber",
--   "budget_health": "green",
--   "resource_health": "red",
--   "source": "ai",
--   "confidence": 0.82,
--   "signals": ["milestone_slip", "resource_overallocation"],
--   "summary": "Schedule pressure due to 2 overallocated engineers..."
-- }

-- 'resource.assigned'
-- payload: {
--   "resource_id": "uuid",
--   "work_package_id": "uuid",
--   "allocated_hours": 120,
--   "utilisation_pct": 60,
--   "start_date": "2026-06-01",
--   "end_date": "2026-08-31"
-- }

-- 'budget.cost_recorded'
-- payload: {
--   "work_package_id": "uuid",
--   "cost_type": "labour",
--   "amount": 4500.00,
--   "currency": "USD",
--   "incurred_date": "2026-06-15",
--   "vendor": "Acme Consulting"
-- }

-- 'governance.gate_reviewed'
-- payload: {
--   "gate_name": "Phase Gate 2",
--   "decision": "conditional",
--   "conditions": ["Resolve critical risk R-12 before proceeding"],
--   "reviewer_id": "uuid"
-- }

-- 'evm.snapshot_recorded'
-- payload: {
--   "baseline_id": "uuid",
--   "snapshot_date": "2026-06-30",
--   "bcws": 150000,
--   "bcwp": 135000,
--   "acwp": 142000
-- }
```

## Read Models (Query Side)

Read models are materialised from the event stream. They are disposable and can be rebuilt at any time by replaying events.

### Core Read Models

```sql
-- ============================================================
-- READ MODEL: Current state of organisations
-- Projected from: organisation.* events
-- ============================================================
CREATE TABLE rm_organisations (
    id              UUID PRIMARY KEY,
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    domain          VARCHAR(255),
    timezone        VARCHAR(50) NOT NULL DEFAULT 'UTC',
    subscription_tier VARCHAR(20) NOT NULL DEFAULT 'free',
    settings        JSONB NOT NULL DEFAULT '{}',
    event_version   INTEGER NOT NULL,       -- last processed event version
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- READ MODEL: Current state of projects
-- Projected from: project.* events
-- ============================================================
CREATE TABLE rm_projects (
    id              UUID PRIMARY KEY,
    organisation_id UUID NOT NULL,
    portfolio_id    UUID NOT NULL,
    programme_id    UUID,
    name            VARCHAR(255) NOT NULL,
    project_code    VARCHAR(50),
    manager_id      UUID NOT NULL,
    sponsor_id      UUID,
    status          VARCHAR(20) NOT NULL,
    health          VARCHAR(10) NOT NULL DEFAULT 'green',
    priority        INTEGER NOT NULL DEFAULT 50,
    phase           VARCHAR(30) NOT NULL DEFAULT 'initiating',
    methodology     VARCHAR(20),
    start_date      DATE,
    target_end_date DATE,
    actual_end_date DATE,
    budget_approved NUMERIC(15,2),
    budget_spent    NUMERIC(15,2) DEFAULT 0,
    budget_currency VARCHAR(3) NOT NULL DEFAULT 'USD',
    percent_complete INTEGER DEFAULT 0,
    work_package_count INTEGER DEFAULT 0,
    open_risks      INTEGER DEFAULT 0,
    last_status_report TIMESTAMPTZ,
    event_version   INTEGER NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_projects_org ON rm_projects(organisation_id);
CREATE INDEX idx_rm_projects_portfolio ON rm_projects(portfolio_id);
CREATE INDEX idx_rm_projects_status ON rm_projects(organisation_id, status);

-- ============================================================
-- READ MODEL: Current work package state
-- Projected from: work_package.* events
-- ============================================================
CREATE TABLE rm_work_packages (
    id              UUID PRIMARY KEY,
    project_id      UUID NOT NULL,
    parent_id       UUID,
    type            VARCHAR(30) NOT NULL,
    title           VARCHAR(500) NOT NULL,
    status          VARCHAR(30) NOT NULL,
    priority        VARCHAR(10) NOT NULL,
    assignee_id     UUID,
    start_date      DATE,
    due_date        DATE,
    estimated_hours NUMERIC(8,2),
    actual_hours    NUMERIC(8,2) DEFAULT 0,
    percent_complete INTEGER DEFAULT 0,
    wbs_code        VARCHAR(50),
    event_version   INTEGER NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_wp_project ON rm_work_packages(project_id);
CREATE INDEX idx_rm_wp_assignee ON rm_work_packages(assignee_id);

-- ============================================================
-- READ MODEL: Resource utilisation dashboard
-- Projected from: resource.*, resource.assigned, resource.unassigned events
-- ============================================================
CREATE TABLE rm_resource_utilisation (
    resource_id     UUID NOT NULL,
    organisation_id UUID NOT NULL,
    display_name    VARCHAR(255) NOT NULL,
    department      VARCHAR(100),
    capacity_hours_per_week NUMERIC(5,2) NOT NULL,
    week_start      DATE NOT NULL,
    allocated_hours NUMERIC(8,2) NOT NULL DEFAULT 0,
    utilisation_pct NUMERIC(5,2) NOT NULL DEFAULT 0,
    project_count   INTEGER NOT NULL DEFAULT 0,
    is_overallocated BOOLEAN NOT NULL DEFAULT false,
    assignment_details JSONB NOT NULL DEFAULT '[]',
    -- [{project_id, project_name, work_package_id, hours, utilisation_pct}]
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (resource_id, week_start)
);

CREATE INDEX idx_rm_util_org_week ON rm_resource_utilisation(organisation_id, week_start);
CREATE INDEX idx_rm_util_overalloc ON rm_resource_utilisation(organisation_id, is_overallocated)
    WHERE is_overallocated = true;

-- ============================================================
-- READ MODEL: Portfolio dashboard summary
-- Projected from: project.*, budget.*, evm.* events
-- ============================================================
CREATE TABLE rm_portfolio_dashboard (
    portfolio_id    UUID NOT NULL,
    organisation_id UUID NOT NULL,
    snapshot_date   DATE NOT NULL,
    total_projects  INTEGER NOT NULL DEFAULT 0,
    projects_green  INTEGER NOT NULL DEFAULT 0,
    projects_amber  INTEGER NOT NULL DEFAULT 0,
    projects_red    INTEGER NOT NULL DEFAULT 0,
    total_budget    NUMERIC(15,2) DEFAULT 0,
    total_spent     NUMERIC(15,2) DEFAULT 0,
    budget_variance_pct NUMERIC(5,2) DEFAULT 0,
    avg_cpi         NUMERIC(6,4),
    avg_spi         NUMERIC(6,4),
    overallocated_resources INTEGER DEFAULT 0,
    open_risks_high INTEGER DEFAULT 0,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (portfolio_id, snapshot_date)
);

CREATE INDEX idx_rm_portfolio_org ON rm_portfolio_dashboard(organisation_id);

-- ============================================================
-- READ MODEL: EVM time series for charting
-- Projected from: evm.snapshot_recorded events
-- ============================================================
CREATE TABLE rm_evm_timeseries (
    project_id      UUID NOT NULL,
    snapshot_date   DATE NOT NULL,
    bcws            NUMERIC(15,2) NOT NULL,
    bcwp            NUMERIC(15,2) NOT NULL,
    acwp            NUMERIC(15,2) NOT NULL,
    cpi             NUMERIC(6,4),
    spi             NUMERIC(6,4),
    eac             NUMERIC(15,2),  -- Estimate at Completion
    etc             NUMERIC(15,2),  -- Estimate to Complete
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (project_id, snapshot_date)
);
```

## Projection Infrastructure

```sql
-- Tracks which events each projector has processed
CREATE TABLE projection_checkpoints (
    projector_name  VARCHAR(100) PRIMARY KEY,
    last_event_id   UUID,
    last_event_at   TIMESTAMPTZ,
    events_processed BIGINT NOT NULL DEFAULT 0,
    lag_ms          INTEGER,  -- current processing lag
    status          VARCHAR(20) NOT NULL DEFAULT 'running',  -- running, paused, rebuilding, failed
    error_message   TEXT,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Dead letter queue for events that fail projection
CREATE TABLE projection_dead_letters (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    projector_name  VARCHAR(100) NOT NULL,
    event_id        UUID NOT NULL,
    event_type      VARCHAR(100) NOT NULL,
    error_message   TEXT NOT NULL,
    retry_count     INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_dead_letters_projector ON projection_dead_letters(projector_name);
```

## Subscriptions & Notifications

```sql
-- Event subscriptions for real-time notifications and AI processing
CREATE TABLE event_subscriptions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subscriber_name VARCHAR(100) NOT NULL,   -- 'ai_health_engine', 'email_notifier', 'webhook_dispatcher'
    event_types     TEXT[] NOT NULL,          -- filter by event type
    filter_criteria JSONB,                   -- additional filters (e.g., organisation_id)
    webhook_url     VARCHAR(500),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Time-Travel Query Examples

```sql
-- Reconstruct project state at a specific point in time
-- "What was the status of Project X on March 15, 2026?"
SELECT payload
FROM events
WHERE stream_id = '{{project_id}}'
  AND stream_type = 'project'
  AND created_at <= '2026-03-15 23:59:59+00'
ORDER BY event_version ASC;
-- Application replays these events to build point-in-time state

-- Find all status changes for a project (full audit trail)
SELECT
    event_type,
    payload->>'previous_status' AS from_status,
    payload->>'new_status' AS to_status,
    payload->>'reason' AS reason,
    metadata->>'user_id' AS changed_by,
    created_at
FROM events
WHERE stream_id = '{{project_id}}'
  AND event_type = 'project.status_changed'
ORDER BY created_at ASC;

-- AI health inference: correlate events across types in a time window
-- "What happened in the 30 days before Project X went red?"
WITH red_event AS (
    SELECT created_at AS went_red_at
    FROM events
    WHERE stream_id = '{{project_id}}'
      AND event_type = 'project.health_assessed'
      AND payload->>'overall_health' = 'red'
    ORDER BY created_at ASC
    LIMIT 1
)
SELECT e.event_type, e.payload, e.created_at
FROM events e, red_event r
WHERE e.stream_id = '{{project_id}}'
  AND e.created_at BETWEEN (r.went_red_at - INTERVAL '30 days') AND r.went_red_at
ORDER BY e.created_at ASC;

-- Portfolio-wide event stream for AI pattern detection
-- "All health deterioration events across the portfolio this quarter"
SELECT
    e.stream_id AS project_id,
    e.payload->>'overall_health' AS health,
    e.payload->>'summary' AS ai_summary,
    e.created_at
FROM events e
JOIN rm_projects p ON p.id = e.stream_id
WHERE p.portfolio_id = '{{portfolio_id}}'
  AND e.event_type = 'project.health_assessed'
  AND e.payload->>'overall_health' IN ('amber', 'red')
  AND e.created_at >= DATE_TRUNC('quarter', CURRENT_DATE)
ORDER BY e.created_at DESC;
```

## RBAC & Multi-Tenancy

```sql
-- RBAC is implemented as read models projected from user/role events
CREATE TABLE rm_users (
    id              UUID PRIMARY KEY,
    organisation_id UUID NOT NULL,
    email           VARCHAR(255) NOT NULL,
    display_name    VARCHAR(255) NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    event_version   INTEGER NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE rm_user_permissions (
    user_id         UUID NOT NULL,
    organisation_id UUID NOT NULL,
    scope_type      VARCHAR(20) NOT NULL,
    scope_id        UUID,
    permission      VARCHAR(100) NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, scope_type, COALESCE(scope_id, '00000000-0000-0000-0000-000000000000'), permission)
);

CREATE INDEX idx_rm_perms_user ON rm_user_permissions(user_id);
CREATE INDEX idx_rm_perms_scope ON rm_user_permissions(scope_type, scope_id);

-- Row-Level Security on read models
ALTER TABLE rm_projects ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON rm_projects
    USING (organisation_id = current_setting('app.current_org_id')::UUID);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store (Write) | 3 | events (partitioned), aggregates, event_type_registry |
| Read Models — Core | 4 | rm_organisations, rm_projects, rm_work_packages, rm_users |
| Read Models — Analytics | 3 | rm_resource_utilisation, rm_portfolio_dashboard, rm_evm_timeseries |
| Read Models — RBAC | 1 | rm_user_permissions |
| Infrastructure | 3 | projection_checkpoints, projection_dead_letters, event_subscriptions |
| **Total** | **14** | Plus monthly event partitions (automated) |

---

## Key Design Decisions

1. **Append-only event store as single source of truth** — all state is derived from events. Read model tables (prefixed `rm_`) are projections that can be rebuilt from scratch by replaying the event stream. This guarantees a complete, tamper-evident audit trail.

2. **Monthly partitioning on the events table** — event stores grow rapidly. PostgreSQL's declarative partitioning by `created_at` range enables efficient pruning of old partitions to cold storage and fast range scans for time-bounded queries.

3. **Optimistic concurrency via stream version** — the unique index on `(stream_id, event_version)` prevents conflicting concurrent writes to the same aggregate, matching the pattern used by EventStoreDB and Marten.

4. **Event type registry with JSON Schema** — enforces payload structure consistency and serves as living documentation of the event catalogue. New event types are added by inserting into the registry rather than altering table schemas.

5. **Read models are denormalised for query performance** — `rm_portfolio_dashboard` pre-aggregates counts, budgets, and health across all projects in a portfolio. This avoids expensive JOINs at query time, at the cost of eventual consistency (typically < 100ms lag).

6. **Projection checkpoints enable exactly-once processing** — each projector tracks its position in the event stream, enabling restart without reprocessing and monitoring of projection lag.

7. **Dead letter queue for failed projections** — events that fail to project are captured rather than blocking the stream, enabling manual inspection and retry without data loss.

8. **AI health inference consumes the event stream directly** — the `project.health_assessed` event type stores AI-generated health scores, confidence levels, and the signals used. The AI engine is just another event subscriber, not a special case.

9. **14 tables total (plus partitions)** — significantly fewer than the normalized model because the event store replaces many single-purpose tables. The complexity moves from schema to application logic (event handlers and projectors).

10. **GDPR compliance via event stream** — Article 15 (right of access) is satisfied by querying all events where `metadata->>'user_id'` matches the data subject. Article 17 (right to erasure) requires crypto-shredding: encrypt PII fields in event payloads with per-user keys, then delete the key to make PII unrecoverable without altering the event stream structure.
