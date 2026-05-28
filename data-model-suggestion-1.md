# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Project Portfolio Management · Created: 2026-05-12

## Philosophy

This model follows classical relational database design: every domain concept gets its own table, relationships are expressed through foreign keys, and data integrity is enforced at the database level. The schema is designed to map directly onto the ISO 21500 family of standards (ISO 21500, 21502, 21503, 21504, 21505), with a clear portfolio > programme > project > work package hierarchy reflected in the table structure.

The normalized approach prioritises data consistency and query flexibility. Because every attribute lives in a dedicated column with proper types and constraints, the database enforces business rules (a project must belong to a portfolio, a resource assignment must reference a valid resource and a valid work package) without relying on application code. This is the pattern used by mature PPM tools like OpenProject and Oracle Primavera P6.

The trade-off is schema rigidity: adding new entity types or custom fields requires DDL changes. This model works best when the domain is well-understood up front and the primary concern is data integrity and reporting accuracy rather than schema evolution speed.

**Best for:** Organisations that value data integrity, complex cross-entity reporting, and alignment with ISO/PMI standards over rapid schema evolution.

**Trade-offs:**
- (+) Maximum data integrity via foreign keys, check constraints, and proper types
- (+) Complex multi-table JOINs are efficient and well-understood by BI tools
- (+) Direct mapping to ISO 21504 portfolio/programme/project hierarchy
- (+) Earned Value Management calculations are straightforward with dedicated columns
- (-) Adding custom fields requires schema migrations
- (-) Higher table count increases migration complexity
- (-) Less flexible for jurisdiction-specific or project-type-specific attributes
- (-) Schema changes must be coordinated across all tenants in a multi-tenant deployment

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 21504:2022 (Portfolio Management) | Core hierarchy: `portfolios` > `programmes` > `projects` maps directly to ISO 21504 portfolio component structure |
| ISO 21502:2020 (Project Management) | Project lifecycle phases (initiating, planning, performing, closing) modelled in `project_phases` table |
| ISO 21505:2017 (Governance) | `governance_gates` and `gate_reviews` tables implement stage-gate governance per ISO 21505 |
| PMI PMBOK 7th Edition | Knowledge areas and process groups inform the entity breakdown; risk, resource, schedule, cost management each get dedicated tables |
| ANSI/EIA-748 (EVM) | `evm_snapshots` table stores periodic BCWS, BCWP, ACWP with derived CPI/SPI per the 32 EVMS guidelines |
| RFC 5545 (iCalendar) | `resource_calendars` table stores availability in a structure compatible with iCalendar VEVENT/VFREEBUSY export |
| ISO 3166-1 | `jurisdictions` reference table uses ISO 3166-1 alpha-2 country codes |
| SCIM 2.0 (RFC 7643) | `users` table schema aligns with SCIM Core User attributes for identity provisioning |

---

## Organisation & Multi-Tenancy

```sql
-- Tenant isolation via organisation_id on every row
CREATE TABLE organisations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    domain          VARCHAR(255),
    timezone        VARCHAR(50) NOT NULL DEFAULT 'UTC',
    locale          VARCHAR(10) NOT NULL DEFAULT 'en',
    subscription_tier VARCHAR(20) NOT NULL DEFAULT 'free',
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    email           VARCHAR(255) NOT NULL,
    display_name    VARCHAR(255) NOT NULL,
    scim_external_id VARCHAR(255),          -- SCIM 2.0 externalId for identity provisioning
    avatar_url      VARCHAR(500),
    timezone        VARCHAR(50),
    locale          VARCHAR(10),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, email)
);

CREATE INDEX idx_users_org ON users(organisation_id);
CREATE INDEX idx_users_email ON users(email);

-- Role-Based Access Control
CREATE TABLE roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    name            VARCHAR(100) NOT NULL,
    description     TEXT,
    is_system       BOOLEAN NOT NULL DEFAULT false,  -- true for built-in roles
    permissions     TEXT[] NOT NULL DEFAULT '{}',     -- array of permission strings
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, name)
);

CREATE TABLE user_roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role_id         UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    scope_type      VARCHAR(20) NOT NULL DEFAULT 'organisation',  -- organisation, portfolio, project
    scope_id        UUID,  -- NULL for org-wide, portfolio_id or project_id for scoped
    granted_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (user_id, role_id, scope_type, scope_id)
);

CREATE INDEX idx_user_roles_user ON user_roles(user_id);
CREATE INDEX idx_user_roles_scope ON user_roles(scope_type, scope_id);
```

