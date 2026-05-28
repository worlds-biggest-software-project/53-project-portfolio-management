# Development Plan: Project Portfolio Management

> Project: 053 - Project Portfolio Management
> Generated: 2026-05-25
> Status: Comprehensive phased development plan

---

## Technology Decisions

### Database: PostgreSQL 16+ with Hybrid Relational + JSONB Model (Data Model Suggestion 3)

**Rationale:** Data Model Suggestion 3 (Hybrid Relational + JSONB) is selected as the primary schema approach, incorporating elements from Suggestions 1 and 4 where justified.

- **Why not pure normalized (Suggestion 1)?** 29 tables is appropriate for a mature system but slows MVP velocity. Custom fields per organisation/methodology require DDL migrations in a pure normalized model, which is impractical for a multi-tenant SaaS product.
- **Why not event-sourced (Suggestion 2)?** CQRS/ES adds substantial operational complexity (projection infrastructure, eventual consistency, replay logic) that is unjustified at the MVP stage. A partitioned `audit_log` table in the hybrid model provides the audit trail without the architectural overhead.
- **Why Suggestion 3?** 18 tables with JSONB for methodology-specific fields, custom fields, integration payloads, and AI signal data balances query performance (relational columns for WHERE/JOIN/GROUP BY) with schema flexibility (JSONB for variable attributes). This matches the pattern of successful modern SaaS platforms (Stripe, Linear, Shopify).
- **Graph elements from Suggestion 4 deferred to Phase 7.** The `graph_nodes` / `graph_edges` tables and `ltree` hierarchy paths will be introduced when what-if scenario modelling and cross-project dependency analysis are built, not at MVP. The relational schema supports all MVP and v1.1 queries efficiently; graph traversal becomes necessary only for multi-hop relationship queries (resource impact chains, risk propagation).

### Backend: Node.js (TypeScript) with Fastify

**Rationale:**
- TypeScript provides type safety across the stack, reducing bugs in a data-intensive application where financial calculations and status aggregations must be correct.
- Fastify outperforms Express by 2-3x on JSON serialization benchmarks, critical for portfolio dashboards aggregating hundreds of projects.
- Native JSON Schema validation in Fastify aligns with the JSONB validation strategy (JSON Schema at the API layer).
- OpenAPI 3.1 spec generation via `@fastify/swagger` satisfies the standards.md requirement for published API documentation.
- Prisma ORM for type-safe database access with migration management; raw SQL for complex aggregation queries.

### Frontend: Next.js 15 (App Router) with React 19

**Rationale:**
- Server Components reduce client-side JavaScript for dashboard views that are primarily read-heavy.
- App Router's layout nesting maps naturally to the portfolio > programme > project > work package navigation hierarchy.
- React Server Actions simplify form mutations (create project, update status, record cost) without dedicated API endpoints for every form.
- Tailwind CSS + shadcn/ui for consistent, accessible UI components without building a design system from scratch.
- Recharts for portfolio dashboards (budget variance, health distribution, EVM S-curves) and @tanstack/react-table for data-dense project lists.

### AI Layer: LangChain.js with Claude API

**Rationale:**
- Claude (Opus / Sonnet models) for natural-language portfolio queries, status report generation, and health summary narration. Claude's long context window (200K tokens) handles large portfolio datasets in a single query.
- LangChain.js for structured tool-calling (the AI agent queries the database via defined tools rather than generating raw SQL), retrieval-augmented generation for status report drafting, and prompt templating.
- MCP Server exposure per standards.md recommendation, enabling external AI tools to query portfolio data.

### Authentication: NextAuth.js v5 with OIDC/SAML

**Rationale:**
- NextAuth.js v5 supports OAuth 2.0 / OpenID Connect natively and can proxy SAML 2.0 via identity provider federation (Okta, Azure AD, Google Workspace).
- SCIM 2.0 (RFC 7643) provisioning as a separate API endpoint for enterprise user lifecycle management.
- Row-Level Security (RLS) policies on PostgreSQL enforce tenant isolation at the database layer, independent of application bugs.

### Deployment: Docker Compose (self-hosted) + Vercel (managed cloud)

**Rationale:**
- Docker Compose for the self-hosted deployment mode (GDPR data sovereignty requirement from README).
- Vercel for the managed cloud offering: Next.js is natively optimised for Vercel, edge functions handle API routing, and Vercel Postgres provides managed PostgreSQL.
- CI/CD via GitHub Actions with migration checks, type checking, linting, and test execution on every PR.

### Testing: Vitest + Playwright + pgTAP

**Rationale:**
- Vitest for unit and integration tests (backend services, AI tool definitions, financial calculations).
- Playwright for end-to-end tests (portfolio dashboard rendering, project creation flows, resource assignment UI).
- pgTAP for database-level tests (RLS policies, generated column calculations, constraint enforcement).

---

## Project Structure

```
project-portfolio-management/
  apps/
    web/                        # Next.js 15 frontend
      src/
        app/                    # App Router pages and layouts
          (auth)/               # Login, SSO callback routes
          (dashboard)/          # Authenticated layout
            portfolios/         # Portfolio list and detail
            projects/           # Project list, detail, Gantt
            resources/          # Resource capacity and utilisation
            financials/         # Budget tracking, EVM charts
            risks/              # Risk register views
            reports/            # Status reports, AI summaries
            settings/           # Org config, integrations, RBAC
            ai/                 # Natural-language query interface
        components/
          ui/                   # shadcn/ui base components
          portfolio/            # Portfolio-specific components
          project/              # Project-specific components
          gantt/                # Gantt chart component
          resource/             # Resource views
        lib/
          api/                  # API client functions
          hooks/                # React hooks
          utils/                # Formatters, validators
    api/                        # Fastify backend API
      src/
        routes/                 # REST API route modules
          portfolios/
          projects/
          work-packages/
          resources/
          financials/
          risks/
          health/
          reports/
          integrations/
          ai/
          admin/
        services/               # Business logic layer
        models/                 # Prisma-generated types + custom types
        plugins/                # Fastify plugins (auth, RLS, audit)
        jobs/                   # Background job definitions
        ai/                     # AI agent tools and prompts
          tools/                # LangChain tool definitions
          prompts/              # Prompt templates
          mcp/                  # MCP server implementation
        validators/             # JSON Schema validators for JSONB columns
  packages/
    db/                         # Prisma schema, migrations, seeds
    shared/                     # Shared types, constants, utilities
    eslint-config/              # Shared ESLint configuration
    tsconfig/                   # Shared TypeScript configuration
  docker/
    docker-compose.yml          # Self-hosted deployment
    Dockerfile.api
    Dockerfile.web
  docs/
    api/                        # Generated OpenAPI docs
    architecture/               # Architecture decision records
  tests/
    e2e/                        # Playwright E2E tests
    db/                         # pgTAP database tests
```

---

## Phase Dependency Graph

```
Phase 1: Foundation & Auth
    |
    v
Phase 2: Portfolio & Project CRUD
    |
    +---------------------------+
    |                           |
    v                           v
Phase 3: Work Packages       Phase 4: Resource Management
  & Scheduling                  & Capacity
    |                           |
    +---------------------------+
    |
    v
Phase 5: Financial Management & Budgeting
    |
    v
Phase 6: AI Health Inference & Status Reporting
    |
    +---------------------------+
    |                           |
    v                           v
Phase 7: Risk Management     Phase 8: Portfolio Prioritisation
  & Governance                  & Scoring
    |                           |
    +---------------------------+
    |
    v
Phase 9: Integrations (Jira, Azure DevOps, ERP)
    |
    v
Phase 10: Natural-Language Portfolio Query & MCP Server
    |
    v
Phase 11: Advanced AI (Resource Rebalancing, Dynamic Re-Prioritisation)
    |
    v
Phase 12: EVM, SAFe Boards & Enterprise Features
```

**Critical path:** Phases 1 -> 2 -> 3+4 -> 5 -> 6 -> 10 -> 11

---

## Phase 1: Foundation & Authentication

**Duration:** 3 weeks
**Depends on:** Nothing (starting point)

### Definition of Done
- PostgreSQL database provisioned with organisation and user tables, RLS policies active
- User can register an organisation, invite users, and sign in via email/password and Google OIDC
- RBAC system enforces organisation-level, portfolio-level, and project-level role scoping
- API server returns 401 for unauthenticated requests and 403 for unauthorised requests
- Audit log captures all authentication and authorisation events
- CI pipeline runs type checking, linting, unit tests, and database tests on every PR

### Task 1.1: Database Foundation & Multi-Tenancy

**What:** Create the PostgreSQL database schema for organisations, users, roles, user_roles, and audit_log tables. Implement Row-Level Security policies for tenant isolation. Set up Prisma ORM with migration management.

**Design:**

```prisma
// packages/db/prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model Organisation {
  id               String   @id @default(dbgenerated("gen_random_uuid()")) @db.Uuid
  name             String   @db.VarChar(255)
  slug             String   @unique @db.VarChar(100)
  domain           String?  @db.VarChar(255)
  timezone         String   @default("UTC") @db.VarChar(50)
  locale           String   @default("en") @db.VarChar(10)
  subscriptionTier String   @default("free") @map("subscription_tier") @db.VarChar(20)
  config           Json     @default("{}")
  createdAt        DateTime @default(now()) @map("created_at") @db.Timestamptz
  updatedAt        DateTime @updatedAt @map("updated_at") @db.Timestamptz

  users      User[]
  roles      Role[]
  portfolios Portfolio[]
  resources  Resource[]

  @@map("organisations")
}

model User {
  id             String    @id @default(dbgenerated("gen_random_uuid()")) @db.Uuid
  organisationId String    @map("organisation_id") @db.Uuid
  email          String    @db.VarChar(255)
  displayName    String    @map("display_name") @db.VarChar(255)
  avatarUrl      String?   @map("avatar_url") @db.VarChar(500)
  isActive       Boolean   @default(true) @map("is_active")
  profile        Json      @default("{}")
  lastLoginAt    DateTime? @map("last_login_at") @db.Timestamptz
  createdAt      DateTime  @default(now()) @map("created_at") @db.Timestamptz
  updatedAt      DateTime  @updatedAt @map("updated_at") @db.Timestamptz

  organisation Organisation @relation(fields: [organisationId], references: [id], onDelete: Cascade)
  userRoles    UserRole[]

  @@unique([organisationId, email])
  @@index([organisationId])
  @@index([email])
  @@map("users")
}
```

