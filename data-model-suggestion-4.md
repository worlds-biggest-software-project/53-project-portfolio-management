# Data Model Suggestion 4: Graph-Relational Hybrid

> Project: Project Portfolio Management · Created: 2026-05-12

## Philosophy

This model maintains relational tables for operational CRUD (creating projects, assigning resources, recording costs) but adds a graph layer for relationship-intensive queries that are central to PPM intelligence: resource conflict detection across projects, dependency chain impact analysis, cross-project risk propagation, and "what happens if we redirect resources from Project A to Project B?" scenario modelling. The graph layer is implemented within PostgreSQL using dedicated `graph_nodes` and `graph_edges` tables with `ltree` materialised paths for hierarchical traversal, avoiding the operational overhead of a separate graph database.

PPM is fundamentally a relationship-heavy domain. A single resource is connected to multiple projects through assignments; projects are connected to each other through shared resources, dependencies, programmes, and strategic objectives; risks propagate along dependency chains; and budget reallocation from one project affects downstream milestones in others. These multi-hop relationship queries — "which projects are affected if Engineer X takes leave?" or "trace the impact chain if Project A slips by two weeks" — are precisely where relational JOINs become expensive and graph traversal excels.

This approach is inspired by how tools like LinkedIn (social graph within PostgreSQL), GitHub (dependency graphs), and financial compliance systems (ownership chain analysis) handle relationship-intensive queries at scale. The graph layer is synchronised from the relational tables via triggers or application-level dual-writes, keeping the operational path simple while enabling AI-powered analytics on the relationship structure.

**Best for:** Organisations where cross-project dependency analysis, resource conflict resolution, and "what-if" impact simulation are the primary differentiating requirements — particularly the AI-native resource rebalancing and portfolio impact features described in the project's README.

**Trade-offs:**
- (+) Multi-hop relationship queries (impact chains, shared resources, risk propagation) are natural and fast
- (+) AI resource rebalancing can traverse the graph to find optimal reassignment paths
- (+) Dependency chain impact analysis without recursive CTEs or complex self-JOINs
- (+) Cross-project visibility: "show me everything connected to this resource" is a single graph traversal
- (+) Scenario modelling via graph cloning: clone a subgraph, modify edges, evaluate impact
- (-) Dual-write complexity: relational and graph data must stay synchronised
- (-) Graph queries require different mental model than SQL — team needs graph query skills
- (-) Storage overhead: relationship data exists in both relational FKs and graph edges
- (-) PostgreSQL's graph capabilities are less optimised than purpose-built graph databases (Neo4j, TigerGraph)
- (-) Schema is more complex to reason about due to the two-layer architecture

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 21504:2022 (Portfolio Management) | Portfolio hierarchy represented as graph edges: portfolio CONTAINS programme CONTAINS project |
| ISO 21505:2017 (Governance) | Governance authority chains modelled as graph paths for "who can approve what" traversal |
| PMI PMBOK 7th Edition | Project dependencies (finish-to-start, etc.) are typed graph edges enabling critical path analysis via graph traversal |
| ANSI/EIA-748 (EVM) | EVM data stored relationally; graph edges connect EVM work packages to their resource and budget dependencies |
| ISO 3166-1 | Jurisdiction hierarchy (region > country > subdivision) modelled as `ltree` paths |
| OData v4 | Graph relationships exposed via OData navigation properties for ERP integration |

---

## Graph Layer