## Portfolio & Programme Hierarchy (ISO 21504)

```sql
CREATE TABLE portfolios (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    owner_id        UUID NOT NULL REFERENCES users(id),
    status          VARCHAR(20) NOT NULL DEFAULT 'active',  -- active, archived, closed
    strategic_objectives TEXT[],
    fiscal_year_start DATE,
    budget_currency VARCHAR(3) NOT NULL DEFAULT 'USD',  -- ISO 4217
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_portfolios_org ON portfolios(organisation_id);

CREATE TABLE programmes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    portfolio_id    UUID NOT NULL REFERENCES portfolios(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    manager_id      UUID NOT NULL REFERENCES users(id),
    status          VARCHAR(20) NOT NULL DEFAULT 'active',
    start_date      DATE,
    target_end_date DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_programmes_portfolio ON programmes(portfolio_id);

CREATE TABLE projects (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    portfolio_id    UUID NOT NULL REFERENCES portfolios(id) ON DELETE CASCADE,
    programme_id    UUID REFERENCES programmes(id) ON DELETE SET NULL,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    project_code    VARCHAR(50),
    manager_id      UUID NOT NULL REFERENCES users(id),
    sponsor_id      UUID REFERENCES users(id),
    status          VARCHAR(20) NOT NULL DEFAULT 'draft',
    -- draft, planning, active, on_hold, completed, cancelled
    health          VARCHAR(10) NOT NULL DEFAULT 'green',  -- green, amber, red
    priority        INTEGER NOT NULL DEFAULT 50,  -- 0-100 scoring
    phase           VARCHAR(30) NOT NULL DEFAULT 'initiating',
    -- initiating, planning, executing, closing (ISO 21502)
    methodology     VARCHAR(20),  -- waterfall, agile, hybrid
    start_date      DATE,
    target_end_date DATE,
    actual_end_date DATE,
    budget_approved NUMERIC(15,2),
    budget_currency VARCHAR(3) NOT NULL DEFAULT 'USD',
    jurisdiction    VARCHAR(2),  -- ISO 3166-1 alpha-2
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, project_code)
);

CREATE INDEX idx_projects_portfolio ON projects(portfolio_id);
CREATE INDEX idx_projects_programme ON projects(programme_id);
CREATE INDEX idx_projects_org_status ON projects(organisation_id, status);
CREATE INDEX idx_projects_manager ON projects(manager_id);
```

## Portfolio Scoring & Prioritisation

```sql
CREATE TABLE scoring_models (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    portfolio_id    UUID NOT NULL REFERENCES portfolios(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE scoring_criteria (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    scoring_model_id UUID NOT NULL REFERENCES scoring_models(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    weight          NUMERIC(5,2) NOT NULL DEFAULT 1.0,  -- weighting factor
    min_score       INTEGER NOT NULL DEFAULT 0,
    max_score       INTEGER NOT NULL DEFAULT 10,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE project_scores (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    scoring_model_id UUID NOT NULL REFERENCES scoring_models(id) ON DELETE CASCADE,
    criterion_id    UUID NOT NULL REFERENCES scoring_criteria(id) ON DELETE CASCADE,
    score           INTEGER NOT NULL,
    scored_by       UUID NOT NULL REFERENCES users(id),
    notes           TEXT,
    scored_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, scoring_model_id, criterion_id)
);

CREATE INDEX idx_project_scores_project ON project_scores(project_id);
```