```sql
-- packages/db/migrations/001_rls_policies.sql

-- Enable RLS on all tenant-scoped tables
ALTER TABLE organisations ENABLE ROW LEVEL SECURITY;
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE roles ENABLE ROW LEVEL SECURITY;

-- Tenant isolation policy
CREATE POLICY tenant_isolation_users ON users
  USING (organisation_id = current_setting('app.current_org_id')::UUID);

CREATE POLICY tenant_isolation_roles ON roles
  USING (organisation_id = current_setting('app.current_org_id')::UUID);

-- Function to set tenant context per request
CREATE OR REPLACE FUNCTION set_tenant_context(org_id UUID)
RETURNS VOID AS $$
BEGIN
  PERFORM set_config('app.current_org_id', org_id::TEXT, true);
END;
$$ LANGUAGE plpgsql;
```

```typescript
// apps/api/src/plugins/tenant.ts

import { FastifyPluginAsync } from 'fastify';
import fp from 'fastify-plugin';

const tenantPlugin: FastifyPluginAsync = async (fastify) => {
  fastify.addHook('preHandler', async (request) => {
    const orgId = request.user?.organisationId;
    if (orgId) {
      await fastify.prisma.$executeRaw`SELECT set_tenant_context(${orgId}::UUID)`;
    }
  });
};

export default fp(tenantPlugin);
```

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 1.1.1 | Create organisation with valid data | Integration | Organisation created, slug generated, default config applied |
| 1.1.2 | Attempt to create organisation with duplicate slug | Integration | 409 Conflict returned |
| 1.1.3 | Query users with RLS policy active for Org A | pgTAP | Only Org A users returned; Org B users invisible |
| 1.1.4 | Query users without tenant context set | pgTAP | Empty result set (RLS blocks all rows) |
| 1.1.5 | Prisma migration applies cleanly to empty database | Integration | All tables created, indexes exist, RLS policies active |
| 1.1.6 | UUID primary keys are valid v4 UUIDs | Unit | gen_random_uuid() produces valid UUIDs |

### Task 1.2: Authentication (NextAuth.js v5 + OIDC)

**What:** Implement authentication with email/password registration, Google OIDC login, and session management using NextAuth.js v5. Generate JWT access tokens for API requests.

**Design:**

```typescript
// apps/web/src/app/api/auth/[...nextauth]/route.ts

import NextAuth from 'next-auth';
import GoogleProvider from 'next-auth/providers/google';
import CredentialsProvider from 'next-auth/providers/credentials';
import { PrismaAdapter } from '@auth/prisma-adapter';
import { prisma } from '@/lib/prisma';
import { verifyPassword } from '@/lib/auth/passwords';

export const { handlers, auth, signIn, signOut } = NextAuth({
  adapter: PrismaAdapter(prisma),
  session: { strategy: 'jwt', maxAge: 24 * 60 * 60 },
  providers: [
    GoogleProvider({
      clientId: process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!,
    }),
    CredentialsProvider({
      name: 'credentials',
      credentials: {
        email: { label: 'Email', type: 'email' },
        password: { label: 'Password', type: 'password' },
      },
      async authorize(credentials) {
        const user = await prisma.user.findFirst({
          where: { email: credentials.email as string, isActive: true },
          include: { organisation: true },
        });
        if (!user) return null;
        const valid = await verifyPassword(
          credentials.password as string,
          user.profile?.passwordHash
        );
        return valid ? user : null;
      },
    }),
  ],
  callbacks: {
    async jwt({ token, user }) {
      if (user) {
        token.organisationId = user.organisationId;
        token.userId = user.id;
      }
      return token;
    },
    async session({ session, token }) {
      session.user.organisationId = token.organisationId as string;
      session.user.id = token.userId as string;
      return session;
    },
  },
});
```

```typescript
// apps/api/src/plugins/auth.ts

import { FastifyPluginAsync } from 'fastify';
import fp from 'fastify-plugin';
import { verifyJwt } from '../lib/jwt';

const authPlugin: FastifyPluginAsync = async (fastify) => {
  fastify.decorateRequest('user', null);

  fastify.addHook('onRequest', async (request, reply) => {
    const authHeader = request.headers.authorization;
    if (!authHeader?.startsWith('Bearer ')) {
      return reply.code(401).send({ error: 'Missing authorization header' });
    }
    const token = authHeader.slice(7);
    try {
      request.user = await verifyJwt(token);
    } catch {
      return reply.code(401).send({ error: 'Invalid or expired token' });
    }
  });
};

export default fp(authPlugin);
```

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 1.2.1 | Register new user with valid email and password | E2E | User created, redirected to dashboard, session cookie set |
| 1.2.2 | Sign in with Google OIDC | E2E | OAuth flow completes, user record created or linked, session established |
| 1.2.3 | Sign in with incorrect password | E2E | 401 returned, no session created |
| 1.2.4 | API request with valid JWT | Integration | 200 OK, tenant context set correctly |
| 1.2.5 | API request with expired JWT | Integration | 401 Unauthorized returned |
| 1.2.6 | API request with no Authorization header | Integration | 401 returned |
| 1.2.7 | Deactivated user attempts sign-in | Integration | 401 returned even with correct credentials |

### Task 1.3: Role-Based Access Control

**What:** Implement RBAC with scoped permissions: organisation-wide, portfolio-level, and project-level. Create default system roles (Admin, Portfolio Manager, Project Manager, Team Member, Viewer). Enforce permissions on all API endpoints.

**Design:**

```typescript
// apps/api/src/services/rbac.ts

export type ScopeType = 'organisation' | 'portfolio' | 'project';

export interface Permission {
  resource: string;
  actions: string[];
  conditions?: Record<string, unknown>;
}

export const SYSTEM_ROLES = {
  ADMIN: {
    name: 'Admin',
    permissions: [
      { resource: '*', actions: ['*'] },
    ],
  },
  PORTFOLIO_MANAGER: {
    name: 'Portfolio Manager',
    permissions: [
      { resource: 'portfolio', actions: ['read', 'write', 'delete'] },
      { resource: 'project', actions: ['read', 'write', 'create'] },
      { resource: 'resource', actions: ['read', 'write'] },
      { resource: 'budget', actions: ['read', 'write', 'approve'] },
      { resource: 'report', actions: ['read', 'write', 'generate'] },
    ],
  },
  PROJECT_MANAGER: {
    name: 'Project Manager',
    permissions: [
      { resource: 'project', actions: ['read', 'write'] },
      { resource: 'work_package', actions: ['read', 'write', 'create', 'delete'] },
      { resource: 'resource', actions: ['read', 'assign'] },
      { resource: 'budget', actions: ['read', 'record_cost'] },
      { resource: 'risk', actions: ['read', 'write', 'create'] },
      { resource: 'report', actions: ['read', 'write'] },
    ],
  },
  TEAM_MEMBER: {
    name: 'Team Member',
    permissions: [
      { resource: 'project', actions: ['read'] },
      { resource: 'work_package', actions: ['read', 'update_own'] },
      { resource: 'time_entry', actions: ['read', 'write'] },
    ],
  },
  VIEWER: {
    name: 'Viewer',
    permissions: [
      { resource: 'portfolio', actions: ['read'] },
      { resource: 'project', actions: ['read'] },
      { resource: 'report', actions: ['read'] },
    ],
  },
};

export async function checkPermission(
  userId: string,
  resource: string,
  action: string,
  scopeType: ScopeType,
  scopeId?: string
): Promise<boolean> {
  // 1. Load user roles for the given scope
  // 2. Check if any role grants the requested resource:action
  // 3. Fall back to broader scopes (project -> portfolio -> organisation)
  // Implementation omitted for brevity
}
```

```typescript
// apps/api/src/plugins/rbac.ts — Fastify route-level guard

import { FastifyRequest, FastifyReply } from 'fastify';

export function requirePermission(resource: string, action: string) {
  return async (request: FastifyRequest, reply: FastifyReply) => {
    const { userId, organisationId } = request.user;
    const scopeId = (request.params as Record<string, string>).portfolioId
      || (request.params as Record<string, string>).projectId;
    const scopeType = scopeId
      ? (request.params as Record<string, string>).portfolioId ? 'portfolio' : 'project')
      : 'organisation';

    const allowed = await checkPermission(userId, resource, action, scopeType, scopeId);
    if (!allowed) {
      return reply.code(403).send({ error: 'Insufficient permissions' });
    }
  };
}
```

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 1.3.1 | Admin can access all resources | Integration | 200 OK on all endpoints |
| 1.3.2 | Viewer cannot create a project | Integration | 403 Forbidden |
| 1.3.3 | Project Manager can update their assigned project | Integration | 200 OK |
| 1.3.4 | Project Manager cannot update a project in another portfolio | Integration | 403 Forbidden |
| 1.3.5 | Team Member can log time but not approve budgets | Integration | 200 on time entry, 403 on budget approval |
| 1.3.6 | Permission check falls back from project to portfolio to org scope | Unit | Correct permission resolution at each level |
| 1.3.7 | Default system roles are created on organisation setup | Integration | All 5 system roles exist with correct permissions |

### Task 1.4: Audit Log Infrastructure

**What:** Implement a partitioned audit_log table and Fastify plugin that automatically logs all state-changing API requests (POST, PUT, PATCH, DELETE) with user, entity, action, and before/after change diff.

**Design:**

```typescript
// apps/api/src/plugins/audit.ts

import { FastifyPluginAsync } from 'fastify';
import fp from 'fastify-plugin';

const auditPlugin: FastifyPluginAsync = async (fastify) => {
  fastify.addHook('onResponse', async (request, reply) => {
    if (['POST', 'PUT', 'PATCH', 'DELETE'].includes(request.method) && reply.statusCode < 400) {
      const auditEntry = {
        organisationId: request.user?.organisationId,
        userId: request.user?.userId,
        entityType: request.routeOptions?.config?.auditEntity,
        entityId: request.routeOptions?.config?.auditEntityId?.(request),
        action: request.method === 'POST' ? 'create'
          : request.method === 'DELETE' ? 'delete' : 'update',
        changes: request.auditChanges || null,
      };

      // Non-blocking insert
      fastify.prisma.auditLog.create({ data: auditEntry }).catch((err) => {
        fastify.log.error({ err, auditEntry }, 'Failed to write audit log');
      });
    }
  });
};

export default fp(auditPlugin);
```

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 1.4.1 | Creating a project writes an audit entry with action "create" | Integration | audit_log row exists with correct entity_type, entity_id, user_id |
| 1.4.2 | Updating a project records before/after changes in JSONB | Integration | changes column contains `{"status": {"old": "draft", "new": "active"}}` |
| 1.4.3 | GET requests do not generate audit entries | Integration | No audit_log row for read operations |
| 1.4.4 | Failed requests (4xx, 5xx) do not generate audit entries | Integration | No audit_log row when API returns error |
| 1.4.5 | Audit log partition for current month exists | pgTAP | Partition table exists and accepts inserts |