```sql
-- ============================================================
-- GRAPH NODES: Every entity that participates in relationships
-- ============================================================
CREATE TABLE graph_nodes (
    id              UUID PRIMARY KEY,   -- same ID as the entity in its relational table
    organisation_id UUID NOT NULL,
    node_type       VARCHAR(30) NOT NULL,
    -- portfolio, programme, project, work_package, resource,
    -- risk, milestone, budget, skill, department, strategic_objective
    label           VARCHAR(500) NOT NULL,    -- human-readable label
    hierarchy_path  LTREE,                    -- materialised path for hierarchy traversal
    -- e.g., 'org1.portfolio2.programme3.project4.wp5'
    properties      JSONB NOT NULL DEFAULT '{}',  -- node-type-specific properties for graph queries
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_gn_org ON graph_nodes(organisation_id);
CREATE INDEX idx_gn_type ON graph_nodes(node_type);
CREATE INDEX idx_gn_hierarchy ON graph_nodes USING GIST (hierarchy_path);
CREATE INDEX idx_gn_properties ON graph_nodes USING GIN (properties);

-- ============================================================
-- GRAPH EDGES: Typed, weighted, temporal relationships
-- ============================================================
CREATE TABLE graph_edges (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    source_id       UUID NOT NULL REFERENCES graph_nodes(id) ON DELETE CASCADE,
    target_id       UUID NOT NULL REFERENCES graph_nodes(id) ON DELETE CASCADE,
    edge_type       VARCHAR(50) NOT NULL,
    -- CONTAINS (portfolio->programme, programme->project, project->wp)
    -- DEPENDS_ON (wp->wp, with dependency_type: FS, FF, SS, SF)
    -- ASSIGNED_TO (resource->wp)
    -- MANAGES (user->project)
    -- OWNS (user->portfolio)
    -- FUNDED_BY (project->budget)
    -- MITIGATES (action->risk)
    -- AFFECTS (risk->project, risk->wp)
    -- BLOCKS (wp->wp)
    -- HAS_SKILL (resource->skill)
    -- BELONGS_TO (resource->department)
    -- ALIGNS_WITH (project->strategic_objective)
    weight          NUMERIC(8,4) DEFAULT 1.0,  -- edge weight for path algorithms
    properties      JSONB NOT NULL DEFAULT '{}',
    -- properties example (ASSIGNED_TO): {
    --   "allocated_hours": 120,
    --   "utilisation_pct": 60,
    --   "start_date": "2026-06-01",
    --   "end_date": "2026-08-31",
    --   "role": "lead"
    -- }
    -- properties example (DEPENDS_ON): {
    --   "dependency_type": "FS",
    --   "lag_days": 5,
    --   "is_critical_path": true
    -- }
    valid_from      TIMESTAMPTZ NOT NULL DEFAULT now(),
    valid_to        TIMESTAMPTZ,    -- NULL = currently active
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ge_source ON graph_edges(source_id);
CREATE INDEX idx_ge_target ON graph_edges(target_id);
CREATE INDEX idx_ge_type ON graph_edges(edge_type);
CREATE INDEX idx_ge_org_type ON graph_edges(organisation_id, edge_type);
CREATE INDEX idx_ge_active ON graph_edges(source_id, edge_type) WHERE valid_to IS NULL;
CREATE INDEX idx_ge_properties ON graph_edges USING GIN (properties);
```

## Relational Tables (Operational CRUD)