## Work Packages & Scheduling

```sql
CREATE TABLE work_packages (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    parent_id       UUID REFERENCES work_packages(id) ON DELETE SET NULL,
    type            VARCHAR(30) NOT NULL DEFAULT 'task',
    -- task, milestone, deliverable, user_story, bug, epic
    title           VARCHAR(500) NOT NULL,
    description     TEXT,
    status          VARCHAR(30) NOT NULL DEFAULT 'new',
    -- new, in_progress, blocked, review, done, cancelled
    priority        VARCHAR(10) NOT NULL DEFAULT 'medium',
    -- critical, high, medium, low
    assignee_id     UUID REFERENCES users(id),
    reporter_id     UUID REFERENCES users(id),
    start_date      DATE,
    due_date        DATE,
    estimated_hours NUMERIC(8,2),
    actual_hours    NUMERIC(8,2) DEFAULT 0,
    percent_complete INTEGER NOT NULL DEFAULT 0 CHECK (percent_complete BETWEEN 0 AND 100),
    wbs_code        VARCHAR(50),  -- Work Breakdown Structure code
    sort_order      INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_wp_project ON work_packages(project_id);
CREATE INDEX idx_wp_parent ON work_packages(parent_id);
CREATE INDEX idx_wp_assignee ON work_packages(assignee_id);
CREATE INDEX idx_wp_status ON work_packages(project_id, status);

CREATE TABLE work_package_dependencies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    predecessor_id  UUID NOT NULL REFERENCES work_packages(id) ON DELETE CASCADE,
    successor_id    UUID NOT NULL REFERENCES work_packages(id) ON DELETE CASCADE,
    dependency_type VARCHAR(5) NOT NULL DEFAULT 'FS',
    -- FS (finish-to-start), FF, SS, SF
    lag_days        INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (predecessor_id, successor_id)
);

CREATE INDEX idx_wp_dep_predecessor ON work_package_dependencies(predecessor_id);
CREATE INDEX idx_wp_dep_successor ON work_package_dependencies(successor_id);
```

## Baselines & Earned Value Management (ANSI/EIA-748)

```sql
CREATE TABLE baselines (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    baseline_date   DATE NOT NULL,
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE baseline_snapshots (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    baseline_id     UUID NOT NULL REFERENCES baselines(id) ON DELETE CASCADE,
    work_package_id UUID NOT NULL REFERENCES work_packages(id) ON DELETE CASCADE,
    planned_start   DATE,
    planned_end     DATE,
    planned_hours   NUMERIC(8,2),
    planned_cost    NUMERIC(15,2),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (baseline_id, work_package_id)
);

CREATE TABLE evm_snapshots (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    baseline_id     UUID NOT NULL REFERENCES baselines(id) ON DELETE CASCADE,
    snapshot_date   DATE NOT NULL,
    -- Budgeted Cost of Work Scheduled (Planned Value)
    bcws            NUMERIC(15,2) NOT NULL,
    -- Budgeted Cost of Work Performed (Earned Value)
    bcwp            NUMERIC(15,2) NOT NULL,
    -- Actual Cost of Work Performed (Actual Cost)
    acwp            NUMERIC(15,2) NOT NULL,
    -- Derived metrics (stored for query performance)
    cpi             NUMERIC(6,4) GENERATED ALWAYS AS (
                        CASE WHEN acwp > 0 THEN bcwp / acwp ELSE NULL END
                    ) STORED,
    spi             NUMERIC(6,4) GENERATED ALWAYS AS (
                        CASE WHEN bcws > 0 THEN bcwp / bcws ELSE NULL END
                    ) STORED,
    cost_variance   NUMERIC(15,2) GENERATED ALWAYS AS (bcwp - acwp) STORED,
    schedule_variance NUMERIC(15,2) GENERATED ALWAYS AS (bcwp - bcws) STORED,
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, baseline_id, snapshot_date)
);

CREATE INDEX idx_evm_project_date ON evm_snapshots(project_id, snapshot_date);
```