### Task 1.5: CI/CD Pipeline Setup

**What:** Configure GitHub Actions CI pipeline with type checking, linting, unit tests, database tests (pgTAP), and E2E test execution. Set up Docker Compose for local development.

**Design:**

```yaml
# .github/workflows/ci.yml

name: CI
on: [push, pull_request]

jobs:
  typecheck-and-lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm typecheck
      - run: pnpm lint

  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm test:unit

  database-tests:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_PASSWORD: test
          POSTGRES_DB: ppm_test
        ports: ['5432:5432']
        options: >-
          --health-cmd pg_isready --health-interval 10s
          --health-timeout 5s --health-retries 5
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm db:migrate
        env: { DATABASE_URL: 'postgresql://postgres:test@localhost:5432/ppm_test' }
      - run: pnpm test:db

  e2e-tests:
    runs-on: ubuntu-latest
    needs: [typecheck-and-lint, unit-tests, database-tests]
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm exec playwright install --with-deps
      - run: pnpm test:e2e
```

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 1.5.1 | CI pipeline runs on PR creation | Manual | All jobs execute and report status |
| 1.5.2 | Docker Compose starts all services (API, Web, PostgreSQL) | Manual | `docker compose up` succeeds, health checks pass |
| 1.5.3 | Type error in code fails the typecheck job | Manual | CI reports failure on typecheck step |
| 1.5.4 | Database migration applies to fresh PostgreSQL in CI | Manual | db:migrate completes without errors |

---

## Phase 2: Portfolio & Project CRUD

**Duration:** 3 weeks
**Depends on:** Phase 1

### Definition of Done
- Users can create, read, update, and archive portfolios
- Users can create, read, update, and change status of projects within a portfolio
- Portfolio dashboard page shows list of portfolios with project count, health distribution, and budget summary
- Project detail page shows project metadata, status, and health indicator
- All CRUD operations are permission-checked and audit-logged
- API conforms to OpenAPI 3.1 spec with Swagger UI accessible at /api/docs

### Task 2.1: Portfolio CRUD API & UI

**What:** Build REST API endpoints and UI pages for creating, listing, viewing, editing, and archiving portfolios. Portfolio list shows summary cards with project count, health breakdown (green/amber/red counts), and total budget.

**Design:**

```typescript
// apps/api/src/routes/portfolios/index.ts

import { FastifyInstance } from 'fastify';
import { requirePermission } from '../../plugins/rbac';

export default async function portfolioRoutes(fastify: FastifyInstance) {
  // GET /api/portfolios
  fastify.get('/', {
    preHandler: [requirePermission('portfolio', 'read')],
    schema: {
      response: {
        200: {
          type: 'array',
          items: {
            type: 'object',
            properties: {
              id: { type: 'string', format: 'uuid' },
              name: { type: 'string' },
              status: { type: 'string' },
              ownerName: { type: 'string' },
              projectCount: { type: 'integer' },
              projectsGreen: { type: 'integer' },
              projectsAmber: { type: 'integer' },
              projectsRed: { type: 'integer' },
              totalBudget: { type: 'number' },
              totalSpent: { type: 'number' },
            },
          },
        },
      },
    },
    handler: async (request) => {
      return fastify.portfolioService.listWithSummary(request.user.organisationId);
    },
  });

  // POST /api/portfolios
  fastify.post('/', {
    preHandler: [requirePermission('portfolio', 'write')],
    schema: {
      body: {
        type: 'object',
        required: ['name'],
        properties: {
          name: { type: 'string', maxLength: 255 },
          description: { type: 'string' },
          budgetCurrency: { type: 'string', pattern: '^[A-Z]{3}$' },
          config: { type: 'object' },
        },
      },
    },
    handler: async (request) => {
      return fastify.portfolioService.create(request.user, request.body);
    },
  });

  // GET /api/portfolios/:portfolioId
  // PUT /api/portfolios/:portfolioId
  // DELETE /api/portfolios/:portfolioId (archive, not hard delete)
}
```

```tsx
// apps/web/src/app/(dashboard)/portfolios/page.tsx

import { getPortfolios } from '@/lib/api/portfolios';
import { PortfolioCard } from '@/components/portfolio/portfolio-card';

export default async function PortfoliosPage() {
  const portfolios = await getPortfolios();

  return (
    <div className="space-y-6">
      <div className="flex items-center justify-between">
        <h1 className="text-2xl font-semibold">Portfolios</h1>
        <CreatePortfolioButton />
      </div>
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
        {portfolios.map((portfolio) => (
          <PortfolioCard key={portfolio.id} portfolio={portfolio} />
        ))}
      </div>
    </div>
  );
}
```

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 2.1.1 | Create portfolio with valid name and currency | Integration | 201 Created, portfolio stored with correct organisation_id |
| 2.1.2 | List portfolios returns only current tenant's portfolios | Integration | Other tenant's portfolios not visible |
| 2.1.3 | Archive portfolio sets status to "archived" | Integration | Portfolio status updated, not deleted from database |
| 2.1.4 | Portfolio card shows correct project count and health distribution | E2E | Card displays "3 projects: 2 green, 1 amber" |
| 2.1.5 | Viewer role can list portfolios but not create | Integration | GET 200, POST 403 |
| 2.1.6 | Portfolio list page renders within 500ms for 50 portfolios | E2E | Page load completes under threshold |

### Task 2.2: Project CRUD API & UI

**What:** Build REST API endpoints and UI pages for creating, listing, viewing, editing, and managing project lifecycle status. Project list supports filtering by status, health, portfolio, and manager. Project detail page shows metadata, health indicator, and phase.

**Design:**

```typescript
// apps/api/src/routes/projects/index.ts

export default async function projectRoutes(fastify: FastifyInstance) {
  // GET /api/portfolios/:portfolioId/projects
  fastify.get('/', {
    preHandler: [requirePermission('project', 'read')],
    schema: {
      querystring: {
        type: 'object',
        properties: {
          status: { type: 'string', enum: ['draft','planning','active','on_hold','completed','cancelled'] },
          health: { type: 'string', enum: ['green', 'amber', 'red'] },
          managerId: { type: 'string', format: 'uuid' },
          search: { type: 'string' },
          page: { type: 'integer', minimum: 1, default: 1 },
          pageSize: { type: 'integer', minimum: 1, maximum: 100, default: 25 },
        },
      },
    },
    handler: async (request) => {
      return fastify.projectService.list(request.user.organisationId, request.query);
    },
  });

  // POST /api/portfolios/:portfolioId/projects
  fastify.post('/', {
    preHandler: [requirePermission('project', 'create')],
    handler: async (request) => {
      return fastify.projectService.create(
        request.user,
        request.params.portfolioId,
        request.body
      );
    },
  });

  // PUT /api/projects/:projectId/status
  fastify.put('/:projectId/status', {
    preHandler: [requirePermission('project', 'write')],
    schema: {
      body: {
        type: 'object',
        required: ['status'],
        properties: {
          status: { type: 'string', enum: ['draft','planning','active','on_hold','completed','cancelled'] },
          reason: { type: 'string' },
        },
      },
    },
    handler: async (request) => {
      return fastify.projectService.updateStatus(
        request.user,
        request.params.projectId,
        request.body
      );
    },
  });
}
```

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 2.2.1 | Create project with valid data under a portfolio | Integration | 201 Created, project associated with portfolio |
| 2.2.2 | Project code must be unique within organisation | Integration | 409 Conflict on duplicate project_code |
| 2.2.3 | Filter projects by status "active" | Integration | Only active projects returned |
| 2.2.4 | Change project status from "draft" to "planning" | Integration | Status updated, audit log entry created |
| 2.2.5 | Project detail page renders all metadata fields | E2E | Name, status, health, phase, dates, budget displayed |
| 2.2.6 | Pagination returns correct page with correct total count | Integration | Page 2 of 50 projects returns items 26-50 with total=50 |
| 2.2.7 | Search by project name (partial match) | Integration | Projects matching search term returned |

### Task 2.3: Portfolio Dashboard Page

**What:** Build the main portfolio dashboard showing a summary view across all portfolios: total projects, health distribution (pie/donut chart), budget utilisation (bar chart), and a sortable project table with health, status, manager, and budget columns.

**Design:**

```tsx
// apps/web/src/app/(dashboard)/portfolios/[portfolioId]/page.tsx

import { HealthDistributionChart } from '@/components/portfolio/health-distribution-chart';
import { BudgetUtilisationChart } from '@/components/portfolio/budget-utilisation-chart';
import { ProjectTable } from '@/components/portfolio/project-table';

export default async function PortfolioDetailPage({
  params,
}: {
  params: { portfolioId: string };
}) {
  const [portfolio, projects, summary] = await Promise.all([
    getPortfolio(params.portfolioId),
    getProjects(params.portfolioId),
    getPortfolioSummary(params.portfolioId),
  ]);

  return (
    <div className="space-y-6">
      <PortfolioHeader portfolio={portfolio} />
      <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
        <SummaryCard title="Total Projects" value={summary.totalProjects} />
        <SummaryCard title="Budget Utilisation" value={`${summary.budgetUtilPct}%`} />
        <SummaryCard title="At-Risk Projects" value={summary.projectsAmber + summary.projectsRed} />
      </div>
      <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
        <HealthDistributionChart
          green={summary.projectsGreen}
          amber={summary.projectsAmber}
          red={summary.projectsRed}
        />
        <BudgetUtilisationChart projects={projects} />
      </div>
      <ProjectTable projects={projects} />
    </div>
  );
}
```

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 2.3.1 | Dashboard shows correct health distribution for 10 projects | E2E | Pie chart segments match project health counts |
| 2.3.2 | Budget utilisation chart shows planned vs actual per project | E2E | Bars rendered with correct values |
| 2.3.3 | Project table is sortable by health, status, budget | E2E | Clicking column header reorders rows correctly |
| 2.3.4 | Dashboard loads within 1 second for a portfolio with 100 projects | E2E | Performance within threshold |
| 2.3.5 | Empty portfolio shows empty state with "Create first project" CTA | E2E | Empty state rendered, not a blank page |

