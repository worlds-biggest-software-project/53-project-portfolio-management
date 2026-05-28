# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Project Portfolio Management · Created: 2026-05-12

## Philosophy

This model uses traditional relational columns for stable, frequently queried attributes (names, dates, statuses, foreign keys, financials) and PostgreSQL JSONB columns for variable, domain-specific, or rapidly evolving attributes (custom fields, jurisdiction-specific metadata, integration payloads, AI signal data). The result is a schema that is both queryable and flexible: core PPM operations use indexed relational columns, while project-type-specific or organisation-specific extensions live in JSONB without requiring DDL changes.

This approach directly addresses one of the project's core challenges: PPM tools serve wildly different contexts. A construction company managing capital projects needs different custom fields than a software company tracking agile portfolios, and a European organisation has different compliance metadata than a US defense contractor. Rather than forcing every possible field into the schema (bloating the table with nullable columns) or building an EAV (Entity-Attribute-Value) anti-pattern, the hybrid model keeps the schema lean while accommodating variation through JSONB with GIN indexes.

This is the pattern increasingly adopted by modern SaaS platforms (Shopify's product metadata, Stripe's metadata fields, Linear's custom properties) where the core domain is well-understood but extensibility is a requirement. PostgreSQL's JSONB is not a compromise — with GIN indexes and containment operators, JSONB queries perform comparably to relational columns for the access patterns a PPM tool needs.

**Best for:** Rapid MVP development, multi-market/multi-methodology deployments, and teams that need custom fields per project type or organisation without schema migrations.

**Trade-offs:**
- (+) Fast time-to-market: new custom fields are added at runtime, not via schema migrations
- (+) Per-organisation and per-project-type customisation without schema-per-tenant
- (+) JSONB GIN indexes enable efficient queries on custom field values
- (+) Fewer tables than fully normalised model (18 vs 29)
- (+) Easy to store and query jurisdiction-specific or methodology-specific metadata
- (+) Integration payloads from Jira, Azure DevOps, SAP stored natively without schema mapping
- (-) JSONB fields lack database-level type constraints — validation moves to application code
- (-) JSONB schema documentation requires discipline (no DDL to self-document)
- (-) Complex aggregations across JSONB fields are slower than native columns
- (-) BI tools handle JSONB less naturally than flat columns
- (-) Risk of "JSONB drift" where different records store structurally inconsistent data

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 21504:2022 (Portfolio Management) | Core hierarchy (portfolio/programme/project) is relational; portfolio-specific strategic criteria live in JSONB `config` |
| ISO 21502:2020 (Project Management) | Project lifecycle phases are relational columns; phase-specific checklists and artefacts are JSONB |
| ANSI/EIA-748 (EVM) | EVM core metrics (BCWS, BCWP, ACWP) are relational columns; supplementary EVM data lives in JSONB `evm_details` |
| PMI PMBOK 7th Edition | Methodology-specific fields (agile velocity, waterfall stage gates) coexist via JSONB `methodology_config` |
| JSON Schema Draft 2020-12 | JSONB column schemas are documented and validated using JSON Schema at the application layer |
| OpenAPI 3.1 | API responses expose JSONB fields with JSON Schema definitions for client validation |
| ISO 3166-1 | `jurisdiction` column is relational (indexed); jurisdiction-specific compliance metadata is JSONB |

---

## Organisation, Users & RBAC

```sql
CREATE TABLE organisations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    domain          VARCHAR(255),
    timezone        VARCHAR(50) NOT NULL DEFAULT 'UTC',
    locale          VARCHAR(10) NOT NULL DEFAULT 'en',
    subscription_tier VARCHAR(20) NOT NULL DEFAULT 'free',
    -- JSONB for org-specific configuration that varies widely
    config          JSONB NOT NULL DEFAULT '{}',
    -- config example: {
    --   "fiscal_year_start_month": 4,
    --   "default_currency": "GBP",
    --   "enabled_modules": ["evm", "risk", "agile"],
    --   "custom_project_statuses": ["discovery", "alpha", "beta", "live"],
    --   "branding": {"logo_url": "...", "primary_color": "#1a73e8"}
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    email           VARCHAR(255) NOT NULL,
    display_name    VARCHAR(255) NOT NULL,
    avatar_url      VARCHAR(500),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    -- JSONB for user preferences and identity provider metadata
    profile         JSONB NOT NULL DEFAULT '{}',
    -- profile example: {
    --   "scim_external_id": "ext-123",
    --   "timezone": "Europe/London",
    --   "locale": "en-GB",
    --   "notification_prefs": {"email": true, "slack": false},
    --   "skills": ["java", "project-management", "risk-analysis"],
    --   "certifications": ["PMP", "PRINCE2 Practitioner"]
    -- }
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, email)
);

CREATE INDEX idx_users_org ON users(organisation_id);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_skills ON users USING GIN ((profile->'skills'));

CREATE TABLE roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    name            VARCHAR(100) NOT NULL,
    permissions     JSONB NOT NULL DEFAULT '[]',
    -- permissions example: [
    --   {"resource": "project", "actions": ["read", "write", "delete"]},
    --   {"resource": "portfolio", "actions": ["read"]},
    --   {"resource": "budget", "actions": ["read", "approve"], "conditions": {"max_amount": 50000}}
    -- ]
    is_system       BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, name)
);

CREATE TABLE user_roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role_id         UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    scope_type      VARCHAR(20) NOT NULL DEFAULT 'organisation',
    scope_id        UUID,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (user_id, role_id, scope_type, COALESCE(scope_id, '00000000-0000-0000-0000-000000000000'))
);

CREATE INDEX idx_user_roles_user ON user_roles(user_id);
```

## Portfolio Hierarchy

```sql
CREATE TABLE portfolios (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    owner_id        UUID NOT NULL REFERENCES users(id),
    status          VARCHAR(20) NOT NULL DEFAULT 'active',
    budget_currency VARCHAR(3) NOT NULL DEFAULT 'USD',
    -- JSONB for portfolio-specific strategy and scoring configuration
    config          JSONB NOT NULL DEFAULT '{}',
    -- config example: {
    --   "strategic_objectives": [
    --     {"id": "obj-1", "name": "Revenue Growth", "weight": 0.4},
    --     {"id": "obj-2", "name": "Cost Reduction", "weight": 0.3},
    --     {"id": "obj-3", "name": "Risk Mitigation", "weight": 0.3}
    --   ],
    --   "scoring_criteria": [
    --     {"id": "sc-1", "name": "Strategic Alignment", "weight": 0.3, "max_score": 10},
    --     {"id": "sc-2", "name": "ROI Potential", "weight": 0.25, "max_score": 10},
    --     {"id": "sc-3", "name": "Technical Feasibility", "weight": 0.25, "max_score": 10},
    --     {"id": "sc-4", "name": "Resource Availability", "weight": 0.2, "max_score": 10}
    --   ],
    --   "fiscal_year_start": "2026-04-01",
    --   "governance_model": "stage_gate"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_portfolios_org ON portfolios(organisation_id);

CREATE TABLE projects (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    portfolio_id    UUID NOT NULL REFERENCES portfolios(id) ON DELETE CASCADE,
    programme_id    UUID,   -- optional grouping; no separate programmes table needed for MVP
    name            VARCHAR(255) NOT NULL,
    project_code    VARCHAR(50),
    manager_id      UUID NOT NULL REFERENCES users(id),
    status          VARCHAR(20) NOT NULL DEFAULT 'draft',
    health          VARCHAR(10) NOT NULL DEFAULT 'green',
    priority_score  NUMERIC(6,2) DEFAULT 0,
    phase           VARCHAR(30) NOT NULL DEFAULT 'initiating',
    methodology     VARCHAR(20),
    start_date      DATE,
    target_end_date DATE,
    actual_end_date DATE,
    jurisdiction    VARCHAR(2),  -- ISO 3166-1 alpha-2

    -- Financial fields (relational for aggregation performance)
    budget_approved NUMERIC(15,2),
    budget_spent    NUMERIC(15,2) DEFAULT 0,
    budget_currency VARCHAR(3) NOT NULL DEFAULT 'USD',

    -- JSONB for everything that varies by methodology, project type, or jurisdiction
    metadata        JSONB NOT NULL DEFAULT '{}',
    -- metadata example (agile project): {
    --   "methodology_config": {
    --     "sprint_length_days": 14,
    --     "velocity_avg": 42,
    --     "story_points_total": 340,
    --     "story_points_done": 180
    --   },
    --   "scoring": {
    --     "strategic_alignment": 8,
    --     "roi_potential": 7,
    --     "technical_feasibility": 9,
    --     "resource_availability": 5,
    --     "weighted_score": 7.35
    --   },
    --   "tags": ["cloud-migration", "q3-priority"],
    --   "sponsor_id": "uuid",
    --   "custom_fields": {
    --     "business_unit": "Engineering",
    --     "cost_centre": "CC-4200",
    --     "compliance_required": true
    --   }
    -- }

    -- metadata example (capital project with EVM): {
    --   "methodology_config": {
    --     "wbs_levels": 5,
    --     "evm_enabled": true,
    --     "baseline_count": 3
    --   },
    --   "jurisdiction_compliance": {
    --     "country": "US",
    --     "evm_required": true,
    --     "far_clause": "52.234-4",
    --     "contract_type": "CPFF"
    --   },
    --   "custom_fields": {
    --     "contract_number": "W911NF-26-C-0042",
    --     "contracting_officer": "Jane Smith"
    --   }
    -- }

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, project_code)
);

CREATE INDEX idx_projects_portfolio ON projects(portfolio_id);
CREATE INDEX idx_projects_org_status ON projects(organisation_id, status);
CREATE INDEX idx_projects_manager ON projects(manager_id);
CREATE INDEX idx_projects_health ON projects(organisation_id, health);
CREATE INDEX idx_projects_metadata ON projects USING GIN (metadata);
CREATE INDEX idx_projects_tags ON projects USING GIN ((metadata->'tags'));
```

## Work Packages

```sql
CREATE TABLE work_packages (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    parent_id       UUID REFERENCES work_packages(id) ON DELETE SET NULL,
    type            VARCHAR(30) NOT NULL DEFAULT 'task',
    title           VARCHAR(500) NOT NULL,
    description     TEXT,
    status          VARCHAR(30) NOT NULL DEFAULT 'new',
    priority        VARCHAR(10) NOT NULL DEFAULT 'medium',
    assignee_id     UUID REFERENCES users(id),
    start_date      DATE,
    due_date        DATE,
    estimated_hours NUMERIC(8,2),
    actual_hours    NUMERIC(8,2) DEFAULT 0,
    percent_complete INTEGER NOT NULL DEFAULT 0 CHECK (percent_complete BETWEEN 0 AND 100),
    sort_order      INTEGER NOT NULL DEFAULT 0,

    -- JSONB for work-package-type-specific fields
    metadata        JSONB NOT NULL DEFAULT '{}',
    -- metadata example (user_story): {
    --   "story_points": 5,
    --   "acceptance_criteria": ["AC1: ...", "AC2: ..."],
    --   "sprint_id": "sprint-14",
    --   "epic_id": "uuid"
    -- }
    -- metadata example (milestone): {
    --   "gate_type": "phase_gate",
    --   "required_approvers": ["uuid1", "uuid2"],
    --   "artefacts_required": ["business_case", "risk_register"]
    -- }
    -- metadata example (EVM-tracked task): {
    --   "wbs_code": "1.2.3.4",
    --   "planned_value": 15000,
    --   "earned_value": 12000,
    --   "actual_cost": 13500
    -- }

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_wp_project ON work_packages(project_id);
CREATE INDEX idx_wp_parent ON work_packages(parent_id);
CREATE INDEX idx_wp_assignee ON work_packages(assignee_id);
CREATE INDEX idx_wp_status ON work_packages(project_id, status);
CREATE INDEX idx_wp_metadata ON work_packages USING GIN (metadata);

CREATE TABLE work_package_dependencies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    predecessor_id  UUID NOT NULL REFERENCES work_packages(id) ON DELETE CASCADE,
    successor_id    UUID NOT NULL REFERENCES work_packages(id) ON DELETE CASCADE,
    dependency_type VARCHAR(5) NOT NULL DEFAULT 'FS',
    lag_days        INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (predecessor_id, successor_id)
);
```

## Resources & Assignments

```sql
CREATE TABLE resources (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    user_id         UUID REFERENCES users(id),
    display_name    VARCHAR(255) NOT NULL,
    resource_type   VARCHAR(20) NOT NULL DEFAULT 'person',
    department      VARCHAR(100),
    cost_rate_hourly NUMERIC(10,2),
    capacity_hours_per_week NUMERIC(5,2) NOT NULL DEFAULT 40.0,
    is_active       BOOLEAN NOT NULL DEFAULT true,

    -- JSONB for skills, certifications, preferences
    profile         JSONB NOT NULL DEFAULT '{}',
    -- profile example: {
    --   "skills": [
    --     {"name": "java", "level": "expert", "years": 8},
    --     {"name": "project-management", "level": "intermediate", "years": 3}
    --   ],
    --   "certifications": ["PMP", "AWS Solutions Architect"],
    --   "location": {"country": "GB", "timezone": "Europe/London"},
    --   "working_hours": {"mon": [9,17], "tue": [9,17], "wed": [9,17], "thu": [9,17], "fri": [9,13]}
    -- }

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_resources_org ON resources(organisation_id);
CREATE INDEX idx_resources_skills ON resources USING GIN ((profile->'skills'));

CREATE TABLE resource_assignments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    resource_id     UUID NOT NULL REFERENCES resources(id) ON DELETE CASCADE,
    work_package_id UUID NOT NULL REFERENCES work_packages(id) ON DELETE CASCADE,
    allocated_hours NUMERIC(8,2),
    utilisation_pct NUMERIC(5,2) DEFAULT 100.0,
    start_date      DATE,
    end_date        DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (resource_id, work_package_id)
);

CREATE INDEX idx_assignments_resource ON resource_assignments(resource_id);
CREATE INDEX idx_assignments_dates ON resource_assignments(start_date, end_date);

CREATE TABLE resource_calendar_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    resource_id     UUID NOT NULL REFERENCES resources(id) ON DELETE CASCADE,
    event_type      VARCHAR(20) NOT NULL,
    title           VARCHAR(255),
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,
    recurrence_rule VARCHAR(255),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_cal_resource ON resource_calendar_events(resource_id);
```

## Financial & EVM

```sql
CREATE TABLE financial_entries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    entry_type      VARCHAR(20) NOT NULL,  -- budget, cost, time, forecast
    category        VARCHAR(30) NOT NULL,  -- capital, opex, labour, material, contractor
    amount          NUMERIC(15,2) NOT NULL,
    currency        VARCHAR(3) NOT NULL DEFAULT 'USD',
    period_date     DATE NOT NULL,
    description     VARCHAR(500),
    recorded_by     UUID REFERENCES users(id),

    -- JSONB for entry-type-specific details
    details         JSONB NOT NULL DEFAULT '{}',
    -- details example (cost): {
    --   "work_package_id": "uuid",
    --   "vendor": "Acme Consulting",
    --   "invoice_ref": "INV-2026-0042",
    --   "erp_sync": {"sap_doc_id": "500012345", "synced_at": "2026-06-15T10:30:00Z"}
    -- }
    -- details example (evm_snapshot): {
    --   "baseline_id": "uuid",
    --   "bcws": 150000, "bcwp": 135000, "acwp": 142000,
    --   "cpi": 0.9507, "spi": 0.9000,
    --   "eac": 526250, "etc": 384250
    -- }

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_financial_project ON financial_entries(project_id);
CREATE INDEX idx_financial_type ON financial_entries(entry_type, period_date);
CREATE INDEX idx_financial_details ON financial_entries USING GIN (details);
```

## Risks

```sql
CREATE TABLE risks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    title           VARCHAR(500) NOT NULL,
    description     TEXT,
    category        VARCHAR(50),
    probability     VARCHAR(10) NOT NULL DEFAULT 'medium',
    impact          VARCHAR(10) NOT NULL DEFAULT 'medium',
    status          VARCHAR(20) NOT NULL DEFAULT 'open',
    owner_id        UUID REFERENCES users(id),
    mitigation_plan TEXT,

    -- JSONB for risk-specific metadata and history
    metadata        JSONB NOT NULL DEFAULT '{}',
    -- metadata example: {
    --   "risk_score": 12,
    --   "financial_exposure": 75000,
    --   "related_risks": ["uuid1", "uuid2"],
    --   "review_history": [
    --     {"date": "2026-06-01", "reviewer": "uuid", "probability": "medium", "impact": "high"},
    --     {"date": "2026-07-01", "reviewer": "uuid", "probability": "low", "impact": "medium"}
    --   ]
    -- }

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_risks_project ON risks(project_id);
CREATE INDEX idx_risks_status ON risks(project_id, status);
```

## AI Health & Status Reporting

```sql
CREATE TABLE health_assessments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    assessed_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    overall_health  VARCHAR(10) NOT NULL,
    source          VARCHAR(10) NOT NULL DEFAULT 'ai',  -- ai, manual

    -- JSONB for rich AI signal data
    assessment      JSONB NOT NULL DEFAULT '{}',
    -- assessment example: {
    --   "schedule_health": "amber",
    --   "budget_health": "green",
    --   "resource_health": "red",
    --   "confidence": 0.82,
    --   "signals": {
    --     "budget_burn_rate": {"value": 0.92, "trend": "stable", "weight": 0.2},
    --     "milestone_completion": {"value": 0.75, "trend": "declining", "weight": 0.25},
    --     "action_item_closure": {"value": 0.60, "trend": "declining", "weight": 0.15},
    --     "resource_utilisation": {"value": 1.15, "trend": "increasing", "weight": 0.2},
    --     "status_update_sentiment": {"value": 0.45, "trend": "declining", "weight": 0.1},
    --     "commit_frequency": {"value": 0.85, "trend": "stable", "weight": 0.1}
    --   },
    --   "summary": "Schedule pressure from 2 overallocated engineers...",
    --   "recommendations": [
    --     "Reassign 20 hours from Project B to relieve resource pressure",
    --     "Review milestone M-12 feasibility with tech lead"
    --   ]
    -- }

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_health_project ON health_assessments(project_id, assessed_at DESC);

CREATE TABLE status_reports (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    report_date     DATE NOT NULL,
    author_id       UUID REFERENCES users(id),
    ai_generated    BOOLEAN NOT NULL DEFAULT false,

    -- JSONB for flexible report structure
    content         JSONB NOT NULL DEFAULT '{}',
    -- content example: {
    --   "executive_summary": "Project on track for Q3 delivery...",
    --   "period": {"start": "2026-06-01", "end": "2026-06-30"},
    --   "accomplishments": ["Completed module A integration", "Passed security review"],
    --   "planned_activities": ["Begin UAT", "Deploy to staging"],
    --   "issues": [{"title": "API latency", "severity": "medium", "owner": "uuid"}],
    --   "metrics": {"percent_complete": 65, "budget_consumed_pct": 55, "risks_open": 3}
    -- }

    published       BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_status_reports_project ON status_reports(project_id, report_date DESC);
```

## Audit & Integration

```sql
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    user_id         UUID,
    entity_type     VARCHAR(50) NOT NULL,
    entity_id       UUID NOT NULL,
    action          VARCHAR(20) NOT NULL,
    changes         JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_org ON audit_log(organisation_id, created_at);

CREATE TABLE integrations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    provider        VARCHAR(50) NOT NULL,
    display_name    VARCHAR(255) NOT NULL,
    config          JSONB NOT NULL DEFAULT '{}',
    credentials_ref VARCHAR(255),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_sync_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE external_links (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    integration_id  UUID NOT NULL REFERENCES integrations(id) ON DELETE CASCADE,
    entity_type     VARCHAR(50) NOT NULL,
    entity_id       UUID NOT NULL,
    external_id     VARCHAR(255) NOT NULL,
    external_url    VARCHAR(500),
    -- JSONB for provider-specific sync state
    sync_data       JSONB NOT NULL DEFAULT '{}',
    -- sync_data example (Jira): {
    --   "jira_key": "PROJ-42",
    --   "jira_type": "Story",
    --   "jira_status": "In Progress",
    --   "last_jira_update": "2026-06-15T14:30:00Z",
    --   "field_mapping": {"status": "jira_status", "assignee": "jira_assignee"}
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ext_entity ON external_links(entity_type, entity_id);
```

## JSONB Query Examples

```sql
-- Find all projects tagged "cloud-migration" in a portfolio
SELECT id, name, status, health, priority_score
FROM projects
WHERE portfolio_id = '{{portfolio_id}}'
  AND metadata->'tags' ? 'cloud-migration';

-- Find all resources with "java" skill at "expert" level
SELECT id, display_name, profile->'skills' AS skills
FROM resources
WHERE organisation_id = '{{org_id}}'
  AND profile->'skills' @> '[{"name": "java", "level": "expert"}]';

-- Aggregate custom field across projects (e.g., by business unit)
SELECT
    metadata->'custom_fields'->>'business_unit' AS business_unit,
    COUNT(*) AS project_count,
    SUM(budget_approved) AS total_budget,
    AVG(priority_score) AS avg_priority
FROM projects
WHERE organisation_id = '{{org_id}}'
  AND status = 'active'
GROUP BY metadata->'custom_fields'->>'business_unit';

-- Find projects with EVM enabled and CPI below 0.9
SELECT p.id, p.name, f.details->'cpi' AS cpi
FROM projects p
JOIN financial_entries f ON f.project_id = p.id
WHERE p.organisation_id = '{{org_id}}'
  AND p.metadata @> '{"methodology_config": {"evm_enabled": true}}'
  AND f.entry_type = 'evm_snapshot'
  AND (f.details->>'cpi')::NUMERIC < 0.9
  AND f.period_date = (SELECT MAX(period_date) FROM financial_entries WHERE project_id = p.id AND entry_type = 'evm_snapshot');
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organisation & RBAC | 4 | organisations, users, roles, user_roles |
| Portfolio & Projects | 2 | portfolios, projects (programmes as JSONB grouping) |
| Work Packages | 2 | work_packages, work_package_dependencies |
| Resources | 3 | resources, resource_assignments, resource_calendar_events |
| Financial & EVM | 1 | financial_entries (unified with entry_type discriminator) |
| Risk | 1 | risks |
| AI & Reporting | 2 | health_assessments, status_reports |
| Audit & Integration | 3 | audit_log, integrations, external_links |
| **Total** | **18** | |

---

## Key Design Decisions

1. **JSONB for variability, relational for queryability** — fields that are queried in WHERE, JOIN, GROUP BY, or ORDER BY are relational columns. Fields that vary by project type, methodology, jurisdiction, or organisation are JSONB. This is a conscious, principled split, not "dump everything in JSONB."

2. **GIN indexes on JSONB columns** — every JSONB column that will be queried gets a GIN index (`USING GIN`). The `@>` containment operator and `?` existence operator leverage GIN indexes efficiently, with performance comparable to B-tree indexes on relational columns for most access patterns.

3. **Unified `financial_entries` table with type discriminator** — instead of separate `budgets`, `cost_entries`, `time_entries`, and `evm_snapshots` tables, a single table with `entry_type` and JSONB `details` handles all financial data. This simplifies financial aggregation queries while keeping the schema lean.

4. **No separate `programmes` table** — programmes are an optional grouping stored as `programme_id` on projects. If programme-level governance grows complex, it can be promoted to a full table later. For MVP, this reduces table count without losing the concept.

5. **Custom fields without EAV** — the `metadata->'custom_fields'` pattern avoids the Entity-Attribute-Value anti-pattern while providing the same flexibility. Custom fields are defined per organisation in `organisations.config` and stored per project in `projects.metadata`. JSON Schema validation at the application layer enforces structure.

6. **AI health assessment as structured JSONB** — the `health_assessments.assessment` JSONB column stores the full signal decomposition (budget burn rate, milestone completion, sentiment scores, confidence levels, recommendations). This is inherently variable as the AI model evolves, making JSONB the right choice over fixed columns.

7. **Integration sync state in JSONB** — different integration providers (Jira, Azure DevOps, SAP, GitHub) have different sync state requirements. JSONB `sync_data` on `external_links` accommodates this without provider-specific columns.

8. **18 tables total** — 38% fewer tables than the normalized model while maintaining the same feature coverage. The reduction comes from JSONB absorbing variability that would otherwise require additional tables (scoring_criteria, scoring_models, baseline_snapshots, governance_gates, etc.).

9. **JSON Schema for documentation and validation** — every JSONB column has an associated JSON Schema (not stored in the database, but in the application's schema registry) that documents the expected structure and enables validation at the API layer. This mitigates the "JSONB drift" risk.

10. **Partitioned audit log** — `audit_log` is partitioned by `created_at` for the same storage management benefits as the event-sourced model, but here it is a secondary record rather than the source of truth.