## Resource Management

```sql
CREATE TABLE resources (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    user_id         UUID REFERENCES users(id),  -- NULL for external/contractor resources
    display_name    VARCHAR(255) NOT NULL,
    email           VARCHAR(255),
    resource_type   VARCHAR(20) NOT NULL DEFAULT 'person',  -- person, equipment, material
    department      VARCHAR(100),
    job_title       VARCHAR(200),
    cost_rate_hourly NUMERIC(10,2),
    cost_currency   VARCHAR(3) DEFAULT 'USD',
    capacity_hours_per_week NUMERIC(5,2) NOT NULL DEFAULT 40.0,
    skills          TEXT[],
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_resources_org ON resources(organisation_id);
CREATE INDEX idx_resources_user ON resources(user_id);

CREATE TABLE resource_assignments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    resource_id     UUID NOT NULL REFERENCES resources(id) ON DELETE CASCADE,
    work_package_id UUID NOT NULL REFERENCES work_packages(id) ON DELETE CASCADE,
    role_on_task    VARCHAR(50),  -- lead, contributor, reviewer
    allocated_hours NUMERIC(8,2),
    start_date      DATE,
    end_date        DATE,
    utilisation_pct NUMERIC(5,2) DEFAULT 100.0,  -- percentage of capacity allocated
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (resource_id, work_package_id)
);

CREATE INDEX idx_assignments_resource ON resource_assignments(resource_id);
CREATE INDEX idx_assignments_wp ON resource_assignments(work_package_id);

-- Resource leave and unavailability (RFC 5545 compatible)
CREATE TABLE resource_calendars (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    resource_id     UUID NOT NULL REFERENCES resources(id) ON DELETE CASCADE,
    event_type      VARCHAR(20) NOT NULL,  -- leave, public_holiday, training, unavailable
    title           VARCHAR(255),
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,
    is_all_day      BOOLEAN NOT NULL DEFAULT true,
    recurrence_rule VARCHAR(255),  -- RFC 5545 RRULE format
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_res_cal_resource ON resource_calendars(resource_id);
CREATE INDEX idx_res_cal_dates ON resource_calendars(start_date, end_date);
```

## Financial Management

```sql
CREATE TABLE budgets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    fiscal_year     INTEGER NOT NULL,
    budget_type     VARCHAR(20) NOT NULL DEFAULT 'capital',  -- capital, opex
    approved_amount NUMERIC(15,2) NOT NULL,
    currency        VARCHAR(3) NOT NULL DEFAULT 'USD',
    approved_by     UUID REFERENCES users(id),
    approved_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, fiscal_year, budget_type)
);

CREATE TABLE cost_entries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    work_package_id UUID REFERENCES work_packages(id),
    budget_id       UUID REFERENCES budgets(id),
    cost_type       VARCHAR(30) NOT NULL,  -- labour, material, contractor, travel, license
    description     VARCHAR(500),
    amount          NUMERIC(15,2) NOT NULL,
    currency        VARCHAR(3) NOT NULL DEFAULT 'USD',
    incurred_date   DATE NOT NULL,
    recorded_by     UUID NOT NULL REFERENCES users(id),
    vendor          VARCHAR(255),
    invoice_ref     VARCHAR(100),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_costs_project ON cost_entries(project_id);
CREATE INDEX idx_costs_date ON cost_entries(incurred_date);

CREATE TABLE time_entries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    resource_id     UUID NOT NULL REFERENCES resources(id) ON DELETE CASCADE,
    work_package_id UUID NOT NULL REFERENCES work_packages(id) ON DELETE CASCADE,
    hours           NUMERIC(5,2) NOT NULL CHECK (hours > 0),
    work_date       DATE NOT NULL,
    description     TEXT,
    billable        BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_time_resource ON time_entries(resource_id);
CREATE INDEX idx_time_wp ON time_entries(work_package_id);
CREATE INDEX idx_time_date ON time_entries(work_date);
```