### Task 2.4: OpenAPI Specification & Swagger UI

**What:** Configure @fastify/swagger and @fastify/swagger-ui to auto-generate OpenAPI 3.1 specification from route schemas. Serve Swagger UI at /api/docs.

**Design:**

```typescript
// apps/api/src/app.ts

import fastifySwagger from '@fastify/swagger';
import fastifySwaggerUi from '@fastify/swagger-ui';

await app.register(fastifySwagger, {
  openapi: {
    info: {
      title: 'Project Portfolio Management API',
      version: '0.1.0',
      description: 'AI-native open-source PPM platform',
    },
    components: {
      securitySchemes: {
        bearerAuth: { type: 'http', scheme: 'bearer', bearerFormat: 'JWT' },
      },
    },
    security: [{ bearerAuth: [] }],
  },
});

await app.register(fastifySwaggerUi, { routePrefix: '/api/docs' });
```

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 2.4.1 | GET /api/docs returns Swagger UI HTML | Integration | 200 OK with HTML content |
| 2.4.2 | GET /api/docs/json returns valid OpenAPI 3.1 JSON | Integration | Validates against OpenAPI 3.1 schema |
| 2.4.3 | All registered routes appear in the spec | Integration | Portfolio and project endpoints listed |

---

## Phase 3: Work Packages & Scheduling

**Duration:** 4 weeks
**Depends on:** Phase 2

### Definition of Done
- Users can create, edit, and manage work packages (tasks, milestones, deliverables, user stories) within projects
- Work packages support hierarchical parent-child relationships (WBS)
- Task dependencies (FS, FF, SS, SF) with lag can be defined
- Interactive Gantt chart displays work packages with dependencies, milestones, and baseline comparison
- Time entries can be recorded against work packages
- Baseline snapshots can be captured for schedule comparison

### Task 3.1: Work Package CRUD API

**What:** Build REST API for full work package lifecycle: create, read, update, delete, reorder, and manage parent-child hierarchy. Support bulk operations for importing task lists.

**Design:**

```typescript
// apps/api/src/services/work-package.service.ts

export class WorkPackageService {
  async create(user: AuthUser, projectId: string, data: CreateWorkPackageInput) {
    const wp = await this.prisma.workPackage.create({
      data: {
        projectId,
        parentId: data.parentId || null,
        type: data.type || 'task',
        title: data.title,
        description: data.description,
        status: 'new',
        priority: data.priority || 'medium',
        assigneeId: data.assigneeId,
        startDate: data.startDate,
        dueDate: data.dueDate,
        estimatedHours: data.estimatedHours,
        sortOrder: await this.getNextSortOrder(projectId, data.parentId),
        metadata: data.metadata || {},
      },
    });
    return wp;
  }

  async updatePercentComplete(wpId: string, percentComplete: number) {
    await this.prisma.workPackage.update({
      where: { id: wpId },
      data: { percentComplete },
    });
    // Cascade: recalculate parent's percent complete (weighted by estimated hours)
    await this.recalculateParentProgress(wpId);
  }

  async bulkCreate(user: AuthUser, projectId: string, items: CreateWorkPackageInput[]) {
    // Transactional bulk insert with sort order management
    return this.prisma.$transaction(
      items.map((item, index) =>
        this.prisma.workPackage.create({
          data: { ...item, projectId, sortOrder: index },
        })
      )
    );
  }
}
```

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 3.1.1 | Create work package under a project | Integration | 201 Created with correct project association |
| 3.1.2 | Create child work package under a parent | Integration | parent_id set correctly, hierarchy maintained |
| 3.1.3 | Update percent_complete cascades to parent | Integration | Parent's percent_complete recalculated as weighted average |
| 3.1.4 | Delete work package with children reparents children | Integration | Children's parent_id set to NULL |
| 3.1.5 | Bulk create 50 work packages in one request | Integration | All 50 created in single transaction, sort_order sequential |
| 3.1.6 | Work package types include task, milestone, deliverable, user_story, bug, epic | Unit | All types accepted by validation |

### Task 3.2: Dependencies API

**What:** Build API for creating and managing work package dependencies (FS, FF, SS, SF) with optional lag. Include cycle detection to prevent circular dependencies.

**Design:**

```typescript
// apps/api/src/services/dependency.service.ts

export class DependencyService {
  async createDependency(predecessorId: string, successorId: string, type: string, lagDays: number) {
    // Cycle detection: check if successor is already an ancestor of predecessor
    const hasCycle = await this.detectCycle(predecessorId, successorId);
    if (hasCycle) {
      throw new ConflictError('Adding this dependency would create a circular dependency chain');
    }

    return this.prisma.workPackageDependency.create({
      data: { predecessorId, successorId, dependencyType: type, lagDays },
    });
  }

  private async detectCycle(predecessorId: string, newSuccessorId: string): Promise<boolean> {
    // Use recursive CTE to traverse dependency chain from newSuccessorId
    // If we reach predecessorId, there's a cycle
    const result = await this.prisma.$queryRaw`
      WITH RECURSIVE dep_chain AS (
        SELECT successor_id FROM work_package_dependencies WHERE predecessor_id = ${newSuccessorId}
        UNION ALL
        SELECT d.successor_id
        FROM work_package_dependencies d
        JOIN dep_chain dc ON d.predecessor_id = dc.successor_id
      )
      SELECT 1 FROM dep_chain WHERE successor_id = ${predecessorId} LIMIT 1
    `;
    return result.length > 0;
  }
}
```

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 3.2.1 | Create FS dependency between two work packages | Integration | Dependency created with type "FS" |
| 3.2.2 | Attempt to create circular dependency (A -> B -> C -> A) | Integration | 409 Conflict with cycle detection error |
| 3.2.3 | Create dependency with 5-day lag | Integration | lag_days stored as 5 |
| 3.2.4 | Delete a dependency | Integration | Dependency removed, no cascade effects |
| 3.2.5 | Duplicate dependency (same predecessor+successor) rejected | Integration | 409 Conflict |

### Task 3.3: Interactive Gantt Chart

**What:** Build a Gantt chart component that renders work packages as bars on a timeline with dependency arrows, milestones as diamonds, and baseline comparison. Support drag-to-reschedule and zoom (day/week/month).

**Design:**

```tsx
// apps/web/src/components/gantt/gantt-chart.tsx

'use client';

import { useCallback, useMemo, useState } from 'react';
import { GanttRow } from './gantt-row';
import { DependencyArrow } from './dependency-arrow';
import { TimelineHeader } from './timeline-header';

interface GanttChartProps {
  workPackages: WorkPackageWithDeps[];
  baseline?: BaselineSnapshot[];
  onWorkPackageUpdate: (id: string, updates: Partial<WorkPackage>) => void;
  zoomLevel: 'day' | 'week' | 'month';
}

export function GanttChart({ workPackages, baseline, onWorkPackageUpdate, zoomLevel }: GanttChartProps) {
  const [dateRange, setDateRange] = useState(() => calculateDateRange(workPackages));

  const flattenedWPs = useMemo(() => flattenHierarchy(workPackages), [workPackages]);
  const dependencyLines = useMemo(() => calculateDependencyPaths(flattenedWPs), [flattenedWPs]);

  const handleDragEnd = useCallback((wpId: string, newStartDate: Date, newEndDate: Date) => {
    onWorkPackageUpdate(wpId, { startDate: newStartDate, dueDate: newEndDate });
  }, [onWorkPackageUpdate]);

  return (
    <div className="gantt-container overflow-x-auto border rounded-lg">
      <TimelineHeader dateRange={dateRange} zoomLevel={zoomLevel} />
      <div className="gantt-body relative">
        {flattenedWPs.map((wp, index) => (
          <GanttRow
            key={wp.id}
            workPackage={wp}
            baseline={baseline?.find(b => b.workPackageId === wp.id)}
            rowIndex={index}
            dateRange={dateRange}
            zoomLevel={zoomLevel}
            onDragEnd={handleDragEnd}
          />
        ))}
        <svg className="absolute inset-0 pointer-events-none">
          {dependencyLines.map((dep) => (
            <DependencyArrow key={dep.id} {...dep} />
          ))}
        </svg>
      </div>
    </div>
  );
}
```

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 3.3.1 | Gantt chart renders 20 work packages with correct bar positions | E2E | Bars aligned to correct dates on timeline |
| 3.3.2 | Milestone rendered as diamond shape on due date | E2E | Diamond icon visible at correct position |
| 3.3.3 | Dependency arrows drawn from predecessor end to successor start (FS) | E2E | Arrow connects correct bars |
| 3.3.4 | Drag work package bar to new dates | E2E | API called with updated dates, bar repositioned |
| 3.3.5 | Zoom between day/week/month views | E2E | Timeline scale changes, bars resize accordingly |
| 3.3.6 | Baseline comparison shows grey shadow bar behind actual bar | E2E | Baseline bar visible when baseline data exists |
| 3.3.7 | Gantt chart renders within 2 seconds for 200 work packages | E2E | Performance within threshold |

### Task 3.4: Time Entry API & UI

**What:** Build API and UI for recording time entries against work packages. Display time logged vs estimated per work package and per resource.

**Design:**

```typescript
// apps/api/src/routes/time-entries/index.ts

export default async function timeEntryRoutes(fastify: FastifyInstance) {
  // POST /api/work-packages/:wpId/time-entries
  fastify.post('/', {
    schema: {
      body: {
        type: 'object',
        required: ['hours', 'workDate'],
        properties: {
          hours: { type: 'number', minimum: 0.25, maximum: 24 },
          workDate: { type: 'string', format: 'date' },
          description: { type: 'string' },
          billable: { type: 'boolean', default: true },
        },
      },
    },
    handler: async (request) => {
      const resourceId = await fastify.resourceService.getResourceIdForUser(request.user.userId);
      return fastify.timeEntryService.create({
        resourceId,
        workPackageId: request.params.wpId,
        ...request.body,
      });
    },
  });
}
```

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 3.4.1 | Record 4.5 hours against a work package | Integration | Time entry created, work package actual_hours incremented by 4.5 |
| 3.4.2 | Reject time entry with 0 hours | Integration | 400 Bad Request |
| 3.4.3 | Time entry summary shows logged vs estimated per work package | E2E | "12h logged / 20h estimated" displayed |
| 3.4.4 | Team member can only record time for their own resource | Integration | 403 if recording time for another resource |