```sql
-- ============================================================
-- ORGANISATIONS & USERS
-- ============================================================
CREATE TABLE organisations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    timezone        VARCHAR(50) NOT NULL DEFAULT 'UTC',
    config          JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    email           VARCHAR(255) NOT NULL,
    display_name    VARCHAR(255) NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    profile         JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, email)
);

CREATE INDEX idx_users_org ON users(organisation_id);

CREATE TABLE roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    name            VARCHAR(100) NOT NULL,
    permissions     JSONB NOT NULL DEFAULT '[]',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, name)
);

CREATE TABLE user_roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role_id         UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    scope_type      VARCHAR(20) NOT NULL DEFAULT 'organisation',
    scope_id        UUID,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- PORTFOLIOS, PROGRAMMES, PROJECTS
-- ============================================================
CREATE TABLE portfolios (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    owner_id        UUID NOT NULL REFERENCES users(id),
    status          VARCHAR(20) NOT NULL DEFAULT 'active',
    budget_currency VARCHAR(3) NOT NULL DEFAULT 'USD',
    config          JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_portfolios_org ON portfolios(organisation_id);

CREATE TABLE programmes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    portfolio_id    UUID NOT NULL REFERENCES portfolios(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    manager_id      UUID NOT NULL REFERENCES users(id),
    status          VARCHAR(20) NOT NULL DEFAULT 'active',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE projects (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    portfolio_id    UUID NOT NULL REFERENCES portfolios(id) ON DELETE CASCADE,
    programme_id    UUID REFERENCES programmes(id),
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
    budget_approved NUMERIC(15,2),
    budget_spent    NUMERIC(15,2) DEFAULT 0,
    budget_currency VARCHAR(3) NOT NULL DEFAULT 'USD',
    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, project_code)
);

CREATE INDEX idx_projects_portfolio ON projects(portfolio_id);
CREATE INDEX idx_projects_org_status ON projects(organisation_id, status);

-- ============================================================
-- WORK PACKAGES
-- ============================================================
CREATE TABLE work_packages (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    parent_id       UUID REFERENCES work_packages(id) ON DELETE SET NULL,
    type            VARCHAR(30) NOT NULL DEFAULT 'task',
    title           VARCHAR(500) NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'new',
    priority        VARCHAR(10) NOT NULL DEFAULT 'medium',
    assignee_id     UUID REFERENCES users(id),
    start_date      DATE,
    due_date        DATE,
    estimated_hours NUMERIC(8,2),
    actual_hours    NUMERIC(8,2) DEFAULT 0,
    percent_complete INTEGER NOT NULL DEFAULT 0,
    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_wp_project ON work_packages(project_id);
CREATE INDEX idx_wp_assignee ON work_packages(assignee_id);

-- ============================================================
-- RESOURCES
-- ============================================================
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
    profile         JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_resources_org ON resources(organisation_id);

-- ============================================================
-- FINANCIAL & RISK (simplified — core data is relational)
-- ============================================================
CREATE TABLE financial_entries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    entry_type      VARCHAR(20) NOT NULL,
    category        VARCHAR(30) NOT NULL,
    amount          NUMERIC(15,2) NOT NULL,
    currency        VARCHAR(3) NOT NULL DEFAULT 'USD',
    period_date     DATE NOT NULL,
    description     VARCHAR(500),
    details         JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_fin_project ON financial_entries(project_id);

CREATE TABLE risks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    title           VARCHAR(500) NOT NULL,
    probability     VARCHAR(10) NOT NULL DEFAULT 'medium',
    impact          VARCHAR(10) NOT NULL DEFAULT 'medium',
    status          VARCHAR(20) NOT NULL DEFAULT 'open',
    owner_id        UUID REFERENCES users(id),
    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- AI HEALTH & AUDIT
-- ============================================================
CREATE TABLE health_assessments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    assessed_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    overall_health  VARCHAR(10) NOT NULL,
    assessment      JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_health_project ON health_assessments(project_id, assessed_at DESC);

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
```

## Graph Synchronisation