## Risk Management

```sql
CREATE TABLE risks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    title           VARCHAR(500) NOT NULL,
    description     TEXT,
    category        VARCHAR(50),  -- technical, schedule, budget, resource, external
    probability     VARCHAR(10) NOT NULL DEFAULT 'medium',  -- very_low, low, medium, high, very_high
    impact          VARCHAR(10) NOT NULL DEFAULT 'medium',
    risk_score      INTEGER GENERATED ALWAYS AS (
        (CASE probability
            WHEN 'very_low' THEN 1 WHEN 'low' THEN 2 WHEN 'medium' THEN 3
            WHEN 'high' THEN 4 WHEN 'very_high' THEN 5 ELSE 3 END)
        *
        (CASE impact
            WHEN 'very_low' THEN 1 WHEN 'low' THEN 2 WHEN 'medium' THEN 3
            WHEN 'high' THEN 4 WHEN 'very_high' THEN 5 ELSE 3 END)
    ) STORED,
    status          VARCHAR(20) NOT NULL DEFAULT 'open',  -- open, mitigated, accepted, closed
    owner_id        UUID REFERENCES users(id),
    mitigation_plan TEXT,
    contingency_plan TEXT,
    identified_date DATE NOT NULL DEFAULT CURRENT_DATE,
    review_date     DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_risks_project ON risks(project_id);
CREATE INDEX idx_risks_status ON risks(project_id, status);
```

## Governance Gates (ISO 21505)

```sql
CREATE TABLE governance_gates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    gate_type       VARCHAR(20) NOT NULL,  -- stage_gate, milestone_review, phase_gate
    phase           VARCHAR(30),  -- maps to ISO 21502 phases
    sort_order      INTEGER NOT NULL DEFAULT 0,
    required_artefacts TEXT[],
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE gate_reviews (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    gate_id         UUID NOT NULL REFERENCES governance_gates(id) ON DELETE CASCADE,
    reviewer_id     UUID NOT NULL REFERENCES users(id),
    decision        VARCHAR(20) NOT NULL,  -- approved, conditional, rejected, deferred
    conditions      TEXT,
    notes           TEXT,
    reviewed_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_gate_reviews_project ON gate_reviews(project_id);
```

## AI Health Inference & Status Reporting

```sql
CREATE TABLE project_health_snapshots (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    snapshot_date   DATE NOT NULL,
    overall_health  VARCHAR(10) NOT NULL,  -- green, amber, red
    schedule_health VARCHAR(10) NOT NULL,
    budget_health   VARCHAR(10) NOT NULL,
    resource_health VARCHAR(10) NOT NULL,
    ai_confidence   NUMERIC(4,3),  -- 0.000 to 1.000
    ai_signals_used TEXT[],  -- which signals contributed
    ai_summary      TEXT,    -- natural-language health summary
    manual_override_by UUID REFERENCES users(id),
    manual_health   VARCHAR(10),  -- PM can override AI assessment
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, snapshot_date)
);

CREATE INDEX idx_health_project_date ON project_health_snapshots(project_id, snapshot_date DESC);

CREATE TABLE status_reports (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    report_date     DATE NOT NULL,
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    author_id       UUID NOT NULL REFERENCES users(id),
    executive_summary TEXT,
    accomplishments TEXT,
    planned_activities TEXT,
    issues          TEXT,
    ai_generated    BOOLEAN NOT NULL DEFAULT false,
    published       BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_status_reports_project ON status_reports(project_id, report_date DESC);
```

## Audit Trail