### Task 3.5: Baseline Snapshot Management

**What:** Build API for capturing baseline snapshots of project schedules and comparing current schedule against baseline. Supports unlimited baselines per project.

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 3.5.1 | Capture baseline stores planned dates for all work packages | Integration | Baseline record created with snapshot of every work package's planned start/end/hours |
| 3.5.2 | Compare baseline vs current shows date variance per work package | Integration | Variance calculated correctly (current due_date - baseline planned_end) |
| 3.5.3 | Multiple baselines can coexist per project | Integration | Second baseline created without affecting first |

---

## Phase 4: Resource Management & Capacity

**Duration:** 3 weeks
**Depends on:** Phase 2

### Definition of Done
- Resources (people, equipment, materials) can be created and managed
- Resources can be assigned to work packages with allocated hours and utilisation percentage
- Resource calendar tracks leave, holidays, and unavailability (RFC 5545 compatible)
- Global resource utilisation view shows capacity vs allocation across all projects per resource
- Over-allocation is automatically detected and visually highlighted

### Task 4.1: Resource CRUD & Calendar API

**What:** Build API for managing resources (create, edit, deactivate) and their availability calendars. Support linking resources to system users and managing external/contractor resources. Calendar events stored in RFC 5545-compatible format.

**Design:**

```typescript
// apps/api/src/services/resource.service.ts

export class ResourceService {
  async getUtilisation(organisationId: string, weekStart: Date, weekEnd: Date) {
    return this.prisma.$queryRaw`
      SELECT
        r.id AS resource_id,
        r.display_name,
        r.department,
        r.capacity_hours_per_week,
        COALESCE(SUM(ra.allocated_hours *
          -- Prorate by date overlap with the requested week
          GREATEST(0, LEAST(ra.end_date, ${weekEnd}::date) - GREATEST(ra.start_date, ${weekStart}::date) + 1)::NUMERIC
          / GREATEST(1, ra.end_date - ra.start_date + 1)
        ), 0) AS allocated_hours,
        -- Subtract leave hours
        COALESCE((
          SELECT SUM(
            GREATEST(0, LEAST(rc.end_date, ${weekEnd}::date) - GREATEST(rc.start_date, ${weekStart}::date) + 1) * 8
          )
          FROM resource_calendar_events rc
          WHERE rc.resource_id = r.id
            AND rc.start_date <= ${weekEnd}::date
            AND rc.end_date >= ${weekStart}::date
        ), 0) AS leave_hours
      FROM resources r
      LEFT JOIN resource_assignments ra ON ra.resource_id = r.id
        AND ra.start_date <= ${weekEnd}::date
        AND ra.end_date >= ${weekStart}::date
      WHERE r.organisation_id = ${organisationId}
        AND r.is_active = true
      GROUP BY r.id, r.display_name, r.department, r.capacity_hours_per_week
      ORDER BY r.display_name
    `;
  }
}
```

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 4.1.1 | Create resource linked to a system user | Integration | Resource created with user_id populated |
| 4.1.2 | Create external contractor resource (no user_id) | Integration | Resource created with user_id NULL |
| 4.1.3 | Add leave event for a resource | Integration | Calendar event created, recurrence_rule stored in RRULE format |
| 4.1.4 | Utilisation calculation accounts for leave | Integration | Available hours reduced by leave days in the period |
| 4.1.5 | iCalendar export of resource calendar produces valid RFC 5545 | Unit | Output validates against RFC 5545 parser |

### Task 4.2: Resource Assignment API

**What:** Build API for assigning resources to work packages with allocated hours, utilisation percentage, and date range. Auto-detect over-allocation when a new assignment would push a resource above 100% utilisation.

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 4.2.1 | Assign resource to work package with 40 hours allocated | Integration | Assignment created, resource utilisation updated |
| 4.2.2 | Assigning a resource that would exceed 100% utilisation returns warning | Integration | 200 OK with `overAllocated: true` warning in response |
| 4.2.3 | Resource cannot be assigned to same work package twice | Integration | 409 Conflict |
| 4.2.4 | Removing assignment reduces resource utilisation | Integration | Utilisation recalculated after deletion |

### Task 4.3: Global Resource Utilisation View

**What:** Build a UI page showing resource utilisation across all projects: a timeline view (week-by-week) with bars showing allocated vs capacity per resource. Over-allocated resources highlighted in red. Filterable by department, resource type, and project.

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 4.3.1 | Resource utilisation page shows all active resources | E2E | All resources listed with capacity and allocation bars |
| 4.3.2 | Over-allocated resource highlighted in red | E2E | Resource at 120% utilisation has red bar and warning icon |
| 4.3.3 | Filter by department shows only matching resources | E2E | Only "Engineering" department resources shown when filtered |
| 4.3.4 | Clicking a resource shows assignment breakdown by project | E2E | Drill-down panel shows project-by-project allocation |
| 4.3.5 | View handles 200 resources across 8-week window within 2 seconds | E2E | Performance within threshold |

---

## Phase 5: Financial Management & Budgeting

**Duration:** 3 weeks
**Depends on:** Phase 3, Phase 4

### Definition of Done
- Budgets can be defined per project with approved amounts by fiscal year
- Cost entries (labour, material, contractor, travel) can be recorded against projects and work packages
- Budget vs actual comparison displayed at project and portfolio level
- Portfolio-level budget rollup with total planned, spent, remaining, and variance
- Currency is tracked per entry (ISO 4217)

### Task 5.1: Budget & Cost Entry API

**What:** Build API for creating project budgets (by fiscal year and type) and recording cost entries. Automatically update project `budget_spent` on cost entry creation. Support the unified `financial_entries` table pattern from Data Model Suggestion 3.

**Design:**

```typescript
// apps/api/src/services/financial.service.ts

export class FinancialService {
  async recordCost(user: AuthUser, projectId: string, data: RecordCostInput) {
    return this.prisma.$transaction(async (tx) => {
      // 1. Create financial entry
      const entry = await tx.financialEntry.create({
        data: {
          projectId,
          entryType: 'cost',
          category: data.category,
          amount: data.amount,
          currency: data.currency || 'USD',
          periodDate: data.incurredDate,
          description: data.description,
          recordedBy: user.userId,
          details: {
            workPackageId: data.workPackageId,
            vendor: data.vendor,
            invoiceRef: data.invoiceRef,
          },
        },
      });

      // 2. Update project budget_spent
      await tx.project.update({
        where: { id: projectId },
        data: {
          budgetSpent: { increment: data.amount },
        },
      });

      return entry;
    });
  }

  async getBudgetSummary(portfolioId: string) {
    return this.prisma.$queryRaw`
      SELECT
        p.id AS project_id,
        p.name AS project_name,
        p.budget_approved,
        p.budget_spent,
        p.budget_approved - p.budget_spent AS budget_remaining,
        CASE WHEN p.budget_approved > 0
          THEN ROUND((p.budget_spent / p.budget_approved) * 100, 1)
          ELSE 0
        END AS utilisation_pct,
        p.budget_currency
      FROM projects p
      WHERE p.portfolio_id = ${portfolioId}
        AND p.status NOT IN ('cancelled', 'draft')
      ORDER BY utilisation_pct DESC
    `;
  }
}
```

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 5.1.1 | Record $5,000 contractor cost against a project | Integration | Financial entry created, project budget_spent incremented by 5000 |
| 5.1.2 | Budget summary shows correct variance per project | Integration | Remaining = approved - spent, utilisation_pct calculated correctly |
| 5.1.3 | Portfolio-level budget rollup sums across all projects | Integration | Total approved/spent/remaining aggregated correctly |
| 5.1.4 | Cost entry with work_package_id links to specific work package | Integration | details.workPackageId stored in JSONB |
| 5.1.5 | Financial entry requires valid category (labour, material, contractor, travel, license) | Integration | Invalid category rejected with 400 |

### Task 5.2: Budget Dashboard UI

**What:** Build project-level and portfolio-level budget dashboard pages. Project budget page shows burn-down chart (cumulative spend over time), category breakdown (pie chart), and cost entry table. Portfolio budget page shows budget utilisation per project and aggregate totals.

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 5.2.1 | Budget burn-down chart shows cumulative spend over time | E2E | Line chart rises with each cost entry |
| 5.2.2 | Category breakdown pie chart shows labour, material, contractor proportions | E2E | Segments match actual cost distribution |
| 5.2.3 | Portfolio budget dashboard shows projects sorted by utilisation (highest first) | E2E | Over-budget projects at top, highlighted in red |
| 5.2.4 | Project with no budget shows "No budget set" indicator | E2E | Graceful handling of null budget_approved |

### Task 5.3: Benefit Realisation Forecasting

**What:** Build an API and UI for tracking expected benefits (cost savings, revenue, efficiency gains) against projects and forecasting realisation over time. Benefits are stored as financial entries with `entry_type = 'forecast'`.

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 5.3.1 | Record expected benefit of $200K revenue increase for project | Integration | Forecast entry created with correct amount and period |
| 5.3.2 | Portfolio ROI calculation: (total benefits - total costs) / total costs | Integration | ROI percentage calculated correctly |
| 5.3.3 | Benefit timeline chart shows forecast vs actual realisation | E2E | Two series (forecast and actual) plotted on same timeline |

---

## Phase 6: AI Health Inference & Status Reporting

**Duration:** 4 weeks
**Depends on:** Phase 5

### Definition of Done
- AI engine infers project health (green/amber/red) from structured signals: budget burn rate, milestone completion rate, action item closure rate, and resource utilisation
- Health assessments are generated daily for all active projects with confidence score and natural-language summary
- Project managers can override AI health assessment with manual health and reason
- Status reports are auto-generated from live project data with AI-written executive summary
- Health trend visible on project detail page (sparkline showing health over time)

### Task 6.1: Health Inference Engine