```sql
-- Trigger function to sync relational data to graph layer
-- Example: when a project is created, insert a graph node and CONTAINS edges

CREATE OR REPLACE FUNCTION sync_project_to_graph()
RETURNS TRIGGER AS $$
BEGIN
    -- Upsert graph node
    INSERT INTO graph_nodes (id, organisation_id, node_type, label, hierarchy_path, properties)
    VALUES (
        NEW.id,
        NEW.organisation_id,
        'project',
        NEW.name,
        (SELECT hierarchy_path FROM graph_nodes WHERE id = NEW.portfolio_id)
            || NEW.id::TEXT::LTREE,
        jsonb_build_object(
            'status', NEW.status,
            'health', NEW.health,
            'priority_score', NEW.priority_score,
            'budget_approved', NEW.budget_approved,
            'methodology', NEW.methodology
        )
    )
    ON CONFLICT (id) DO UPDATE SET
        label = EXCLUDED.label,
        properties = EXCLUDED.properties,
        updated_at = now();

    -- Ensure CONTAINS edge from portfolio
    INSERT INTO graph_edges (organisation_id, source_id, target_id, edge_type)
    VALUES (NEW.organisation_id, NEW.portfolio_id, NEW.id, 'CONTAINS')
    ON CONFLICT DO NOTHING;

    -- Ensure MANAGES edge from manager
    INSERT INTO graph_edges (organisation_id, source_id, target_id, edge_type, properties)
    VALUES (NEW.organisation_id, NEW.manager_id, NEW.id, 'MANAGES', '{"role": "project_manager"}')
    ON CONFLICT DO NOTHING;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_project_graph_sync
    AFTER INSERT OR UPDATE ON projects
    FOR EACH ROW EXECUTE FUNCTION sync_project_to_graph();
```

## Graph Query Examples