```sql
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    user_id         UUID,
    entity_type     VARCHAR(50) NOT NULL,  -- project, work_package, resource_assignment, etc.
    entity_id       UUID NOT NULL,
    action          VARCHAR(20) NOT NULL,  -- create, update, delete, status_change
    changes         JSONB,  -- {field: {old: ..., new: ...}}
    ip_address      INET,
    user_agent      VARCHAR(500),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_org ON audit_log(organisation_id);
CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_user ON audit_log(user_id);
CREATE INDEX idx_audit_created ON audit_log(created_at);
```

## Integration & External Systems

```sql
CREATE TABLE integrations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    provider        VARCHAR(50) NOT NULL,  -- jira, azure_devops, sap, dynamics365, github
    display_name    VARCHAR(255) NOT NULL,
    config          JSONB NOT NULL DEFAULT '{}',
    credentials_ref VARCHAR(255),  -- reference to secrets manager
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_sync_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE external_links (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    integration_id  UUID NOT NULL REFERENCES integrations(id) ON DELETE CASCADE,
    entity_type     VARCHAR(50) NOT NULL,  -- project, work_package
    entity_id       UUID NOT NULL,
    external_id     VARCHAR(255) NOT NULL,
    external_url    VARCHAR(500),
    external_type   VARCHAR(50),  -- jira_issue, ado_work_item, sap_cost_centre
    sync_status     VARCHAR(20) NOT NULL DEFAULT 'synced',
    last_sync_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ext_links_entity ON external_links(entity_type, entity_id);
CREATE INDEX idx_ext_links_external ON external_links(integration_id, external_id);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organisation & RBAC | 4 | organisations, users, roles, user_roles |
| Portfolio Hierarchy | 3 | portfolios, programmes, projects |
| Scoring & Prioritisation | 3 | scoring_models, scoring_criteria, project_scores |
| Work Packages & Scheduling | 2 | work_packages, work_package_dependencies |
| Baselines & EVM | 3 | baselines, baseline_snapshots, evm_snapshots |
| Resource Management | 3 | resources, resource_assignments, resource_calendars |
| Financial Management | 3 | budgets, cost_entries, time_entries |
| Risk Management | 1 | risks |
| Governance | 2 | governance_gates, gate_reviews |
| AI & Reporting | 2 | project_health_snapshots, status_reports |
| Audit | 1 | audit_log |
| Integration | 2 | integrations, external_links |
| **Total** | **29** | |

---

## Key Design Decisions

1. **UUID primary keys everywhere** — enables distributed ID generation without coordination, essential for multi-tenant SaaS and eventual offline/sync scenarios.

2. **`organisation_id` on every top-level entity** — provides the tenant isolation boundary. Combined with PostgreSQL Row-Level Security policies, this enables secure multi-tenant data isolation without schema-per-tenant overhead.

3. **ISO 21504 hierarchy enforced by foreign keys** — `portfolios` > `programmes` > `projects` > `work_packages` with CASCADE deletes ensures structural integrity matches the ISO standard.

4. **Generated columns for EVM metrics** — CPI, SPI, cost variance, and schedule variance are computed columns (`GENERATED ALWAYS AS ... STORED`) so they stay consistent without application logic and are queryable without calculation.

5. **Separate `resources` table from `users`** — not every resource is a system user (contractors, equipment, materials), and not every user is a resource (executives, auditors). This many-to-one relationship is cleaner than overloading the users table.

6. **RFC 5545-compatible resource calendars** — storing `recurrence_rule` in RRULE format enables direct iCalendar export and interoperability with Outlook, Google Calendar, and Apple Calendar.

7. **RBAC with scope** — `user_roles` has `scope_type` + `scope_id` to support organisation-wide, portfolio-level, and project-level role assignments, matching the governance requirements of ISO 21505.

8. **Audit log with JSONB changes** — this is the one place JSONB is used in an otherwise normalized model, because audit trail field changes are inherently unstructured (different entity types have different fields).

9. **29 tables total** — relatively high table count reflects full normalization. This is appropriate for a system where data integrity, complex reporting, and standards compliance outweigh schema agility.