**What:** Build a background job that runs daily, collecting structured signals for each active project and using Claude to generate a health assessment with overall health, dimension-level health, confidence score, and natural-language summary.

**Design:**

```typescript
// apps/api/src/ai/tools/health-inference.ts

import { Anthropic } from '@anthropic-ai/sdk';

interface ProjectSignals {
  budgetBurnRate: number;         // spent / approved, 0-1+
  milestoneCompletionRate: number; // completed milestones / total, 0-1
  actionItemClosureRate: number;   // closed WPs / total WPs, 0-1
  resourceUtilisation: number;     // avg utilisation across assigned resources, 0-2+
  daysOverdue: number;             // max days any WP is past due
  openHighRisks: number;           // count of open high/very_high risks
}

export async function inferProjectHealth(
  projectId: string,
  signals: ProjectSignals
): Promise<HealthAssessment> {
  const client = new Anthropic();

  const systemPrompt = `You are a project health analyst. Given structured project signals,
assess the project health across four dimensions: schedule, budget, resource, and overall.
Output a JSON object with:
- overall_health: "green" | "amber" | "red"
- schedule_health, budget_health, resource_health: same enum
- confidence: 0.0 to 1.0
- summary: 1-3 sentence natural language summary explaining the assessment
- recommendations: array of 0-3 actionable recommendations`;

  const message = await client.messages.create({
    model: 'claude-sonnet-4-20250514',
    max_tokens: 500,
    system: systemPrompt,
    messages: [{
      role: 'user',
      content: `Assess health for project signals:\n${JSON.stringify(signals, null, 2)}`,
    }],
  });

  const assessment = JSON.parse(message.content[0].text);
  return assessment;
}
```

```typescript
// apps/api/src/jobs/daily-health-assessment.ts

export async function runDailyHealthAssessment() {
  const activeProjects = await prisma.project.findMany({
    where: { status: 'active' },
  });

  for (const project of activeProjects) {
    const signals = await collectProjectSignals(project.id);
    const assessment = await inferProjectHealth(project.id, signals);

    await prisma.healthAssessment.create({
      data: {
        projectId: project.id,
        overallHealth: assessment.overall_health,
        source: 'ai',
        assessment: assessment,
      },
    });

    // Update project's current health
    await prisma.project.update({
      where: { id: project.id },
      data: { health: assessment.overall_health },
    });
  }
}
```

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 6.1.1 | Project with 90% budget burn at 50% completion assessed as "red" budget | Integration | Budget health = "red", overall likely "amber" or "red" |
| 6.1.2 | Project on-track (all signals normal) assessed as "green" | Integration | All dimensions "green", confidence > 0.8 |
| 6.1.3 | Health assessment stored in health_assessments table | Integration | Record created with correct project_id and assessment JSONB |
| 6.1.4 | Project's health field updated to match latest AI assessment | Integration | projects.health reflects AI output |
| 6.1.5 | Health assessment includes natural-language summary | Integration | assessment.summary is non-empty string |
| 6.1.6 | Daily job processes all active projects without failure | Integration | All active projects get assessments, errors logged but don't block |

### Task 6.2: Manual Health Override

**What:** Build API and UI for project managers to override AI health assessment with manual health and reason. Manual override displays alongside AI assessment on the project detail page.

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 6.2.1 | PM overrides AI "amber" to "green" with reason | Integration | Health assessment updated with manual_health and manual_reason |
| 6.2.2 | Override displays on project detail with "Manually set by PM" label | E2E | Both AI and manual assessments visible |
| 6.2.3 | Next AI assessment runs but does not overwrite active manual override | Integration | Manual override persists until explicitly removed |

### Task 6.3: Auto-Generated Status Reports

**What:** Build a status report generator that populates report templates from live project data (milestones completed this period, budget status, open risks, upcoming activities) and uses Claude to write an executive summary paragraph.

**Design:**

```typescript
// apps/api/src/ai/tools/status-report-generator.ts

export async function generateStatusReport(
  projectId: string,
  periodStart: Date,
  periodEnd: Date
): Promise<StatusReportContent> {
  // 1. Collect structured data for the period
  const [completedWPs, upcomingWPs, budgetStatus, openRisks, healthHistory] = await Promise.all([
    getCompletedWorkPackages(projectId, periodStart, periodEnd),
    getUpcomingWorkPackages(projectId, periodEnd),
    getBudgetStatus(projectId),
    getOpenRisks(projectId),
    getHealthHistory(projectId, periodStart, periodEnd),
  ]);

  // 2. Generate AI executive summary
  const client = new Anthropic();
  const summaryResponse = await client.messages.create({
    model: 'claude-sonnet-4-20250514',
    max_tokens: 300,
    messages: [{
      role: 'user',
      content: `Write a 2-3 sentence executive summary for this project status report period ${periodStart} to ${periodEnd}:
        Completed: ${completedWPs.map(wp => wp.title).join(', ')}
        Budget: ${budgetStatus.utilisation_pct}% utilised
        Open risks: ${openRisks.length} (${openRisks.filter(r => r.impact === 'high').length} high)
        Health trend: ${healthHistory.map(h => h.overall_health).join(' -> ')}`,
    }],
  });

  return {
    executiveSummary: summaryResponse.content[0].text,
    period: { start: periodStart, end: periodEnd },
    accomplishments: completedWPs.map(wp => wp.title),
    plannedActivities: upcomingWPs.map(wp => wp.title),
    issues: openRisks.filter(r => r.impact === 'high').map(r => ({
      title: r.title,
      severity: r.impact,
      owner: r.owner_id,
    })),
    metrics: {
      percentComplete: budgetStatus.percent_complete,
      budgetConsumedPct: budgetStatus.utilisation_pct,
      risksOpen: openRisks.length,
    },
  };
}
```

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 6.3.1 | Generate status report for a project with 5 completed tasks this period | Integration | Report contains all 5 tasks in accomplishments |
| 6.3.2 | Executive summary references budget status and risk count | Integration | AI summary mentions key metrics |
| 6.3.3 | Published status report is viewable by all project stakeholders | E2E | Published report accessible to Viewer role |
| 6.3.4 | Report can be edited before publishing | E2E | Draft report editable, published report read-only |

### Task 6.4: Health Trend Sparkline

**What:** Add a health trend sparkline to project cards and project detail page showing the last 30 days of health assessments as a color-coded line (green/amber/red dots).

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 6.4.1 | Sparkline shows 30 data points for a project with daily assessments | E2E | 30 dots rendered with correct colors |
| 6.4.2 | Project with only 5 days of history shows 5 dots | E2E | Partial sparkline rendered |
| 6.4.3 | Hovering a dot shows date and health status tooltip | E2E | Tooltip displays "2026-06-15: Amber" |

---

## Phase 7: Risk Management & Governance

**Duration:** 3 weeks
**Depends on:** Phase 6

### Definition of Done
- Risk register supports creating, assessing, and tracking risks per project
- Probability/impact matrix displayed as a 5x5 heat map
- Portfolio-level risk rollup shows high-risk projects
- Governance gates can be configured per organisation and gate reviews recorded per project
- Stage-gate governance workflow enforces required artefacts before gate approval

### Task 7.1: Risk Register API & UI

**What:** Build full CRUD API for project risks with probability, impact, category, mitigation plan, and owner. Risk register UI shows sortable/filterable table with risk score (probability x impact) and heat map visualization.

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 7.1.1 | Create risk with probability "high" and impact "very_high" | Integration | Risk created with risk_score calculated as 20 |
| 7.1.2 | Risk heat map shows correct risk count in each cell | E2E | 5x5 matrix with correct counts per probability/impact combination |
| 7.1.3 | Portfolio risk rollup shows projects ordered by highest risk score | Integration | Projects with most high-risk items ranked first |
| 7.1.4 | Risk status transitions: open -> mitigated -> closed | Integration | Status updates tracked in audit log |
| 7.1.5 | Risk review history stored in metadata JSONB | Integration | review_history array appended with each review |

### Task 7.2: Governance Gates API & UI

**What:** Build API for defining governance gates per organisation (stage-gate model) and recording gate reviews per project. Gate reviews require decision (approved/conditional/rejected/deferred) and support required artefacts checklist.

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 7.2.1 | Configure 4-gate governance model for organisation | Integration | 4 governance gates created with sort order |
| 7.2.2 | Record gate review with "conditional" decision and conditions | Integration | Gate review stored with conditions text |
| 7.2.3 | Required artefacts checklist shown on gate review form | E2E | All required artefacts listed with checkboxes |
| 7.2.4 | Gate review history displayed on project timeline | E2E | Gate decisions shown as milestones on project detail |

---

## Phase 8: Portfolio Prioritisation & Scoring

**Duration:** 3 weeks
**Depends on:** Phase 6

### Definition of Done
- Scoring criteria can be configured per portfolio with weights and scales
- Projects can be scored against criteria by multiple evaluators
- Weighted scores calculated and used to rank projects in priority order
- Scenario comparison: side-by-side comparison of two prioritisation scenarios with different weights
- Priority ranking displayed on portfolio dashboard with drag-and-drop manual override

### Task 8.1: Scoring Model Configuration API

**What:** Build API for configuring scoring models per portfolio. A scoring model defines criteria (name, description, weight, min/max score). Portfolio owners can create multiple models and set one as active.

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 8.1.1 | Create scoring model with 4 criteria and weights summing to 1.0 | Integration | Model created, stored in portfolio config JSONB |
| 8.1.2 | Activate a scoring model replaces the previously active model | Integration | Only one model active per portfolio |
| 8.1.3 | Criteria weights are validated to sum to 1.0 (+/- 0.01 tolerance) | Integration | 400 if weights sum to 0.7 |

### Task 8.2: Project Scoring & Ranking UI

**What:** Build UI for scoring projects against criteria and displaying ranked project list. Each evaluator scores independently; final score is the average across evaluators, weighted by criteria weights.

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 8.2.1 | Score a project: Strategic Alignment=8, ROI=7, Feasibility=9, Resources=5 | E2E | Weighted score calculated correctly per model weights |
| 8.2.2 | Multiple evaluators' scores averaged | Integration | Final score = mean of all evaluator weighted scores |
| 8.2.3 | Projects ranked by weighted score (highest first) | E2E | Correct descending order on portfolio dashboard |
| 8.2.4 | Drag-and-drop manual priority override | E2E | Priority order persisted after drag-and-drop |