```sql
-- ============================================================
-- 1. Resource impact analysis: "Which projects are affected
--    if Engineer X takes leave for 2 weeks?"
-- ============================================================
SELECT DISTINCT
    p.id AS project_id,
    p.name AS project_name,
    p.health,
    e.properties->>'allocated_hours' AS allocated_hours,
    e.properties->>'utilisation_pct' AS utilisation_pct
FROM graph_edges e
JOIN graph_nodes gn_wp ON gn_wp.id = e.target_id AND gn_wp.node_type = 'work_package'
JOIN graph_edges e2 ON e2.target_id = gn_wp.id AND e2.edge_type = 'CONTAINS'
JOIN graph_nodes gn_proj ON gn_proj.id = e2.source_id AND gn_proj.node_type = 'project'
JOIN projects p ON p.id = gn_proj.id
WHERE e.source_id = '{{resource_id}}'
  AND e.edge_type = 'ASSIGNED_TO'
  AND e.valid_to IS NULL;

-- ============================================================
-- 2. Dependency chain impact: "If Work Package X slips,
--    what is the downstream impact chain?"
-- ============================================================
WITH RECURSIVE impact_chain AS (
    -- Start from the slipping work package
    SELECT
        e.target_id AS wp_id,
        gn.label AS wp_title,
        e.properties->>'dependency_type' AS dep_type,
        (e.properties->>'lag_days')::INT AS lag_days,
        1 AS depth,
        ARRAY[e.source_id] AS path
    FROM graph_edges e
    JOIN graph_nodes gn ON gn.id = e.target_id
    WHERE e.source_id = '{{slipping_wp_id}}'
      AND e.edge_type = 'DEPENDS_ON'
      AND e.valid_to IS NULL

    UNION ALL

    -- Follow downstream dependencies
    SELECT
        e.target_id,
        gn.label,
        e.properties->>'dependency_type',
        (e.properties->>'lag_days')::INT,
        ic.depth + 1,
        ic.path || e.source_id
    FROM impact_chain ic
    JOIN graph_edges e ON e.source_id = ic.wp_id
        AND e.edge_type = 'DEPENDS_ON'
        AND e.valid_to IS NULL
    JOIN graph_nodes gn ON gn.id = e.target_id
    WHERE ic.depth < 20
      AND NOT (e.target_id = ANY(ic.path))  -- cycle prevention
)
SELECT wp_id, wp_title, dep_type, lag_days, depth
FROM impact_chain
ORDER BY depth ASC;

-- ============================================================
-- 3. Shared resource conflicts: "Which projects share resources
--    and what are the utilisation overlaps?"
-- ============================================================
SELECT
    r.display_name AS resource_name,
    p1.name AS project_a,
    p2.name AS project_b,
    e1.properties->>'utilisation_pct' AS util_a,
    e2.properties->>'utilisation_pct' AS util_b,
    (e1.properties->>'utilisation_pct')::NUMERIC +
    (e2.properties->>'utilisation_pct')::NUMERIC AS total_util
FROM graph_edges e1
JOIN graph_edges e2 ON e1.source_id = e2.source_id
    AND e1.edge_type = 'ASSIGNED_TO'
    AND e2.edge_type = 'ASSIGNED_TO'
    AND e1.target_id < e2.target_id  -- avoid duplicates
    AND e1.valid_to IS NULL
    AND e2.valid_to IS NULL
JOIN resources r ON r.id = e1.source_id
-- Navigate from work_package up to project
JOIN graph_edges c1 ON c1.target_id = e1.target_id AND c1.edge_type = 'CONTAINS'
JOIN projects p1 ON p1.id = c1.source_id
JOIN graph_edges c2 ON c2.target_id = e2.target_id AND c2.edge_type = 'CONTAINS'
JOIN projects p2 ON p2.id = c2.source_id
WHERE r.organisation_id = '{{org_id}}'
  AND (e1.properties->>'utilisation_pct')::NUMERIC +
      (e2.properties->>'utilisation_pct')::NUMERIC > 100
ORDER BY total_util DESC;

-- ============================================================
-- 4. Portfolio hierarchy traversal via ltree:
--    "All projects under portfolio X at any depth"
-- ============================================================
SELECT gn.id, gn.node_type, gn.label, gn.hierarchy_path
FROM graph_nodes gn
WHERE gn.hierarchy_path <@ (SELECT hierarchy_path FROM graph_nodes WHERE id = '{{portfolio_id}}')
  AND gn.node_type = 'project'
ORDER BY gn.hierarchy_path;

-- ============================================================
-- 5. Risk propagation: "Which projects are exposed to risk R-12,
--    directly or through dependency chains?"
-- ============================================================
WITH RECURSIVE risk_exposure AS (
    -- Direct: risk AFFECTS a project or work package
    SELECT e.target_id AS entity_id, gn.node_type, 1 AS hops
    FROM graph_edges e
    JOIN graph_nodes gn ON gn.id = e.target_id
    WHERE e.source_id = '{{risk_id}}'
      AND e.edge_type = 'AFFECTS'

    UNION ALL

    -- Indirect: follow DEPENDS_ON edges from affected work packages
    SELECT e.target_id, gn.node_type, re.hops + 1
    FROM risk_exposure re
    JOIN graph_edges e ON e.source_id = re.entity_id
        AND e.edge_type = 'DEPENDS_ON'
        AND e.valid_to IS NULL
    JOIN graph_nodes gn ON gn.id = e.target_id
    WHERE re.hops < 10
)
SELECT DISTINCT
    p.id, p.name, p.health, MIN(re.hops) AS min_hops
FROM risk_exposure re
JOIN work_packages wp ON wp.id = re.entity_id
JOIN projects p ON p.id = wp.project_id
GROUP BY p.id, p.name, p.health
ORDER BY min_hops ASC;

-- ============================================================
-- 6. AI scenario modelling: "What-if we reassign Resource X
--    from Project A to Project B?"
-- ============================================================
-- Step 1: Clone the relevant subgraph into a scenario workspace
CREATE TABLE scenario_edges (
    LIKE graph_edges INCLUDING ALL
);

INSERT INTO scenario_edges
SELECT * FROM graph_edges
WHERE organisation_id = '{{org_id}}'
  AND edge_type IN ('ASSIGNED_TO', 'DEPENDS_ON', 'CONTAINS')
  AND valid_to IS NULL;

-- Step 2: Modify the scenario (remove assignment from A, add to B)
UPDATE scenario_edges
SET valid_to = now()
WHERE source_id = '{{resource_id}}'
  AND edge_type = 'ASSIGNED_TO'
  AND target_id IN (SELECT id FROM work_packages WHERE project_id = '{{project_a_id}}');

INSERT INTO scenario_edges (id, organisation_id, source_id, target_id, edge_type, weight, properties)
VALUES (gen_random_uuid(), '{{org_id}}', '{{resource_id}}', '{{target_wp_id}}', 'ASSIGNED_TO', 1.0,
    '{"allocated_hours": 80, "utilisation_pct": 50}');

-- Step 3: Query the scenario for resource conflicts (same query as #3 but on scenario_edges)
-- Step 4: Compare scenario utilisation totals against baseline
-- Step 5: Drop scenario table when done
DROP TABLE scenario_edges;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Graph Layer | 2 | graph_nodes, graph_edges |
| Organisation & RBAC | 4 | organisations, users, roles, user_roles |
| Portfolio Hierarchy | 3 | portfolios, programmes, projects |
| Work Packages | 1 | work_packages |
| Resources | 1 | resources |
| Financial | 1 | financial_entries |
| Risk | 1 | risks |
| AI & Reporting | 1 | health_assessments |
| Audit | 1 | audit_log (partitioned) |
| **Total** | **15** | Plus graph_nodes/graph_edges which mirror relational data |

---

## Key Design Decisions

1. **Graph within PostgreSQL, not a separate database** — using `graph_nodes` + `graph_edges` tables with `ltree` for hierarchy avoids the operational complexity of running Neo4j or TigerGraph alongside PostgreSQL. PostgreSQL's recursive CTEs and `ltree` extension provide sufficient graph query capability for PPM relationship patterns (which are wide-but-shallow graphs, not social-network-scale).

2. **Temporal edges with `valid_from`/`valid_to`** — every edge has a validity period, enabling temporal graph queries ("what did the resource assignment graph look like three months ago?") without bi-temporal table complexity. Edges are never deleted, only closed by setting `valid_to`.

3. **`ltree` materialised paths for hierarchy** — the `hierarchy_path` column on `graph_nodes` enables instant subtree queries (`<@` descendant operator) without recursive CTEs. The path `org1.portfolio2.programme3.project4` makes the ISO 21504 hierarchy directly queryable.

4. **Edge properties in JSONB** — different edge types carry different data (ASSIGNED_TO carries hours and utilisation, DEPENDS_ON carries dependency type and lag). JSONB with GIN indexes handles this polymorphism cleanly.

5. **Trigger-based synchronisation** — relational table changes trigger graph node/edge updates, ensuring the graph stays current without application-level dual-write orchestration. The relational tables remain the authoritative source for CRUD; the graph is a derived index optimised for relationship queries.

6. **Scenario modelling via graph cloning** — what-if analysis clones the relevant graph edges into a temporary table, modifies the clone, and queries the modified graph. This avoids mutating production data while enabling the AI resource rebalancing engine to evaluate multiple reassignment scenarios in parallel.

7. **Typed edges as a first-class taxonomy** — the `edge_type` column creates a vocabulary (CONTAINS, DEPENDS_ON, ASSIGNED_TO, MANAGES, AFFECTS, ALIGNS_WITH, etc.) that documents the domain's relationship model. New relationship types are added by inserting new edge types, not by creating new junction tables.

8. **15 relational tables + 2 graph tables** — the graph layer replaces several relational junction tables (work_package_dependencies, resource_assignments, resource_calendars, scoring tables) by expressing those relationships as typed edges. This reduces relational table count while making relationship queries more powerful.

9. **Weight column for path algorithms** — `graph_edges.weight` enables weighted shortest-path queries for resource optimisation (e.g., "find the lowest-cost reassignment path that resolves the resource conflict") using Dijkstra-style algorithms in application code or PostgreSQL's pgRouting extension.

10. **Graph serves the AI layer** — the AI resource rebalancing agent, dependency impact analyser, and dynamic portfolio re-prioritisation engine all operate on the graph. The graph structure makes their queries natural (traverse ASSIGNED_TO edges to find conflicts, traverse DEPENDS_ON edges to find impact chains, traverse ALIGNS_WITH edges to score strategic fit) rather than forcing complex multi-table JOINs.