### Task 8.3: Scenario Comparison

**What:** Build UI for comparing two prioritisation scenarios side-by-side. Users can adjust criteria weights for a "what-if" scenario and see how project rankings change compared to the current active model.

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 8.3.1 | Create scenario with different weights than active model | E2E | New ranking calculated without affecting active model |
| 8.3.2 | Side-by-side comparison shows rank changes per project | E2E | "Project X: Rank 3 -> Rank 1 (+2)" displayed |
| 8.3.3 | User can promote scenario to active model | E2E | Scenario becomes active, old model deactivated |

---

## Phase 9: Integrations (Jira, Azure DevOps, ERP)

**Duration:** 4 weeks
**Depends on:** Phase 7, Phase 8

### Definition of Done
- Jira Cloud integration syncs epics, stories, and sprints into PPM work packages
- Azure DevOps integration syncs work items and pipelines
- Generic OData client enables read access to SAP/Dynamics financial data
- Integration configuration UI with OAuth 2.0 connection flow
- Bi-directional sync with conflict resolution for Jira and Azure DevOps
- External links table tracks entity mappings between PPM and external systems

### Task 9.1: Integration Framework

**What:** Build a generic integration framework with provider interface, OAuth 2.0 credential management (encrypted storage), sync scheduling, and conflict resolution. Framework supports one-way import, one-way export, and bi-directional sync modes.

**Design:**

```typescript
// apps/api/src/integrations/provider.interface.ts

export interface IntegrationProvider {
  readonly name: string;
  readonly supportedModes: SyncMode[];

  authenticate(config: OAuthConfig): Promise<OAuthTokens>;
  refreshToken(refreshToken: string): Promise<OAuthTokens>;

  fetchRemoteItems(config: ProviderConfig, since?: Date): Promise<RemoteItem[]>;
  pushLocalChanges(config: ProviderConfig, changes: LocalChange[]): Promise<SyncResult>;

  mapRemoteToLocal(remoteItem: RemoteItem): Partial<WorkPackageInput>;
  mapLocalToRemote(localItem: WorkPackage): Partial<RemoteItem>;
}

export interface SyncResult {
  created: number;
  updated: number;
  conflicts: SyncConflict[];
  errors: SyncError[];
}
```

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 9.1.1 | OAuth 2.0 flow completes and tokens stored encrypted | Integration | access_token and refresh_token stored in credentials_ref |
| 9.1.2 | Token refresh triggered when access_token expired | Integration | New token obtained without user intervention |
| 9.1.3 | Sync conflict detected when both sides modified same field | Unit | Conflict reported with local and remote values |

### Task 9.2: Jira Cloud Integration

**What:** Implement JiraProvider that imports Jira epics, stories, bugs, and sprints as PPM work packages. Maps Jira status to PPM status, Jira story points to metadata. Supports bi-directional status sync.

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 9.2.1 | Import Jira project with 50 issues creates 50 work packages | Integration | All issues mapped with correct type, status, assignee |
| 9.2.2 | Jira Story maps to PPM type "user_story" with story_points in metadata | Integration | Correct type and metadata JSONB |
| 9.2.3 | Status change in Jira syncs to PPM on next sync run | Integration | PPM work package status updated |
| 9.2.4 | Status change in PPM pushes to Jira | Integration | Jira issue status updated via API |
| 9.2.5 | Sync handles 500+ issues within 60 seconds | Integration | Performance within threshold |

### Task 9.3: Azure DevOps Integration

**What:** Implement AzureDevOpsProvider that imports work items (Epics, Features, User Stories, Tasks, Bugs) and pipeline status.

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 9.3.1 | Import Azure DevOps project with work item hierarchy | Integration | Parent-child relationships preserved |
| 9.3.2 | Pipeline status imported as project health signal | Integration | Build success/failure rate available for AI health inference |

### Task 9.4: OData ERP Client (SAP/Dynamics)

**What:** Build a generic OData v4 client that reads financial data (cost centres, budget actuals, journal entries) from SAP S/4HANA and Microsoft Dynamics 365. Data populates financial_entries for budget synchronisation.

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 9.4.1 | Read cost centre budgets from SAP OData endpoint | Integration | Budget amounts imported as financial_entries with entry_type "budget" |
| 9.4.2 | OData query with $filter and $select produces correct request URL | Unit | URL matches OData v4 spec |
| 9.4.3 | Handle OData pagination ($skiptoken) for large result sets | Integration | All pages fetched and combined |

---

## Phase 10: Natural-Language Portfolio Query & MCP Server

**Duration:** 4 weeks
**Depends on:** Phase 9

### Definition of Done
- Users can ask natural-language questions about their portfolio ("Which projects are at risk of missing Q3 milestones?")
- AI agent responds with data-backed answers by querying the database via defined tools
- Query interface accessible in the web UI and via MCP server for external AI tools
- MCP server exposes portfolio data for read access and basic write operations (update status, add comment)
- Conversation history maintained per user session

### Task 10.1: AI Agent with Database Tools

**What:** Build a LangChain.js agent with Claude that has access to structured tools for querying portfolio, project, resource, financial, and risk data. Tools return structured data; Claude synthesizes into natural-language answers.

**Design:**

```typescript
// apps/api/src/ai/tools/portfolio-query-tools.ts

import { tool } from '@langchain/core/tools';
import { z } from 'zod';

export const listProjectsAtRiskTool = tool(
  async ({ portfolioId, riskThreshold }) => {
    const projects = await prisma.project.findMany({
      where: {
        portfolioId,
        health: { in: ['amber', 'red'] },
      },
      include: {
        healthAssessments: { take: 1, orderBy: { assessedAt: 'desc' } },
      },
    });
    return projects.map(p => ({
      name: p.name,
      health: p.health,
      summary: p.healthAssessments[0]?.assessment?.summary,
      budgetUtilisation: p.budgetApproved > 0
        ? ((p.budgetSpent / p.budgetApproved) * 100).toFixed(1) + '%'
        : 'No budget set',
    }));
  },
  {
    name: 'list_projects_at_risk',
    description: 'List projects with amber or red health status in a portfolio',
    schema: z.object({
      portfolioId: z.string().uuid(),
      riskThreshold: z.enum(['amber', 'red']).optional().default('amber'),
    }),
  }
);

export const getResourceUtilisationTool = tool(
  async ({ organisationId, weekStart }) => {
    // Returns resource utilisation data for AI to analyze
  },
  {
    name: 'get_resource_utilisation',
    description: 'Get resource allocation and utilisation for a given week',
    schema: z.object({
      organisationId: z.string().uuid(),
      weekStart: z.string().date(),
    }),
  }
);

// Additional tools: get_budget_summary, get_milestone_status, get_risk_summary,
// simulate_resource_reassignment, get_project_timeline
```

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 10.1.1 | "Which projects are at risk?" triggers list_projects_at_risk tool | Integration | Tool called with correct portfolio_id, response includes at-risk projects |
| 10.1.2 | "What is our budget status?" triggers get_budget_summary tool | Integration | Tool called, response includes budget utilisation per project |
| 10.1.3 | Multi-tool query: "Which at-risk projects have overallocated resources?" | Integration | Agent calls both tools, synthesizes combined answer |
| 10.1.4 | Query scoped to user's organisation (cannot query other orgs) | Integration | Tool receives only the authenticated user's org_id |
| 10.1.5 | Agent response includes data citations (project names, numbers) | Integration | Response references specific projects and metrics |

### Task 10.2: Chat UI

**What:** Build a chat interface in the web UI where users can type natural-language questions and receive AI-generated responses with portfolio data. Support conversation history, suggested follow-up questions, and data table/chart rendering within responses.

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 10.2.1 | User types question, receives AI response within 5 seconds | E2E | Response displayed in chat bubble with data |
| 10.2.2 | Follow-up question uses conversation context | E2E | Agent references previous answer without re-querying |
| 10.2.3 | Response with tabular data renders as formatted table | E2E | Table component rendered within chat |
| 10.2.4 | Error in AI processing shows graceful error message | E2E | "I couldn't process that query" displayed, not a raw error |

### Task 10.3: MCP Server Implementation

**What:** Expose portfolio data via a Model Context Protocol server per the MCP specification (2025-11-25). The MCP server registers tools (read portfolio, list projects, get resource utilisation, update project status) that external AI agents (Claude Desktop, Copilot, etc.) can invoke.

**Design:**

```typescript
// apps/api/src/ai/mcp/server.ts

import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js';
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js';
import { z } from 'zod';

const server = new McpServer({
  name: 'ppm-server',
  version: '1.0.0',
});

server.tool(
  'list-portfolio-projects',
  'List all projects in a portfolio with health status and budget summary',
  {
    portfolioId: z.string().uuid().describe('Portfolio UUID'),
    status: z.enum(['all', 'active', 'at_risk']).optional().default('all'),
  },
  async ({ portfolioId, status }) => {
    // Query database with tenant-scoped access
    const projects = await getPortfolioProjects(portfolioId, status);
    return {
      content: [{
        type: 'text',
        text: JSON.stringify(projects, null, 2),
      }],
    };
  }
);

server.tool(
  'get-project-health',
  'Get the current health assessment for a specific project',
  { projectId: z.string().uuid() },
  async ({ projectId }) => {
    const health = await getLatestHealthAssessment(projectId);
    return {
      content: [{
        type: 'text',
        text: JSON.stringify(health, null, 2),
      }],
    };
  }
);

// Register additional tools: update-project-status, get-resource-conflicts,
// record-status-note, get-budget-summary

const transport = new StdioServerTransport();
await server.connect(transport);
```

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 10.3.1 | MCP server lists tools on initialization | Integration | All registered tools visible in tool list |
| 10.3.2 | list-portfolio-projects returns correct data via MCP protocol | Integration | Tool response matches database state |
| 10.3.3 | MCP server enforces authentication (API key required) | Integration | Unauthenticated requests rejected |
| 10.3.4 | MCP server handles malformed tool calls gracefully | Integration | Error response returned, server does not crash |

---

## Phase 11: Advanced AI (Resource Rebalancing, Dynamic Re-Prioritisation)

**Duration:** 4 weeks
**Depends on:** Phase 10

### Definition of Done
- AI agent detects resource conflicts across the portfolio and proposes concrete rebalancing plans
- Rebalancing proposals include impact simulation (what changes in project timelines if we move resources)
- Dynamic portfolio re-prioritisation continuously re-scores projects as conditions change
- What-if scenario modelling: "What happens to delivery if we redirect 2 engineers from Project A to Project B?"
- Graph layer (from Data Model Suggestion 4) introduced for cross-project relationship traversal

### Task 11.1: Graph Layer Introduction

**What:** Add `graph_nodes` and `graph_edges` tables from Data Model Suggestion 4. Build synchronisation triggers that mirror relational data into the graph layer. Populate graph from existing data.

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 11.1.1 | Creating a project auto-creates graph node and CONTAINS edge | Integration | Graph node with node_type "project" and edge from portfolio exist |
| 11.1.2 | Resource assignment creates ASSIGNED_TO edge | Integration | Edge from resource to work_package with allocation properties |
| 11.1.3 | Graph hierarchy path matches ISO 21504 structure | pgTAP | ltree path = "org.portfolio.programme.project" |
| 11.1.4 | Backfill migration populates graph from all existing data | Integration | All existing projects, resources, and assignments represented in graph |

### Task 11.2: Resource Conflict Detection & Rebalancing

**What:** Build an AI agent that traverses the graph to detect resource over-allocation, proposes concrete rebalancing plans (reassign, defer, hire contractors), and simulates the timeline impact of each option.

**Design:**

```typescript
// apps/api/src/ai/tools/resource-rebalancing.ts

export async function detectConflictsAndPropose(organisationId: string): Promise<RebalancingProposal[]> {
  // 1. Find overallocated resources via graph traversal
  const overallocated = await findOverallocatedResources(organisationId);

  // 2. For each conflict, generate options:
  const proposals: RebalancingProposal[] = [];

  for (const resource of overallocated) {
    const assignments = await getResourceAssignments(resource.id);

    // Option A: Reassign lowest-priority work to another qualified resource
    const reassignOption = await findAlternativeResources(resource, assignments);

    // Option B: Defer lowest-priority project's work packages
    const deferOption = await simulateDefer(assignments);

    // Option C: Recommend contractor hire
    const contractorOption = estimateContractorCost(resource, assignments);

    proposals.push({
      resourceId: resource.id,
      resourceName: resource.display_name,
      currentUtilisation: resource.totalUtilisation,
      options: [reassignOption, deferOption, contractorOption].filter(Boolean),
    });
  }

  return proposals;
}
```

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 11.2.1 | Detect resource at 150% utilisation across 3 projects | Integration | Conflict identified with correct utilisation breakdown |
| 11.2.2 | Reassignment option identifies qualified alternative resource | Integration | Alternative resource has matching skills and available capacity |
| 11.2.3 | Defer option shows timeline impact on affected project | Integration | Project end date shift calculated accurately |
| 11.2.4 | What-if query: "Move 2 engineers from A to B" simulates impact | Integration | Timeline and budget impact calculated for both projects |

### Task 11.3: Dynamic Portfolio Re-Prioritisation

**What:** Build a background process that periodically re-scores projects based on delivery performance, market signals (configurable), and strategic alignment changes. Surface re-prioritisation recommendations to portfolio managers.

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 11.3.1 | Project delivering ahead of schedule gets priority boost | Integration | Priority score increased by re-scoring algorithm |
| 11.3.2 | Project with sustained "red" health flagged for deprioritisation | Integration | Recommendation generated to deprioritise or cancel |
| 11.3.3 | Re-prioritisation does not auto-change rankings (recommendation only) | Integration | Rankings unchanged until portfolio manager acts |

---

## Phase 12: EVM, SAFe Boards & Enterprise Features

**Duration:** 4 weeks
**Depends on:** Phase 11

### Definition of Done
- Earned Value Management module calculates BCWS, BCWP, ACWP, CPI, SPI per ANSI/EIA-748
- EVM S-curve chart (Planned Value, Earned Value, Actual Cost over time) on project detail page
- SAFe portfolio board with Program Increment planning view
- SAML 2.0 SSO for enterprise identity providers (Okta, Azure AD)
- SCIM 2.0 endpoint for automated user provisioning/deprovisioning
- Microsoft Project import for Project Online migration cohort

### Task 12.1: Earned Value Management Module

**What:** Build EVM snapshot recording and calculation. Project managers capture periodic EVM snapshots (BCWS, BCWP, ACWP). Derived metrics (CPI, SPI, EAC, ETC, VAC, TCPI) calculated automatically. S-curve chart renders the three time series.

**Design:**

```typescript
// apps/api/src/services/evm.service.ts

export class EVMService {
  async recordSnapshot(projectId: string, baselineId: string, data: EVMInput) {
    const cpi = data.acwp > 0 ? data.bcwp / data.acwp : null;
    const spi = data.bcws > 0 ? data.bcwp / data.bcws : null;
    const bac = await this.getBudgetAtCompletion(projectId, baselineId);
    const eac = cpi && cpi > 0 ? bac / cpi : null;
    const etc = eac ? eac - data.acwp : null;
    const vac = eac ? bac - eac : null;
    const tcpi_bac = bac && data.acwp
      ? (bac - data.bcwp) / (bac - data.acwp) : null;

    return this.prisma.financialEntry.create({
      data: {
        projectId,
        entryType: 'evm_snapshot',
        category: 'evm',
        amount: data.bcwp,
        currency: 'USD',
        periodDate: data.snapshotDate,
        details: {
          baselineId,
          bcws: data.bcws,
          bcwp: data.bcwp,
          acwp: data.acwp,
          cpi, spi, eac, etc, vac, tcpi_bac,
        },
      },
    });
  }
}
```

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 12.1.1 | Record EVM snapshot: BCWS=150K, BCWP=135K, ACWP=142K | Integration | CPI=0.9507, SPI=0.9000 calculated correctly |
| 12.1.2 | EAC calculated as BAC/CPI for typical variance | Integration | EAC matches expected value |
| 12.1.3 | S-curve chart renders three lines (PV, EV, AC) over time | E2E | Three series plotted with correct data points |
| 12.1.4 | TCPI calculated for project with EAC > BAC | Integration | TCPI indicates required future efficiency |

### Task 12.2: SAFe Portfolio Board

**What:** Build a SAFe-style portfolio board with Program Increment (PI) planning view. Programmes map to Agile Release Trains (ARTs), work packages map to features. PI timeline shows feature allocations per team per increment.

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 12.2.1 | Create Program Increment with start/end dates and objectives | Integration | PI created under programme |
| 12.2.2 | Drag features onto PI board for team allocation | E2E | Feature assigned to team within PI |
| 12.2.3 | PI velocity shown as story points planned vs committed | E2E | Correct capacity displayed per team |

### Task 12.3: SAML 2.0 SSO & SCIM 2.0 Provisioning

**What:** Implement SAML 2.0 SSO authentication for enterprise identity providers (Okta, Azure AD, OneLogin). Build SCIM 2.0 REST API for automated user provisioning, deprovisioning, and attribute updates per RFC 7643/7644.

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 12.3.1 | SAML SSO login flow with Okta completes successfully | E2E | User authenticated, session created |
| 12.3.2 | SCIM create user provisions new user in correct organisation | Integration | User created with SCIM externalId |
| 12.3.3 | SCIM deactivate user sets is_active=false | Integration | User deactivated, cannot log in |
| 12.3.4 | SCIM PATCH updates user display name | Integration | display_name updated via SCIM |

### Task 12.4: Microsoft Project Import

**What:** Build an importer that reads Microsoft Project XML (.mpp via XML export) and creates projects, work packages, dependencies, resources, and assignments in PPM. Target the Project Online retirement migration cohort.

**Testing:**

| # | Test Case | Type | Expected Result |
|---|-----------|------|-----------------|
| 12.4.1 | Import .xml file with 100 tasks creates 100 work packages | Integration | All tasks imported with correct hierarchy |
| 12.4.2 | Dependencies from MS Project mapped correctly (FS, FF, SS, SF) | Integration | Dependency types and lag preserved |
| 12.4.3 | Resources from MS Project created or matched to existing resources | Integration | Resource matching by name/email |
| 12.4.4 | Import handles 500-task project within 30 seconds | Integration | Performance within threshold |

---

## Summary of Phases

| Phase | Duration | Key Deliverables | Dependencies |
|-------|----------|-----------------|--------------|
| 1. Foundation & Auth | 3 weeks | Database, auth, RBAC, audit, CI/CD | None |
| 2. Portfolio & Project CRUD | 3 weeks | Portfolio dashboard, project lifecycle, OpenAPI spec | Phase 1 |
| 3. Work Packages & Scheduling | 4 weeks | WBS, dependencies, Gantt chart, time entries, baselines | Phase 2 |
| 4. Resource Management | 3 weeks | Resources, assignments, calendar, utilisation view | Phase 2 |
| 5. Financial Management | 3 weeks | Budgets, cost entries, budget dashboard, benefit tracking | Phases 3, 4 |
| 6. AI Health Inference | 4 weeks | Health engine, status reports, manual override, trends | Phase 5 |
| 7. Risk & Governance | 3 weeks | Risk register, heat map, governance gates | Phase 6 |
| 8. Portfolio Prioritisation | 3 weeks | Scoring models, ranking, scenario comparison | Phase 6 |
| 9. Integrations | 4 weeks | Jira, Azure DevOps, OData ERP, integration framework | Phases 7, 8 |
| 10. NL Query & MCP | 4 weeks | Chat UI, AI agent with tools, MCP server | Phase 9 |
| 11. Advanced AI | 4 weeks | Graph layer, resource rebalancing, dynamic re-prioritisation | Phase 10 |
| 12. Enterprise Features | 4 weeks | EVM, SAFe boards, SAML SSO, SCIM, MS Project import | Phase 11 |
| **Total** | **~42 weeks** | | |

### MVP (Phases 1-6): ~20 weeks
Delivers portfolio dashboard, project management, Gantt scheduling, resource capacity, financial tracking, and AI health inference with status reporting.

### v1.1 (Phases 7-10): ~14 weeks
Adds risk management, governance, portfolio prioritisation, third-party integrations, and natural-language portfolio intelligence.

### v2.0 (Phases 11-12): ~8 weeks
Adds advanced AI (resource rebalancing, dynamic re-prioritisation), graph-based analysis, EVM, SAFe, and enterprise SSO/provisioning.
